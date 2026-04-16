# Clerk Auth — バックエンド実装

## 目次

- [パッケージインストール](#パッケージインストール)
- [Pydantic Settings](#pydantic-settingscoreconfigpy)
- [トークン検証](#トークン検証utilsauthpy)
- [ルーターでの使用例](#ルーターでの使用例)
- [RBAC](#rbacロールベースアクセス制御)
- [CORS設定](#cors設定mainpy)
- [環境変数テンプレート](#環境変数テンプレート)

---

## パッケージインストール

```bash
pip install "PyJWT[crypto]" requests
# 管理API（ユーザー取得等）が必要な場合のみ:
pip install clerk-backend-api
```

## Pydantic Settings（core/config.py）

fastapi-devの`Settings`クラスにClerk関連フィールドを追加する。

```python
# core/config.py
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    # ... 既存の設定 ...

    # Clerk認証
    CLERK_JWKS_URL: str
    CLERK_ISSUER: str
    CLERK_AUTHORIZED_PARTIES: str  # カンマ区切り
    CLERK_SECRET_KEY: str = ""  # 管理API使用時のみ

    @property
    def clerk_authorized_parties_list(self) -> list[str]:
        return [p.strip() for p in self.CLERK_AUTHORIZED_PARTIES.split(",") if p.strip()]

    model_config = {"env_file": ".env"}
```

## トークン検証（utils/auth.py）

```python
# utils/auth.py
import logging
from dataclasses import dataclass, field
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from jwt import PyJWKClient

from core.config import Settings
from core.dependencies import get_settings

logger = logging.getLogger(__name__)
security = HTTPBearer()

# JWKSクライアント（モジュールレベルでキャッシュ）
_jwks_clients: dict[str, PyJWKClient] = {}


def _get_jwks_client(jwks_url: str) -> PyJWKClient:
    """JWKSクライアントをURLごとにキャッシュして返す。"""
    if jwks_url not in _jwks_clients:
        _jwks_clients[jwks_url] = PyJWKClient(jwks_url, cache_keys=True)
    return _jwks_clients[jwks_url]


def verify_clerk_token(token: str, settings: Settings) -> dict:
    """
    ClerkのJWTトークンをJWKS公開鍵で検証する。

    Args:
        token: JWTトークン
        settings: アプリケーション設定

    Returns:
        デコードされたペイロード

    Raises:
        HTTPException: トークン期限切れ（401）、無効なトークン（401）、不正なオリジン（403）
    """
    jwks_client = _get_jwks_client(settings.CLERK_JWKS_URL)
    try:
        signing_key = jwks_client.get_signing_key_from_jwt(token)
        payload = jwt.decode(
            token,
            signing_key.key,
            algorithms=["RS256"],
            issuer=settings.CLERK_ISSUER,
            options={"verify_aud": False},  # Clerkはaudクレームを使用しない
        )
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="トークンの有効期限が切れています",
        )
    except jwt.InvalidTokenError as e:
        logger.warning("無効なトークン: %s", e)
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="無効なトークンです",
        )

    # azp（authorized parties）検証 — CSRF防止に必須
    azp = payload.get("azp")
    if azp and azp not in settings.clerk_authorized_parties_list:
        logger.warning("不正なauthorized party: %s", azp)
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="不正なリクエスト元です",
        )

    return payload


@dataclass
class AuthenticatedUser:
    """認証済みユーザー情報。Dependsで注入して使用する。"""

    user_id: str
    session_id: str
    org_id: str | None = None
    org_slug: str | None = None
    org_role: str | None = None
    org_permissions: list[str] = field(default_factory=list)
    claims: dict = field(default_factory=dict)


def _parse_org_permissions(per_value: str | list | None) -> list[str]:
    """JWT v1（配列）とv2（カンマ区切り文字列）の両方に対応する。"""
    if per_value is None:
        return []
    if isinstance(per_value, list):
        return per_value
    return [p.strip() for p in per_value.split(",") if p.strip()]


def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    settings: Settings = Depends(get_settings),
) -> AuthenticatedUser:
    """
    現在の認証済みユーザーを取得する。

    Args:
        credentials: 認証情報
        settings: アプリケーション設定

    Returns:
        AuthenticatedUser
    """
    payload = verify_clerk_token(credentials.credentials, settings)
    user_id = payload.get("sub")
    if not user_id:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="ユーザーIDが見つかりません",
        )

    org_claims = payload.get("o", {})
    return AuthenticatedUser(
        user_id=user_id,
        session_id=payload.get("sid", ""),
        org_id=org_claims.get("id"),
        org_slug=org_claims.get("slg"),
        org_role=org_claims.get("rol"),
        org_permissions=_parse_org_permissions(org_claims.get("per")),
        claims=payload,
    )


# 型エイリアス（fastapi-devパターンに準拠）
CurrentUser = Annotated[AuthenticatedUser, Depends(get_current_user)]
```

## ルーターでの使用例

```python
# routers/user.py
from fastapi import APIRouter

from utils.auth import CurrentUser

router = APIRouter(prefix="/api/v1/users", tags=["users"])


@router.get("/me")
async def get_my_profile(user: CurrentUser):
    """現在のユーザー情報を返す。"""
    return {
        "user_id": user.user_id,
        "org_id": user.org_id,
        "org_role": user.org_role,
    }
```

## RBAC（ロールベースアクセス制御）

> **JWT v2対応**: v2ではロールに`org:` prefixがなく（例: `"admin"`）、パーミッションはカンマ区切り文字列（例: `"manage,read"`）。`_parse_org_permissions()`で正規化済みのため、`require_permission()`には短縮形（例: `"manage"`）を渡す。

```python
# utils/auth.py（追加）
from typing import Callable


def require_permission(permission: str) -> Callable:
    """
    指定パーミッションを要求する依存関数を返す。

    使用例（JWT v2形式）:
        @router.delete("/teams/{team_id}")
        async def delete_team(
            team_id: str,
            user: AuthenticatedUser = Depends(require_permission("manage")),
        ):
    """
    def checker(user: CurrentUser) -> AuthenticatedUser:
        if permission not in user.org_permissions:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"権限が不足しています: {permission}",
            )
        return user
    return checker


def require_org_role(role: str) -> Callable:
    """
    指定組織ロールを要求する依存関数を返す。

    使用例（JWT v2形式、org: prefix不要）:
        @router.post("/settings")
        async def update_settings(
            user: AuthenticatedUser = Depends(require_org_role("admin")),
        ):
    """
    def checker(user: CurrentUser) -> AuthenticatedUser:
        if user.org_role != role:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"ロールが不足しています: {role}",
            )
        return user
    return checker
```

## CORS設定（main.py）

```python
# main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from core.config import Settings
from core.dependencies import get_settings

app = FastAPI()

settings = get_settings()

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.clerk_authorized_parties_list,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["Authorization", "Content-Type", "Accept"],
)
```

## 環境変数テンプレート

```bash
# .env（バックエンド）
CLERK_JWKS_URL=https://<instance>.clerk.accounts.dev/.well-known/jwks.json
CLERK_ISSUER=https://<instance>.clerk.accounts.dev
CLERK_AUTHORIZED_PARTIES=http://localhost:5173,https://yourdomain.com
# 管理APIが必要な場合のみ:
# CLERK_SECRET_KEY=sk_test_xxxxx
```

```bash
# .env（フロントエンド）
VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxxxx
VITE_API_URL=http://localhost:8000
```
