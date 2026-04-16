# Cloud Run デプロイ・マルチエージェント設計パターン

## Contents

- [Cloud Run デプロイ](#cloud-run-デプロイ) — 方法1（get_fast_api_app）・方法2（カスタムFastAPI）・Dockerfile・デプロイコマンド
- [マルチエージェント設計パターン](#マルチエージェント設計パターン) — LLM駆動ルーティング・並列リサーチ・反復改善・条件分岐
- [トラブルシューティング](#トラブルシューティング)

## Cloud Run デプロイ

### 方法1: get_fast_api_app を使用（推奨）

ADK 組み込みの FastAPI アプリを使用する方法。エンドポイント・UI を ADK が自動構成する。

**main.py:**

```python
import os
import uvicorn
from google.adk.cli.fast_api import get_fast_api_app

# ADK の組み込み FastAPI アプリを取得
app = get_fast_api_app(
    agents_dir=os.path.dirname(os.path.abspath(__file__)),
    session_service_uri=os.environ.get(
        "DATABASE_URL",
        "postgresql+asyncpg://user:pass@host:5432/dbname",
    ),
    allow_origins=["*"],
    web=True,  # 開発用 UI を有効化（本番では False）
)

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

**agents/\_\_init\_\_.py:**

```python
from agents.root_agent import root_agent  # noqa: F401
```

**agents/root_agent.py:**

```python
from google.adk import Agent
from tools.customer_tools import get_customer, search_orders

root_agent = Agent(
    name="customer_support",
    model="gemini-2.5-flash",
    instruction="あなたはカスタマーサポートエージェントです。",
    tools=[get_customer, search_orders],
)
```

### 方法2: カスタム FastAPI（Runner を直接管理）

Runner を直接管理し、独自エンドポイントを構築する方法。**fastapi-dev スキルの規約に従う。**

**main.py:**

```python
import os
from contextlib import asynccontextmanager

import uvicorn
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from google.adk import Agent, Runner
from google.adk.sessions import DatabaseSessionService
from google.genai import types
from pydantic import BaseModel

from agents.root_agent import root_agent
from session import get_session_service


@asynccontextmanager
async def lifespan(app: FastAPI):
    # 起動時の初期化
    app.state.session_service = get_session_service()
    app.state.runner = Runner(
        agent=root_agent,
        app_name=os.environ.get("APP_NAME", "my_agent"),
        session_service=app.state.session_service,
    )
    yield
    # シャットダウン時のクリーンアップ


app = FastAPI(lifespan=lifespan)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)


class ChatRequest(BaseModel):
    user_id: str
    session_id: str
    message: str


class ChatResponse(BaseModel):
    response: str
    session_id: str


@app.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    content = types.Content(
        role="user",
        parts=[types.Part(text=request.message)],
    )

    runner: Runner = app.state.runner
    final_text = ""

    async for event in runner.run_async(
        user_id=request.user_id,
        session_id=request.session_id,
        new_message=content,
    ):
        if event.is_final_response() and event.content:
            for part in event.content.parts or []:
                if hasattr(part, "text") and part.text:
                    final_text += part.text

    return ChatResponse(
        response=final_text,
        session_id=request.session_id,
    )


@app.post("/sessions")
async def create_session(user_id: str):
    session_service = app.state.session_service
    session = await session_service.create_session(
        app_name=os.environ.get("APP_NAME", "my_agent"),
        user_id=user_id,
    )
    return {"session_id": session.id}


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

### Dockerfile

```dockerfile
FROM python:3.13-slim

WORKDIR /app

# 依存関係インストール
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 非 root ユーザー
RUN adduser --disabled-password --gecos "" appuser \
    && chown -R appuser:appuser /app
COPY --chown=appuser:appuser . .
USER appuser

# Cloud Run は PORT 環境変数を設定する
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

### requirements.txt

```
google-adk
asyncpg
uvicorn[standard]
```

### デプロイコマンド

```bash
# 方法 A: adk deploy コマンド
export GOOGLE_CLOUD_PROJECT="your-project"
export GOOGLE_CLOUD_LOCATION="us-central1"

adk deploy cloud_run \
    --project=$GOOGLE_CLOUD_PROJECT \
    --region=$GOOGLE_CLOUD_LOCATION \
    --service_name=my-agent-service \
    --app_name=my_agent \
    --with_ui \
    ./agents

# 方法 B: gcloud 直接デプロイ
gcloud run deploy my-agent-service \
    --source . \
    --region us-central1 \
    --project my-project \
    --set-env-vars="\
GOOGLE_CLOUD_PROJECT=my-project,\
GOOGLE_CLOUD_LOCATION=us-central1,\
GOOGLE_GENAI_USE_VERTEXAI=True,\
DATABASE_URL=postgresql+asyncpg://user:pass@10.0.0.1:5432/agentdb"
```

### Cloud SQL 接続パターン

```bash
# Cloud SQL Auth Proxy（サイドカー / Cloud Run 直接接続）
gcloud run deploy my-agent-service \
    --source . \
    --region us-central1 \
    --add-cloudsql-instances=PROJECT:REGION:INSTANCE \
    --set-env-vars="\
DATABASE_URL=postgresql+asyncpg://user:pass@/dbname?host=/cloudsql/PROJECT:REGION:INSTANCE"

# プライベート IP（VPC コネクタ経由）
gcloud run deploy my-agent-service \
    --source . \
    --region us-central1 \
    --vpc-connector=my-vpc-connector \
    --set-env-vars="\
DATABASE_URL=postgresql+asyncpg://user:pass@10.0.0.1:5432/agentdb"
```

### ADK 組み込み API エンドポイント

`get_fast_api_app` 使用時に利用可能:

| メソッド | パス | 説明 |
|---------|------|------|
| `GET` | `/list-apps` | 利用可能なエージェントアプリ一覧 |
| `POST` | `/apps/{app}/users/{user}/sessions/{session}` | セッション作成・更新 |
| `POST` | `/run_sse` | エージェント実行（SSE ストリーミング対応） |

## マルチエージェント設計パターン

### パターン1: LLM 駆動の自動ルーティング

```python
from google.adk import Agent

# 各サブエージェントに description を設定
# LLM が description を見て適切なエージェントに自動ルーティング
billing_agent = Agent(
    name="billing_agent",
    model="gemini-2.5-flash",
    description="請求・支払いに関する問い合わせを処理する",
    instruction="請求に関する質問に答えてください。",
    tools=[get_invoice, process_payment],
)

shipping_agent = Agent(
    name="shipping_agent",
    model="gemini-2.5-flash",
    description="配送状況・配送先変更に関する問い合わせを処理する",
    instruction="配送に関する質問に答えてください。",
    tools=[track_shipment, update_address],
)

returns_agent = Agent(
    name="returns_agent",
    model="gemini-2.5-flash",
    description="返品・交換に関する問い合わせを処理する",
    instruction="返品・交換に関する質問に答えてください。",
    tools=[create_return, check_return_status],
)

# ルートエージェント — ユーザーの意図に基づいて自動的にサブエージェントに転送
root_agent = Agent(
    name="customer_support",
    model="gemini-2.5-flash",
    instruction="""あなたはカスタマーサポートの窓口です。
ユーザーの問い合わせ内容に応じて適切な専門エージェントに引き継いでください。""",
    sub_agents=[billing_agent, shipping_agent, returns_agent],
)
```

### パターン2: 並列リサーチ → 統合

```python
from google.adk import Agent
from google.adk.agents import ParallelAgent, SequentialAgent

# 3つの情報源から並列で収集
source_a = Agent(name="source_a", output_key="data_a", ...)
source_b = Agent(name="source_b", output_key="data_b", ...)
source_c = Agent(name="source_c", output_key="data_c", ...)

collector = ParallelAgent(
    name="data_collector",
    sub_agents=[source_a, source_b, source_c],
)

# 収集データを統合
integrator = Agent(
    name="integrator",
    instruction="以下のデータを統合分析してください:\n{data_a}\n{data_b}\n{data_c}",
    output_key="integrated_result",
)

full_pipeline = SequentialAgent(
    name="analysis_pipeline",
    sub_agents=[collector, integrator],
)
```

### パターン3: 反復改善ループ + 後処理

```python
from google.adk import Agent, Context
from google.adk.agents import LoopAgent, SequentialAgent


def approve_and_exit(context: Context) -> dict:
    """品質を承認してループを終了する。"""
    context.actions.escalate = True
    context.actions.skip_summarization = True
    return {"approved": True}


draft_writer = Agent(name="draft_writer", output_key="draft", ...)
reviewer = Agent(
    name="reviewer",
    instruction="以下のドラフトを評価:\n{draft}\n品質OKなら approve_and_exit を呼ぶ。",
    tools=[approve_and_exit],
    output_key="review_feedback",
)

review_loop = LoopAgent(
    name="review_loop",
    sub_agents=[draft_writer, reviewer],
    max_iterations=3,
)

formatter = Agent(name="formatter", instruction="最終ドラフト:\n{draft}", output_key="final")

full_flow = SequentialAgent(
    name="content_pipeline",
    sub_agents=[review_loop, formatter],
)
```

### パターン4: カスタム条件分岐

```python
from google.adk import Agent
from google.adk.agents import BaseAgent
from google.adk.agents.invocation_context import InvocationContext
from google.adk.events import Event
from typing import AsyncGenerator
from typing_extensions import override


class PriorityRouter(BaseAgent):
    """優先度に基づいてルーティングするカスタムエージェント。"""

    triage_agent: Agent
    high_priority_agent: Agent
    normal_agent: Agent

    model_config = {"arbitrary_types_allowed": True}

    def __init__(self, name, triage_agent, high_priority_agent, normal_agent):
        super().__init__(
            name=name,
            triage_agent=triage_agent,
            high_priority_agent=high_priority_agent,
            normal_agent=normal_agent,
            sub_agents=[triage_agent, high_priority_agent, normal_agent],
        )

    @override
    async def _run_async_impl(
        self, ctx: InvocationContext
    ) -> AsyncGenerator[Event, None]:
        # トリアージ
        async for event in self.triage_agent.run_async(ctx):
            yield event

        priority = ctx.session.state.get("priority", "normal")

        if priority == "high":
            async for event in self.high_priority_agent.run_async(ctx):
                yield event
        else:
            async for event in self.normal_agent.run_async(ctx):
                yield event
```

## トラブルシューティング

| 問題 | 原因 | 解決策 |
|------|------|--------|
| エージェントがツールを使用しない | instruction が曖昧 | ツール使用条件を instruction に明記する |
| `{key}` が展開されない | state にキーがない | `{key?}` で省略可能にするか、前段で `output_key` を設定する |
| LoopAgent が終了しない | 終了条件が不明確 | `max_iterations` を設定 + ツールで `context.actions.escalate = True` |
| ParallelAgent の結果が欠落 | ブランチ分離 | 各エージェントの `output_key` を一意にする |
| AgentTool で `ValueError` | 同一インスタンスの重複登録 | エージェントごとに別インスタンスを作成する |
| `output_schema` 使用時にツールが呼べない | 仕様上の制約 | `output_schema` と `tools` は併用不可 |
| state 変更が永続化されない | `session.state` を直接変更 | `context.state` 経由で更新する |
| PostgreSQL タイムゾーンエラー | offset-naive/aware 不一致 | asyncpg + SQLAlchemy の最新版にアップデート |
| Cloud Run でセッションが消える | InMemorySessionService 使用 | `DatabaseSessionService` に切り替える |
| `name` にハイフンを使うとエラー | Python 識別子制約 | アンダースコア `_` を使用する |
| `"user"` をエージェント名にするとエラー | 予約語 | 別の名前（`user_agent` 等）を使用する |
| デフォルトモデルが見つからない | API キー未設定 | `GOOGLE_API_KEY` or `GOOGLE_GENAI_USE_VERTEXAI` を設定 |
