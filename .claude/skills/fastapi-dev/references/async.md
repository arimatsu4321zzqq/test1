# 非同期パターン リファレンス

高パフォーマンスが必要な場合の非同期実装パターン。同期パターンとの使い分け指針も含む。

## Contents

- [非同期DB接続（asyncpg + SQLAlchemy 2.0）](#非同期db接続asyncpg--sqlalchemy-20)
- [非同期CRUD操作](#非同期crud操作)
- [非同期ルーター](#非同期ルーター)
- [外部API呼び出し（httpx）](#外部api呼び出しhttpx)
- [バックグラウンドタスク](#バックグラウンドタスク)
- [同期/非同期の使い分け](#同期非同期の使い分け)

## 非同期DB接続（asyncpg + SQLAlchemy 2.0）

```python
# db/async_session.py
import logging
from typing import Annotated, AsyncGenerator

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from core.dependencies import get_settings

logger = logging.getLogger(__name__)


# 非同期エンジン作成（モジュール読み込み時に初期化）
_settings = get_settings()
async_engine = create_async_engine(
    _settings.DATABASE_URL.replace("postgresql://", "postgresql+asyncpg://"),
    pool_pre_ping=True,
    pool_recycle=3600,
)

AsyncSessionLocal = async_sessionmaker(
    async_engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autocommit=False,
    autoflush=False,
)


async def get_async_db() -> AsyncGenerator[AsyncSession, None]:
    """
    非同期データベースセッションを取得する。

    Yields:
        AsyncSession: 非同期データベースセッション
    """
    async with AsyncSessionLocal() as session:
        try:
            yield session
        except Exception as e:
            logger.error("Database error: %s", e)
            await session.rollback()
            raise


# 型エイリアス
AsyncDbSession = Annotated[AsyncSession, Depends(get_async_db)]
```

## 非同期CRUD操作

```python
from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncSession

from db.async_session import AsyncDbSession


async def get_by_id_async(resource_id: int, db: AsyncSession) -> Row:
    """
    IDでリソースを非同期取得する。

    Args:
        resource_id: リソースID
        db: 非同期データベースセッション

    Returns:
        リソース情報（Row）

    Raises:
        HTTPException: リソースが見つからない場合（404）
    """
    sql = text("SELECT id, name, description, created_at FROM resources WHERE id = :id")
    result = await db.execute(sql, {"id": resource_id})
    row = result.fetchone()
    if not row:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="リソースが見つかりません"
        )
    return row


async def create_async(data: ResourceCreate, db: AsyncSession) -> int:
    """
    リソースを非同期で新規作成する。

    Args:
        data: 作成するリソースデータ
        db: 非同期データベースセッション

    Returns:
        作成されたリソースのID

    Raises:
        HTTPException: 作成失敗時（500）
    """
    try:
        sql = text("""
            INSERT INTO resources (name, description)
            VALUES (:name, :description)
            RETURNING id
        """)
        result = await db.execute(sql, {
            "name": data.name,
            "description": data.description
        })
        await db.commit()
        return result.fetchone()[0]
    except Exception as e:
        logger.error("リソース作成エラー: %s", e)
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="リソースの作成に失敗しました"
        )
```

## 非同期ルーター

```python
from fastapi import APIRouter, status

from db.async_session import AsyncDbSession
from schemas.resource import ResourceCreate, ResourceResponse
from cruds import resource_async as crud_resource
from utils.auth import CurrentUser

router = APIRouter(prefix="/api/v1/resources", tags=["resources"])


@router.get("/{resource_id}", response_model=ResourceResponse)
async def get_resource(
    resource_id: int,
    current_user: CurrentUser,
    db: AsyncDbSession
) -> ResourceResponse:
    """IDでリソースを非同期取得。"""
    return await crud_resource.get_by_id_async(resource_id, db)


@router.post("", response_model=ResourceResponse, status_code=status.HTTP_201_CREATED)
async def create_resource(
    data: ResourceCreate,
    current_user: CurrentUser,
    db: AsyncDbSession
) -> ResourceResponse:
    """リソースを非同期で新規作成。"""
    resource_id = await crud_resource.create_async(data, db)
    return await crud_resource.get_by_id_async(resource_id, db)
```

## 外部API呼び出し（httpx）

httpxクライアントは`lifespan`でライフサイクルを管理し、シャットダウン時に確実にクローズする。

```python
import httpx
import logging
from fastapi import HTTPException, status

logger = logging.getLogger(__name__)

# lifespan内で初期化・クローズする（main.pyのlifespan参照）
# app.state.http_client = httpx.AsyncClient(timeout=30.0)
# yield
# await app.state.http_client.aclose()

http_client: httpx.AsyncClient  # lifespan経由で注入


async def fetch_external_data(url: str) -> dict:
    """
    外部APIからデータを非同期取得する。

    Args:
        url: リクエストURL

    Returns:
        レスポンスJSON

    Raises:
        HTTPException: リクエストタイムアウト（504）、その他エラー（502）
    """
    try:
        response = await http_client.get(url)
        response.raise_for_status()
        return response.json()
    except httpx.TimeoutException:
        logger.error("外部API タイムアウト: %s", url)
        raise HTTPException(
            status_code=status.HTTP_504_GATEWAY_TIMEOUT,
            detail="外部サービスへの接続がタイムアウトしました"
        )
    except httpx.HTTPStatusError as e:
        logger.error("外部API HTTPエラー: %s", e.response.status_code)
        raise HTTPException(
            status_code=status.HTTP_502_BAD_GATEWAY,
            detail="外部サービスからエラーが返されました"
        )
    except Exception as e:
        logger.exception("外部API 予期せぬエラー: %s", e)
        raise HTTPException(
            status_code=status.HTTP_502_BAD_GATEWAY,
            detail="外部サービスとの通信に失敗しました"
        )
```

## バックグラウンドタスク

```python
from fastapi import BackgroundTasks
import logging

logger = logging.getLogger(__name__)


def send_notification(email: str, message: str) -> None:
    """
    通知をバックグラウンドで送信する。

    Args:
        email: 送信先メールアドレス
        message: 通知メッセージ
    """
    # 実際のメール送信処理
    logger.info("通知送信: %s - %s", email, message)


@router.post("/{resource_id}/notify")
async def notify_resource_created(
    resource_id: int,
    background_tasks: BackgroundTasks,
    current_user: CurrentUser,
    db: AsyncDbSession
) -> dict:
    """リソース作成通知をバックグラウンドで送信。"""
    resource = await crud_resource.get_by_id_async(resource_id, db)

    # バックグラウンドタスクに追加（レスポンス後に実行）
    background_tasks.add_task(
        send_notification,
        email="admin@example.com",
        message=f"リソース '{resource.name}' が作成されました"
    )

    return {"message": "通知をキューに追加しました"}
```

## 同期/非同期の使い分け

- **同期（def）**: シンプルなCRUD、DB操作のみ
- **非同期（async def）**: 外部API呼び出し、複数I/O操作、高並行処理
