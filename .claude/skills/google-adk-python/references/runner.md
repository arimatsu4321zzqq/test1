# App・Runner・RunConfig

App クラスによる統合管理、Runner の実行パターン、RunConfig の設定。

## Contents

- [App による統合管理](#app-による統合管理) — Plugins・圧縮・キャッシュ
- [RunConfig](#runconfig)
- [基本実行（本番用）](#基本実行本番用)
- [デバッグ実行](#デバッグ実行)
- [同期実行（テスト・スクリプト用）](#同期実行テストスクリプト用)
- [InMemoryRunner（テスト・プロトタイプ用）](#inmemoryrunnerテストプロトタイプ用)

## App による統合管理

```python
from google.adk import Agent, Runner
from google.adk.apps.app import App, EventsCompactionConfig, ResumabilityConfig

root_agent = Agent(
    name="my_agent",
    model="gemini-2.5-flash",
    instruction="あなたはアシスタントです。",
    tools=[...],
)

app = App(
    name="my_app",
    root_agent=root_agent,

    # Plugins（アプリ全体に適用される機能拡張）
    plugins=[
        GlobalInstructionPlugin(
            instruction="全エージェント共通: 日本語で応答すること。"
        ),
        # DebugLoggingPlugin(),  # デバッグ時
    ],

    # イベント圧縮（長い会話のコンテキスト管理）
    events_compaction_config=EventsCompactionConfig(
        compaction_interval=10,       # N回の呼び出しごとに圧縮
        overlap_size=2,               # 圧縮時に残すイベント数
        token_threshold=100_000,      # トークン閾値
        event_retention_size=20,      # 保持するイベント数
    ),

    # セッション再開可能性
    resumability_config=ResumabilityConfig(is_resumable=True),
)

runner = Runner(
    app=app,
    session_service=session_service,
)
```

## RunConfig

```python
from google.adk.agents.run_config import RunConfig, StreamingMode

run_config = RunConfig(
    streaming_mode=StreamingMode.SSE,   # SSE ストリーミング
    max_llm_calls=500,                  # LLM 呼び出し上限
)

async for event in runner.run_async(
    user_id="user_1",
    session_id="session_1",
    new_message=content,
    run_config=run_config,
):
    process(event)
```

## 基本実行（本番用）

```python
import asyncio
from google.adk import Agent, Runner
from google.adk.sessions import DatabaseSessionService, InMemorySessionService
from google.genai import types

# エージェント定義
root_agent = Agent(
    name="assistant",
    model="gemini-2.5-flash",
    instruction="あなたは親切なアシスタントです。",
    tools=[get_weather, search_documents],
)

# セッション・Runner 設定
# 本番: Cloud SQL (PostgreSQL)
session_service = DatabaseSessionService(
    db_url="postgresql+asyncpg://user:pass@localhost:5432/mydb"
)
# 開発: InMemorySessionService()
# session_service = InMemorySessionService()

runner = Runner(
    agent=root_agent,
    app_name="my_app",
    session_service=session_service,
)


async def chat(user_id: str, session_id: str, message: str) -> str:
    """ユーザーメッセージを処理して応答を返す。"""
    content = types.Content(
        role="user",
        parts=[types.Part(text=message)],
    )

    final_text = ""
    async for event in runner.run_async(
        user_id=user_id,
        session_id=session_id,
        new_message=content,
    ):
        if event.is_final_response() and event.content:
            for part in event.content.parts or []:
                if hasattr(part, "text") and part.text:
                    final_text += part.text

    return final_text
```

## デバッグ実行

```python
# 単一メッセージ
events = await runner.run_debug("東京の天気は?")

# 複数ターン
events = await runner.run_debug([
    "こんにちは!",
    "東京の天気を教えて",
    "大阪も教えて",
])
```

## 同期実行（テスト・スクリプト用）

```python
for event in runner.run(
    user_id="test_user",
    session_id="test_session",
    new_message=content,
):
    if event.is_final_response():
        print(event.content)
```

## InMemoryRunner（テスト・プロトタイプ用）

```python
from google.adk.runners import InMemoryRunner

# Runner + InMemorySessionService を一体化した便利クラス
runner = InMemoryRunner(
    agent=root_agent,
    app_name="test_app",
)

# run_debug() で素早くテスト
events = await runner.run_debug("こんにちは")
```
