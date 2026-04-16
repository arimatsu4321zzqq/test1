# Clerk Auth — Core 3移行・代替パッケージ

## 目次

- [Core 3移行ガイド](#core-3移行ガイド)
- [clerk-backend-api公式SDK（代替手段）](#clerk-backend-api公式sdk代替手段)
- [fastapi-clerk-authパッケージ（代替手段）](#fastapi-clerk-authパッケージ代替手段)

---

## Core 3移行ガイド

`@clerk/clerk-react`（v5.x）から`@clerk/react`（Core 3）への主要変更点。

### パッケージ名変更

```bash
# 旧（非推奨）
npm uninstall @clerk/clerk-react
# 新
npm install @clerk/react
```

```typescript
// 旧
import { useAuth } from "@clerk/clerk-react";
// 新
import { useAuth } from "@clerk/react";
```

### コンポーネント変更

| 旧（v5.x） | 新（Core 3） |
|------------|-------------|
| `@clerk/clerk-react` | `@clerk/react` |
| `<SignedIn>` | `<Show when="signed-in">` |
| `<SignedOut>` | `<Show when="signed-out">` |
| `<Protect permission="x">` | `<Show when={{ permission: "x" }}>` |
| `<Protect role="admin">` | `<Show when={{ role: "admin" }}>` |
| `afterSignInUrl` / `afterSignUpUrl` | `fallbackRedirectUrl` |
| `redirectUrl` | `fallbackRedirectUrl` |
| `appearance.layout` | `appearance.options` |
| `strategy: 'saml'` | `strategy: 'enterprise_sso'` |
| `@clerk/types`（型import） | SDK本体から直接export |

### getToken()の挙動変更

```typescript
// 旧: オフライン時にnullを返す
const token = await getToken();
if (!token) { /* offline or not signed in */ }

// 新: オフライン時にClerkOfflineErrorをスロー
try {
  const token = await getToken();
} catch (error) {
  if (error.name === "ClerkOfflineError") {
    // オフライン処理
  }
}
```

### 自動移行ツール

```bash
npx @clerk/upgrade
```

プロジェクトをスキャンし、Core 3への変更を自動適用する。

### 動作要件

- Node.js >= 20.9.0（Core 3必須）
- `@clerk/react` v6.x

---

## clerk-backend-api公式SDK（代替手段）

Clerk公式Python SDK `clerk-backend-api` v5.x を使用する方法。管理API（ユーザー取得・組織管理等）も必要な場合に推奨。

```bash
pip install clerk-backend-api
```

```python
# utils/auth.py（clerk-backend-api版）
from clerk_backend_api import Clerk
from clerk_backend_api.jwks_helpers import authenticate_request

clerk = Clerk(bearer_auth="sk_test_xxxxx")  # CLERK_SECRET_KEY

async def verify_with_sdk(request: Request, settings: Settings) -> dict:
    """clerk-backend-apiのauthenticate_request()でトークンを検証する。"""
    request_state = authenticate_request(
        clerk,
        request,
        authorized_parties=settings.clerk_authorized_parties_list,
    )
    if not request_state.is_signed_in:
        raise HTTPException(status_code=401, detail="認証が必要です")
    return request_state.payload
```

**PyJWT手動検証との比較**:
- メリット: JWKS取得・キャッシュ・検証が自動化、JWT v2パースも内部で処理、管理APIも同一パッケージで利用可能
- デメリット: `CLERK_SECRET_KEY`が必要（PyJWT版はJWKS URLのみで動作）、パッケージサイズが大きい

---

## fastapi-clerk-authパッケージ（代替手段）

PyJWT手動検証の代わりに`fastapi-clerk-auth`パッケージを使用する方法。小規模プロジェクトで手軽に導入したい場合に適する。

```bash
pip install fastapi-clerk-auth
```

```python
from fastapi import FastAPI, Depends
from fastapi_clerk_auth import ClerkConfig, ClerkHTTPBearer, HTTPAuthorizationCredentials

app = FastAPI()

clerk_config = ClerkConfig(
    jwks_url="https://<instance>.clerk.accounts.dev/.well-known/jwks.json"
)
clerk_auth_guard = ClerkHTTPBearer(config=clerk_config)


@app.get("/protected")
async def protected_route(
    credentials: HTTPAuthorizationCredentials = Depends(clerk_auth_guard),
):
    user_id = credentials.decoded.get("sub")
    return {"user_id": user_id}
```

**注意**: `fastapi-clerk-auth`はコミュニティパッケージ。PyJWT手動検証と比較して:
- メリット: コード量が少ない、JWKS検証が自動化される
- デメリット: azp検証が手動で必要、AuthenticatedUserモデルとの統合が別途必要、パッケージの更新頻度に依存
