# 認証 リファレンス

認証機能の実装時に参照する。以下は汎用JWT認証パターン（対称鍵方式）の例。Clerk認証を使用する場合は **clerk-auth** スキルの [reference.md](../../clerk-auth/reference.md) を参照。

## JWT認証パターン

```python
# utils/auth.py
import logging
from typing import Annotated

import jwt
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

from core.config import Settings
from core.dependencies import get_settings

logger = logging.getLogger(__name__)
security = HTTPBearer()


def verify_jwt_token(token: str, settings: Settings) -> dict:
    """JWTトークンを検証する（対称鍵方式）。"""
    try:
        return jwt.decode(
            token,
            settings.JWT_SECRET_KEY,
            algorithms=[settings.JWT_ALGORITHM]
        )
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="トークンの有効期限が切れています"
        )
    except jwt.InvalidTokenError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="無効なトークンです"
        )


def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    settings: Settings = Depends(get_settings)
) -> str:
    """現在のユーザーIDを取得する。"""
    payload = verify_jwt_token(credentials.credentials, settings)
    user_id = payload.get("sub")
    if not user_id:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="ユーザーIDが見つかりません"
        )
    return user_id


# 型エイリアス（再利用可能）
CurrentUser = Annotated[str, Depends(get_current_user)]
```
