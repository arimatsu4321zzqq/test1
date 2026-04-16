# Google ADK Python 命名規則・コーディング規約

## 命名規則

### エージェント名

| 対象 | 規則 | 例 |
|------|------|-----|
| ルートエージェント | `<domain>_agent` | `support_agent`, `sales_agent` |
| サブエージェント | `<role>_agent` | `researcher_agent`, `writer_agent` |
| ワークフロー | `<purpose>_<type>` | `review_pipeline`, `research_loop` |
| カスタム | `<Purpose>Agent`（クラス名） | `StoryFlowAgent`, `RouterAgent` |

```python
# OK
root_agent = Agent(name="customer_support_agent", ...)
greeter = Agent(name="greeter_agent", ...)

# NG — ハイフン不可（Python 識別子制約）
root_agent = Agent(name="customer-support", ...)
# NG — "user" は予約語
agent = Agent(name="user", ...)
```

### ツール関数名

| 規則 | 例 |
|------|-----|
| snake_case で動詞始まり | `get_weather`, `search_documents`, `create_order` |
| 非同期は同名（`async def`） | `async def fetch_data(...)` |

### 状態キー

| スコープ | 命名規則 | 例 |
|---------|---------|-----|
| セッション | snake_case | `current_step`, `order_id` |
| ユーザー | `user:` + snake_case | `user:language`, `user:timezone` |
| アプリ | `app:` + snake_case | `app:model_version`, `app:feature_flags` |
| 一時 | `temp:` + snake_case | `temp:retry_count`, `temp:intermediate_result` |

### output_key

| 規則 | 例 |
|------|-----|
| エージェントの出力内容を表す名詞 | `draft`, `review_feedback`, `search_results` |
| 後続エージェントが `{key}` で参照 | `{draft}`, `{review_feedback}` |

### ファイル命名

| ディレクトリ | ファイル名規則 | 例 |
|------------|-------------|-----|
| `agents/` | `<domain>_agent.py` | `customer_agent.py` |
| `tools/` | `<domain>_tools.py` | `search_tools.py`, `db_tools.py` |
| `callbacks/` | `<purpose>.py` | `logging.py`, `auth_guard.py` |
| `schemas/` | `<domain>.py` | `order.py`, `user.py` |

## コーディング規約

### import 順序

```python
# 1. 標準ライブラリ
import asyncio
import logging
from typing import Any

# 2. サードパーティ
from pydantic import BaseModel

# 3. google-adk（公開API優先）
from google.adk import Agent, Context, Runner
from google.adk.agents import SequentialAgent, ParallelAgent, LoopAgent, BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event, EventActions
from google.adk.sessions import DatabaseSessionService
from google.adk.tools.agent_tool import AgentTool
from google.adk.tools import LongRunningFunctionTool, MCPToolset  # 必要に応じて
from google.adk.plugins import GlobalInstructionPlugin  # Plugins 使用時
from google.genai import types

# 4. ローカル
from tools.search_tools import search_documents
from schemas.order import OrderInput
```

### ツール関数の書き方

```python
# 必須: 型ヒント + docstring（LLM がツール選択に使う）
def get_order_status(order_id: str, context: Context) -> dict:
    """注文のステータスを取得する。

    Args:
        order_id: 注文ID（例: ORD-12345）

    Returns:
        注文ステータス情報（status, updated_at を含む）
    """
    # context パラメータは型アノテーションで自動検出される
    # LLM には公開されない（引数リストから除外される）
    user_id = context.state.get("user:id")
    # ... 実装
    return {"status": "shipped", "updated_at": "2026-03-28"}
```

### instruction の書き方

```python
agent = Agent(
    name="support_agent",
    instruction="""あなたはカスタマーサポートエージェントです。

## 役割
- 注文に関する問い合わせに対応する
- 必要に応じてツールを使用して情報を取得する

## ツール使用ルール
- 注文ID が提示されたら get_order_status を呼び出す
- 返品リクエストには create_return_request を使用する

## 制約
- ユーザーの個人情報は応答に含めない
- 対応できない問題は escalate_to_human で人間に引き継ぐ

## コンテキスト
ユーザーの言語: {user:language?}
""",
)
```

### エラーハンドリング

```python
# ツール内のエラーは dict で返す（例外を投げない）
def risky_operation(param: str) -> dict:
    """外部APIを呼び出す。"""
    try:
        result = external_api_call(param)
        return {"success": True, "data": result}
    except ExternalApiError as e:
        return {"success": False, "error": str(e)}


# コールバックでのエラーハンドリング
def on_model_error(
    context: Context,
    llm_request: "LlmRequest",
    error: Exception,
) -> "LlmResponse | None":
    """LLM エラー時のフォールバック。"""
    logging.error(f"LLM error: {error}")
    # None を返すとデフォルトのエラー処理が行われる
    # LlmResponse を返すとエラーを置換できる
    return None
```

### テストパターン

```python
import pytest
from google.adk import Agent, Runner
from google.adk.sessions import InMemorySessionService
from google.genai import types


@pytest.fixture
def session_service():
    """テスト用 InMemorySessionService。"""
    return InMemorySessionService()


@pytest.fixture
def runner(session_service):
    """テスト用 Runner。"""
    agent = Agent(
        name="test_agent",
        model="gemini-2.5-flash",
        instruction="テスト用エージェント",
        tools=[],
    )
    return Runner(
        agent=agent,
        app_name="test_app",
        session_service=session_service,
    )


@pytest.mark.asyncio
async def test_agent_responds(runner, session_service):
    """エージェントが応答を返すことを確認。"""
    await session_service.create_session(
        app_name="test_app",
        user_id="test_user",
        session_id="test_session",
    )

    content = types.Content(
        role="user",
        parts=[types.Part(text="Hello")],
    )

    events = []
    async for event in runner.run_async(
        user_id="test_user",
        session_id="test_session",
        new_message=content,
    ):
        events.append(event)

    final_events = [e for e in events if e.is_final_response()]
    assert len(final_events) > 0


# run_debug によるシンプルなテスト
@pytest.mark.asyncio
async def test_with_run_debug(runner):
    """run_debug でシンプルにテスト。"""
    events = await runner.run_debug("2+2は?")
    assert any(e.is_final_response() for e in events)
```

## ruff 設定

```toml
# pyproject.toml
[tool.ruff]
target-version = "py310"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "W", "I", "UP", "B", "SIM", "TCH"]
ignore = ["E501"]

[tool.ruff.lint.isort]
known-first-party = ["agents", "tools", "callbacks", "schemas"]

[tool.ruff.format]
quote-style = "double"
```
