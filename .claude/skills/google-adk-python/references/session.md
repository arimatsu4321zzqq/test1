# セッションと状態管理

セッションのライフサイクル、状態の読み書き、output_key、PostgreSQL設定の実装パターン。

## Contents

- [セッションのライフサイクル](#セッションのライフサイクル)
- [状態の読み書き（ツール/コールバック内）](#状態の読み書きツールコールバック内)
- [output_key による自動保存](#output_key-による自動保存)
- [PostgreSQL セッション設定（本番：Cloud SQL）](#postgresql-セッション設定本番cloud-sql)

## セッションのライフサイクル

```python
from google.adk.sessions import DatabaseSessionService, InMemorySessionService

# 本番: DatabaseSessionService + Cloud SQL (PostgreSQL)
session_service = DatabaseSessionService(
    db_url="postgresql+asyncpg://user:pass@host:5432/dbname"
)

# 開発・テスト: InMemorySessionService（永続化なし）
# session_service = InMemorySessionService()

# セッション作成
session = await session_service.create_session(
    app_name="my_app",
    user_id="user_123",
    state={
        "user:language": "ja",
        "user:timezone": "Asia/Tokyo",
    },
)

# セッション取得
session = await session_service.get_session(
    app_name="my_app",
    user_id="user_123",
    session_id=session.id,
)

# セッション一覧
response = await session_service.list_sessions(
    app_name="my_app",
    user_id="user_123",
)

# セッション削除
await session_service.delete_session(
    app_name="my_app",
    user_id="user_123",
    session_id=session.id,
)
```

## 状態の読み書き（ツール/コールバック内）

```python
from google.adk import Context


def process_order(order_data: str, context: Context) -> dict:
    """注文を処理する。"""

    # --- 読み取り ---
    # セッションスコープ
    step = context.state.get("current_step", "new")
    # ユーザースコープ（全セッションで共有）
    lang = context.state.get("user:language", "ja")
    # アプリスコープ（全ユーザー・全セッションで共有）
    version = context.state.get("app:api_version", "v1")
    # 一時スコープ（この呼び出しのみ、永続化されない）
    temp = context.state.get("temp:intermediate", None)

    # --- 書き込み ---
    context.state["current_step"] = "processing"
    context.state["user:last_order_date"] = "2026-03-28"
    context.state["temp:processing_started"] = True

    return {"status": "processing"}
```

## output_key による自動保存

```python
from google.adk import Agent
from google.adk.agents import SequentialAgent

# writer の最終応答テキストが state["draft"] に自動保存される
writer = Agent(
    name="writer",
    instruction="記事を書いてください: {topic}",
    output_key="draft",
)

# reviewer は {draft} で writer の出力を参照できる
reviewer = Agent(
    name="reviewer",
    instruction="以下の記事をレビューしてください:\n{draft}",
    output_key="review",
)

pipeline = SequentialAgent(
    name="writing_pipeline",
    sub_agents=[writer, reviewer],
)
```

## PostgreSQL セッション設定（本番：Cloud SQL）

### DatabaseSessionService の初期化

```python
import os
from google.adk.sessions import DatabaseSessionService

# Cloud SQL（プライベートIP）
session_service = DatabaseSessionService(
    db_url=f"postgresql+asyncpg://{os.environ['DB_USER']}:{os.environ['DB_PASS']}"
    f"@{os.environ['DB_HOST']}:{os.environ.get('DB_PORT', '5432')}"
    f"/{os.environ['DB_NAME']}",
)

# Cloud SQL Auth Proxy 経由（Unix ソケット）
session_service = DatabaseSessionService(
    db_url="postgresql+asyncpg://user:pass@/dbname"
    "?host=/cloudsql/PROJECT:REGION:INSTANCE",
)
```

**DatabaseSessionService の特徴:**
- テーブルは自動作成される（初回接続時）
- PostgreSQL では行レベルロックで同時アクセスを制御
- セッション単位のロックで競合を防止
- スキーマバージョン管理（V0/V1）を内部で処理

### session.py モジュール例

```python
"""セッションサービスの初期化と提供。"""

import os
from functools import lru_cache

from google.adk.sessions import DatabaseSessionService, InMemorySessionService


@lru_cache(maxsize=1)
def get_session_service() -> DatabaseSessionService | InMemorySessionService:
    """環境に応じたセッションサービスを返す。"""
    db_url = os.environ.get("DATABASE_URL")
    if db_url:
        return DatabaseSessionService(db_url=db_url)

    # ローカル開発用フォールバック
    return InMemorySessionService()
```
