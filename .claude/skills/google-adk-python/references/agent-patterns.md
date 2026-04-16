# エージェント定義・ワークフロー・カスタムAgent

Agent完全パラメータ、ワークフローエージェント（Sequential/Parallel/Loop）、カスタムAgent（BaseAgent継承）の実装パターン。

## Contents

- [Agent（LlmAgent）完全パラメータ](#agentllmagent完全パラメータ) — 全パラメータ・モデルプロバイダ例
- [SequentialAgent — パイプライン](#sequentialagent--パイプライン)
- [ParallelAgent — 並列処理](#parallelagent--並列処理)
- [LoopAgent — 反復改善](#loopagent--反復改善)
- [LoopAgent — escalate パターン（BaseAgent 版）](#loopagent--escalate-パターンbaseagent-版)
- [カスタムエージェント（BaseAgent）](#カスタムエージェントbaseagent) — 条件分岐・ステートマシン

## Agent（LlmAgent）完全パラメータ

```python
from google.adk import Agent, Context
from google.adk.agents.llm_agent import LlmAgent
from google.genai import types
from pydantic import BaseModel


class OrderOutput(BaseModel):
    order_id: str
    status: str
    message: str


# Agent は LlmAgent の公式エイリアス
agent = Agent(
    # === 必須 ===
    name="order_agent",

    # === モデル ===
    # 未設定時は親エージェントから継承。最終デフォルト: gemini-2.5-flash
    model="gemini-2.5-flash",

    # === 指示 ===
    # {key} で session.state の値を自動注入
    # {key?} で省略可能（state にキーがなくてもエラーにならない）
    instruction="""あなたは注文管理エージェントです。
ユーザーの言語: {user:language?}
現在のステップ: {current_step?}
""",
    # 機能概要（マルチエージェントルーティングで LLM が参照する）
    description="注文の照会・変更・キャンセルを処理するエージェント",

    # === ツール（output_schema と併用不可）===
    tools=[get_order, cancel_order, update_order],

    # === サブエージェント（LLM 駆動の自動委任）===
    sub_agents=[payment_agent, shipping_agent],

    # === 構造化出力（tools と併用不可）===
    # output_schema=OrderOutput,

    # === 状態管理 ===
    output_key="order_result",   # 最終応答テキストを state に自動保存

    # === AgentTool 用入力スキーマ ===
    # input_schema=OrderInput,

    # === 履歴制御 ===
    include_contents="default",  # "none" でステートレス（履歴なし）

    # === 委任制御 ===
    disallow_transfer_to_parent=False,
    disallow_transfer_to_peers=False,

    # === LLM 設定 ===
    generate_content_config=types.GenerateContentConfig(
        temperature=0.7,
        safety_settings=[
            types.SafetySetting(
                category=types.HarmCategory.HARM_CATEGORY_DANGEROUS_CONTENT,
                threshold=types.HarmBlockThreshold.OFF,
            ),
        ],
        # 注意: tools / system_instruction / response_schema はここに設定しない
    ),

    # === コールバック（単一関数またはリスト）===
    before_agent_callback=before_agent_fn,
    after_agent_callback=after_agent_fn,
    before_model_callback=before_model_fn,
    after_model_callback=after_model_fn,
    before_tool_callback=before_tool_fn,
    after_tool_callback=after_tool_fn,
    on_model_error_callback=on_model_error_fn,
    on_tool_error_callback=on_tool_error_fn,
)
```

### デフォルトモデルのグローバル変更

```python
# 全エージェントのデフォルトモデルを変更（model 未設定時に適用）
LlmAgent.set_default_model("gemini-2.5-pro")
```

### LiteLLM 経由で他社モデルを使用

```python
from google.adk.models.lite_llm import LiteLlm

# OpenAI
agent = Agent(name="gpt_agent", model=LiteLlm(model="openai/gpt-4o"))

# Anthropic
agent = Agent(name="claude_agent", model=LiteLlm(model="anthropic/claude-sonnet-4-20250514"))

# Ollama（ローカル）
agent = Agent(name="local_agent", model=LiteLlm(model="ollama_chat/llama3"))
```

### Anthropic 直接サポート（LiteLLM 不要）

```python
# pip install google-adk[extensions]
from google.adk.models.anthropic_llm import Claude

agent = Agent(name="claude_agent", model=Claude(model="claude-sonnet-4-20250514"))
```

### Gemma（ローカル）

```python
from google.adk.models import Gemma

agent = Agent(name="gemma_agent", model=Gemma(model="gemma-3"))
```

## SequentialAgent — パイプライン

```python
from google.adk import Agent
from google.adk.agents import SequentialAgent

# 各エージェントが output_key で結果を state に保存し、
# 次のエージェントが {key} テンプレートで参照する
spec_writer = Agent(
    name="spec_writer",
    model="gemini-2.5-flash",
    instruction="以下の要件を分析し、技術仕様書を作成してください: {requirements}",
    output_key="spec",
)

code_writer = Agent(
    name="code_writer",
    model="gemini-2.5-flash",
    instruction="以下の仕様に基づいてPythonコードを実装してください:\n{spec}",
    output_key="code",
)

code_reviewer = Agent(
    name="code_reviewer",
    model="gemini-2.5-flash",
    instruction="""以下のコードをレビューしてください:
{code}

元の仕様:
{spec}

問題点と改善提案を出力してください。""",
    output_key="review",
)

dev_pipeline = SequentialAgent(
    name="dev_pipeline",
    sub_agents=[spec_writer, code_writer, code_reviewer],
)
```

## ParallelAgent — 並列処理

```python
from google.adk import Agent
from google.adk.agents import ParallelAgent, SequentialAgent

# 3つのリサーチを並列実行
market_researcher = Agent(
    name="market_researcher",
    model="gemini-2.5-flash",
    instruction="「{topic}」の市場動向を調査してください。",
    tools=[google_search],
    output_key="market_analysis",
)

tech_researcher = Agent(
    name="tech_researcher",
    model="gemini-2.5-flash",
    instruction="「{topic}」の技術トレンドを調査してください。",
    tools=[google_search],
    output_key="tech_analysis",
)

competitor_researcher = Agent(
    name="competitor_researcher",
    model="gemini-2.5-flash",
    instruction="「{topic}」の競合状況を調査してください。",
    tools=[google_search],
    output_key="competitor_analysis",
)

parallel_research = ParallelAgent(
    name="parallel_research",
    sub_agents=[market_researcher, tech_researcher, competitor_researcher],
)

# 並列結果を統合するエージェント
synthesizer = Agent(
    name="synthesizer",
    model="gemini-2.5-flash",
    instruction="""以下の3つの調査結果を統合レポートにまとめてください:

## 市場分析
{market_analysis}

## 技術分析
{tech_analysis}

## 競合分析
{competitor_analysis}
""",
    output_key="final_report",
)

# 並列 → 統合のフルパイプライン
research_pipeline = SequentialAgent(
    name="research_pipeline",
    sub_agents=[parallel_research, synthesizer],
)
```

## LoopAgent — 反復改善

```python
from google.adk import Agent, Context
from google.adk.agents import LoopAgent

# 品質が基準を満たすまで反復するパターン
writer = Agent(
    name="writer",
    model="gemini-2.5-flash",
    instruction="""以下のフィードバックを考慮して記事を改善してください:
フィードバック: {feedback?}

トピック: {topic}
現在のドラフト: {draft?}
""",
    output_key="draft",
)


def exit_loop(context: Context) -> dict:
    """品質スコアが基準を超えたらループを終了する。"""
    context.actions.escalate = True
    context.actions.skip_summarization = True
    return {"status": "quality_approved"}


critic = Agent(
    name="critic",
    model="gemini-2.5-flash",
    instruction="""以下の記事を評価してください:
{draft}

品質スコア（1-10）を判定し、7以上なら exit_loop を呼び出してください。
7未満なら具体的な改善フィードバックを提供してください。
""",
    tools=[exit_loop],
    output_key="feedback",
)

refinement_loop = LoopAgent(
    name="refinement_loop",
    sub_agents=[writer, critic],
    max_iterations=5,
)
```

## LoopAgent — escalate パターン（BaseAgent 版）

```python
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event, EventActions
from typing import AsyncGenerator
from typing_extensions import override


class QualityGate(BaseAgent):
    """state の品質スコアをチェックし、基準を超えたらループを終了。"""

    @override
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        score = ctx.session.state.get("quality_score", 0)
        should_exit = score >= 7
        yield Event(
            author=self.name,
            actions=EventActions(escalate=should_exit),
        )
```

## A2A（Agent-to-Agent）プロトコル（experimental）

リモートの A2A 対応エージェントと連携するためのプロトコル。

```python
from google.adk.agents.remote_a2a_agent import RemoteA2aAgent

# リモート A2A エージェントを呼び出す
remote_agent = RemoteA2aAgent(
    name="remote_service",
    description="外部サービスのA2Aエージェント",
    agent_card_url="https://remote-service.example.com/.well-known/agent.json",
)

# ルートエージェントのサブエージェントとして登録
root_agent = Agent(
    name="orchestrator",
    sub_agents=[remote_agent],
)
```

**主要コンポーネント:**

| コンポーネント | 用途 |
|--------------|------|
| `RemoteA2aAgent` | リモートA2Aエージェントを呼び出す |
| `A2aAgentExecutor` | ADKエージェントをA2Aサーバーとして公開 |
| `get_fast_api_app(a2a=True)` | A2Aエンドポイントを有効化 |

```python
# ADK エージェントを A2A サーバーとして公開
from google.adk.cli.fast_api import get_fast_api_app

app = get_fast_api_app(
    agents_dir="./agents",
    a2a=True,  # /.well-known/agent.json と A2A エンドポイントを有効化
)
```

## カスタムエージェント（BaseAgent）

### 条件分岐付きワークフロー

```python
from google.adk import Agent
from google.adk.agents import BaseAgent, SequentialAgent, LoopAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event
from typing import AsyncGenerator
from typing_extensions import override


class DocumentProcessingAgent(BaseAgent):
    """ドキュメントの種類に応じて異なる処理フローを実行する。"""

    classifier: Agent
    invoice_processor: SequentialAgent
    contract_processor: SequentialAgent
    general_processor: Agent

    model_config = {"arbitrary_types_allowed": True}

    def __init__(
        self,
        name: str,
        classifier: Agent,
        invoice_processor: SequentialAgent,
        contract_processor: SequentialAgent,
        general_processor: Agent,
    ):
        super().__init__(
            name=name,
            classifier=classifier,
            invoice_processor=invoice_processor,
            contract_processor=contract_processor,
            general_processor=general_processor,
            # sub_agents に全子エージェントを登録（必須）
            sub_agents=[
                classifier,
                invoice_processor,
                contract_processor,
                general_processor,
            ],
        )

    @override
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # 1. ドキュメント分類
        async for event in self.classifier.run_async(ctx):
            yield event

        # 2. 分類結果に基づいて処理フローを選択
        doc_type = ctx.session.state.get("doc_type", "general")

        if doc_type == "invoice":
            async for event in self.invoice_processor.run_async(ctx):
                yield event
        elif doc_type == "contract":
            async for event in self.contract_processor.run_async(ctx):
                yield event
        else:
            async for event in self.general_processor.run_async(ctx):
                yield event
```

### ステートマシン型カスタムエージェント

```python
class StateMachineAgent(BaseAgent):
    """ステートマシンとしてフローを制御するカスタムエージェント。"""

    intake_agent: Agent
    validation_agent: Agent
    processing_agent: Agent
    completion_agent: Agent

    model_config = {"arbitrary_types_allowed": True}

    def __init__(self, name: str, **agents):
        super().__init__(
            name=name,
            **agents,
            sub_agents=list(agents.values()),
        )

    @override
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        state = ctx.session.state
        current = state.get("workflow_state", "intake")
        max_retries = 3
        retries = 0

        while current != "done" and retries < max_retries:
            if current == "intake":
                async for event in self.intake_agent.run_async(ctx):
                    yield event
                current = "validation"

            elif current == "validation":
                async for event in self.validation_agent.run_async(ctx):
                    yield event
                is_valid = state.get("is_valid", False)
                current = "processing" if is_valid else "intake"
                if not is_valid:
                    retries += 1

            elif current == "processing":
                async for event in self.processing_agent.run_async(ctx):
                    yield event
                current = "completion"

            elif current == "completion":
                async for event in self.completion_agent.run_async(ctx):
                    yield event
                current = "done"

            # 状態を永続化
            state["workflow_state"] = current
```
