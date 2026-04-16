# プロジェクトセットアップ リファレンス

プロジェクト新規作成・初期セットアップ時に参照する。Core Layer、DB Layer、Annotated依存性注入、main.pyの実装パターンを含む。

## Contents

- [Core Layer（設定管理）](#core-layer設定管理) — Pydantic Settings、設定依存性、ネスト設定
- [DB Layer（セッション管理）](#db-layerセッション管理) — engine、SessionLocal、get_db()
- [Annotated依存性注入パターン](#annotated依存性注入パターン推奨) — 型エイリアス、再利用パターン
- [main.py 完全実装例](#mainpy-完全実装例) — lifespan、CORS、統一エラーハンドラ

## Core Layer（設定管理）

### Pydantic Settings（必須）

```python
# core/config.py
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """
    アプリケーション設定。

    環境変数または.envファイルから自動的に値を読み込む。
    このクラスは他のモジュールに依存しない（循環インポート回避）。
    """

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
        extra="ignore",
    )

    # Database
    DATABASE_URL: str = Field(..., description="データベース接続URL")

    # JWT
    JWT_SECRET_KEY: str = Field(..., description="JWT署名キー")
    JWT_ALGORITHM: str = Field(default="HS256", description="JWTアルゴリズム")
    ACCESS_TOKEN_EXPIRE_MINUTES: int = Field(default=30, description="アクセストークン有効期限（分）")

    # CORS
    CORS_ORIGINS: list[str] = Field(default=["*"], description="許可するオリジン")

    # Application
    DEBUG: bool = Field(default=False, description="デバッグモード")
    APP_NAME: str = Field(default="My API", description="アプリケーション名")
    APP_VERSION: str = Field(default="1.0.0", description="アプリケーションバージョン")
```

### 設定依存性

```python
# core/dependencies.py
from functools import lru_cache
from typing import Annotated

from fastapi import Depends

from core.config import Settings


@lru_cache
def get_settings() -> Settings:
    """
    設定を取得する（キャッシュ付き）。

    @lru_cacheにより、アプリケーション起動時に1回だけ
    .envファイルを読み込み、以降はキャッシュを返す。

    Returns:
        Settings: アプリケーション設定
    """
    return Settings()


# 型エイリアス
SettingsDep = Annotated[Settings, Depends(get_settings)]
```

### ネスト設定（env_nested_delimiter）

複雑な設定構造を環境変数から読み込む場合:

```python
# core/config.py
from pydantic import BaseModel
from pydantic_settings import BaseSettings, SettingsConfigDict


class DatabaseConfig(BaseModel):
    """データベース設定"""
    host: str = "localhost"
    port: int = 5432
    name: str = "mydb"


class Settings(BaseSettings):
    """
    アプリケーション設定（ネスト対応）。

    環境変数例:
        DATABASE__HOST=prod-db.example.com
        DATABASE__PORT=5432
        DATABASE__NAME=production
    """

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        env_nested_delimiter="__",  # ネスト区切り文字
        case_sensitive=False,
    )

    database: DatabaseConfig = DatabaseConfig()
    debug: bool = False
```

**使用例:**
```bash
# .env または環境変数
DATABASE__HOST=prod-db.example.com
DATABASE__PORT=5432
```

## DB Layer（セッション管理）

### DB接続・セッション管理

```python
# db/session.py
from typing import Annotated, Generator

from fastapi import Depends
from sqlalchemy import create_engine
from sqlalchemy.orm import Session, sessionmaker

from core.dependencies import get_settings


# Engine & SessionLocal（モジュール読み込み時に初期化）
_settings = get_settings()
engine = create_engine(
    _settings.DATABASE_URL,
    pool_pre_ping=True,
    pool_recycle=3600,
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


def get_db() -> Generator[Session, None, None]:
    """
    データベースセッションを取得する。

    Yields:
        Session: データベースセッション
    """
    db = SessionLocal()
    try:
        yield db
    except Exception:
        db.rollback()
        raise
    finally:
        db.close()


# 型エイリアス
DbSession = Annotated[Session, Depends(get_db)]
```

**責務分離のメリット:**
- `core/config.py` → 他に依存しない（循環インポート回避）
- `db/session.py` → `core/config.py`のみに依存
- 各モジュールの責務が明確

## Annotated依存性注入パターン（推奨）

FastAPI 0.95+では`Annotated`を使用した依存性注入が推奨される。

```python
from typing import Annotated
from fastapi import Depends
from sqlalchemy.orm import Session

from db.session import get_db
from utils.auth import get_current_user

# 型エイリアス定義（再利用可能）
DbSession = Annotated[Session, Depends(get_db)]
CurrentUser = Annotated[str, Depends(get_current_user)]


# ルーターでの使用
@router.get("/{resource_id}", response_model=ResourceResponse)
def get_resource(
    resource_id: int,
    current_user: CurrentUser,
    db: DbSession
) -> ResourceResponse:
    """IDでリソースを取得。"""
    return crud_resource.get_by_id(resource_id, db)


@router.post("", response_model=ResourceResponse, status_code=status.HTTP_201_CREATED)
def create_resource(
    data: ResourceCreate,
    current_user: CurrentUser,
    db: DbSession
) -> ResourceResponse:
    """リソースを新規作成。"""
    resource_id = crud_resource.create(data, db)
    return crud_resource.get_by_id(resource_id, db)
```

**メリット:**
- 型エイリアスで再利用可能
- エディタの型推論が向上
- コードの可読性向上

## main.py 完全実装例

```python
import logging
from contextlib import asynccontextmanager

from fastapi import FastAPI, HTTPException, Request, status
from fastapi.exceptions import RequestValidationError
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from sqlalchemy.exc import SQLAlchemyError

from core.dependencies import get_settings
from routers import resource

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# 設定を取得
settings = get_settings()


@asynccontextmanager
async def lifespan(app: FastAPI):
    """アプリケーションのライフサイクル管理"""
    logger.info("Application starting... (%s)", settings.APP_NAME)
    yield
    logger.info("Application shutting down...")


app = FastAPI(
    title=settings.APP_NAME,
    version=settings.APP_VERSION,
    lifespan=lifespan,
    debug=settings.DEBUG,
)

# ルーター登録
app.include_router(resource.router)

# CORS設定
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type", "Accept"],
)


# ヘルスチェック
@app.get("/health", tags=["system"])
def health_check():
    """ヘルスチェックエンドポイント"""
    return {"status": "healthy"}


# 統一エラーハンドラ
@app.exception_handler(RequestValidationError)
async def validation_handler(request: Request, exc: RequestValidationError):
    """バリデーションエラーハンドラ"""
    logger.warning("ValidationError: %s", exc.errors())
    return JSONResponse(
        status_code=status.HTTP_400_BAD_REQUEST,
        content={"errors": [err["msg"] for err in exc.errors()]}
    )


@app.exception_handler(HTTPException)
async def http_handler(request: Request, exc: HTTPException):
    """HTTPExceptionハンドラ"""
    logger.warning("HTTPException: %s - %s", exc.status_code, exc.detail)
    return JSONResponse(
        status_code=exc.status_code,
        content={"errors": [exc.detail]}
    )


@app.exception_handler(SQLAlchemyError)
async def db_handler(request: Request, exc: SQLAlchemyError):
    """データベースエラーハンドラ"""
    logger.error("SQLAlchemyError: %s", exc)
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"errors": ["データベースエラーが発生しました"]}
    )


@app.exception_handler(Exception)
async def general_handler(request: Request, exc: Exception):
    """汎用エラーハンドラ"""
    logger.exception("Unhandled exception: %s", exc)
    return JSONResponse(
        status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
        content={"errors": ["内部エラーが発生しました"]}
    )
```
