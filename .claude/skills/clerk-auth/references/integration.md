# Clerk Auth — 統合パターン・テスト

## 目次

- [fetch APIでの認証リクエスト](#fetch-apiでの認証リクエストaxios不使用時)
- [エラーハンドリング](#エラーハンドリング401403)
- [テスト（フロントエンド）](#フロントエンドvitest--testing-library)
- [テスト（バックエンド）](#バックエンドpytest)
- [実装チェックリスト](#実装チェックリスト)
- [トラブルシューティング](#トラブルシューティング)

---

## fetch APIでの認証リクエスト（Axios不使用時）

```typescript
import { useAuth } from "@clerk/react";

function useApiFetch() {
  const { getToken } = useAuth();

  const apiFetch = async (path: string, options: RequestInit = {}) => {
    const token = await getToken();
    const response = await fetch(`${import.meta.env.VITE_API_URL}${path}`, {
      ...options,
      headers: {
        ...options.headers,
        Authorization: `Bearer ${token}`,
        "Content-Type": "application/json",
      },
    });
    if (!response.ok) {
      throw new Error(`API Error: ${response.status}`);
    }
    return response.json();
  };

  return apiFetch;
}
```

## エラーハンドリング（401/403）

フロントエンドで認証エラーを処理する。react-spa-devの`errorRouter`パターンと統合する。

```typescript
// utils/errorRouter.ts（認証エラーの分類を追加）
export const classifyError = (status: number) => {
  switch (status) {
    case 401:
      // Clerk: トークン期限切れ → 再認証
      return { type: "auth", action: "redirect", path: "/login" } as const;
    case 403:
      // Clerk: パーミッション不足
      return { type: "forbidden", action: "toast", message: "アクセス権限がありません" } as const;
    default:
      return { type: "unknown", action: "toast", message: "エラーが発生しました" } as const;
  }
};
```

## フロントエンド（Vitest + Testing Library）

```typescript
import { render, screen } from "@testing-library/react";
import { ClerkProvider } from "@clerk/react";
import { MemoryRouter } from "react-router";

// Clerkのモック
vi.mock("@clerk/react", async () => {
  const actual = await vi.importActual("@clerk/react");
  return {
    ...actual,
    useAuth: () => ({
      isLoaded: true,
      isSignedIn: true,
      userId: "user_test123",
      getToken: vi.fn().mockResolvedValue("mock-token"),
      orgId: null,
      orgRole: null,
      has: vi.fn().mockReturnValue(true),
    }),
    useUser: () => ({
      isLoaded: true,
      user: { id: "user_test123", firstName: "Test" },
    }),
  };
});
```

## バックエンド（pytest）

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from unittest.mock import patch

from main import app
from utils.auth import AuthenticatedUser, get_current_user


def mock_current_user() -> AuthenticatedUser:
    return AuthenticatedUser(
        user_id="user_test123",
        session_id="sess_test123",
        org_id="org_test123",
        org_slug="test-org",
        org_role="admin",
        org_permissions=["manage", "read"],
    )


@pytest.fixture
def client():
    app.dependency_overrides[get_current_user] = mock_current_user
    yield TestClient(app)
    app.dependency_overrides.clear()


@pytest.fixture
def unauth_client():
    """認証なしクライアント（401テスト用）"""
    return TestClient(app)
```

```python
# tests/routers/test_user.py
def test_get_my_profile(client):
    response = client.get("/api/v1/users/me")
    assert response.status_code == 200
    data = response.json()
    assert data["user_id"] == "user_test123"
    assert data["org_id"] == "org_test123"


def test_get_my_profile_unauthorized(unauth_client):
    response = unauth_client.get("/api/v1/users/me")
    assert response.status_code == 401  # 403ではなく401
```

## 実装チェックリスト

| # | 項目 | 確認 |
|---|------|------|
| 1 | Clerk Dashboardでアプリ作成済み | |
| 2 | `VITE_CLERK_PUBLISHABLE_KEY` をフロントエンド `.env` に設定 | |
| 3 | `CLERK_JWKS_URL`, `CLERK_ISSUER`, `CLERK_AUTHORIZED_PARTIES` をバックエンド `.env` に設定 | |
| 4 | `.env` ファイルが `.gitignore` に含まれている | |
| 5 | フロントエンドの `main.tsx` に `ClerkProvider` を配置 | |
| 6 | `useAuth().getToken()` でトークンを取得し `Authorization: Bearer` でAPIに送信 | |
| 7 | FastAPIの `utils/auth.py` にClerk JWKS検証を実装 | |
| 8 | CORS `allow_origins` にフロントエンドオリジンを設定（`["*"]`禁止） | |
| 9 | 本番環境ではオリジンを本番ドメインに変更 | |
| 10 | （Webhook使用時）`CLERK_WEBHOOK_SIGNING_SECRET` を設定し署名検証を実装 | |

## トラブルシューティング

| 症状 | 原因と対処 |
|------|-----------|
| 401 Unauthorized | JWKS URLが間違っている、またはトークンが期限切れ。`getToken()`は毎回呼ぶこと（戻り値をキャッシュしない）。Clerkが約60秒間隔でトークンを自動リフレッシュするため、都度取得で常に有効なトークンが返る |
| CORS エラー | `allow_origins`にフロントエンドのオリジンが含まれていない。`allow_credentials=True`を確認。`allow_headers`に`Authorization`が含まれているか確認 |
| `getToken()`がエラー | Core 3ではオフライン時に`ClerkOfflineError`をスローする（v5以前は`null`を返していた）。try/catchでハンドリングすること |
| JWKS取得エラー | ネットワークまたはURLの問題。Clerk Dashboard → API Keysで正しいJWKS URLを確認 |
| JWTの`sub`が空 | Clerkのセッショントークンには必ず`sub`が入る。カスタムJWTテンプレート使用時はクレーム設定を確認 |
| 403 Forbidden（azp） | フロントエンドのオリジンが`CLERK_AUTHORIZED_PARTIES`に含まれていない。開発環境と本番でオリジンが異なる点に注意 |
