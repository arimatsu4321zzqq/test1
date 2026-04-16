# Clerk Auth Conventions

プロジェクト固有のClerk認証規約。React/Python一般の規約はClaudeが既知のため省略。

## 環境変数

| 変数名 | 配置 | 用途 |
|--------|------|------|
| `VITE_CLERK_PUBLISHABLE_KEY` | フロントエンド `.env` | Clerk公開キー（`pk_`接頭辞） |
| `CLERK_SECRET_KEY` | バックエンド `.env` | Clerkシークレットキー（`sk_`接頭辞、**フロントエンドに絶対露出させない**） |
| `CLERK_JWKS_URL` | バックエンド `.env` | JWKSエンドポイントURL |
| `CLERK_ISSUER` | バックエンド `.env` | JWTイシュアー検証用 |
| `CLERK_AUTHORIZED_PARTIES` | バックエンド `.env` | 許可するフロントエンドオリジン（カンマ区切り） |

## ファイル配置

### フロントエンド（react-spa-devに準拠）

| ファイル | 配置先 |
|---------|--------|
| ClerkProvider設定 | `frontend/src/main.tsx` |
| useAuthCheck | `frontend/src/hooks/useAuthCheck.ts` |
| useAuthAxios | `frontend/src/hooks/useAuthAxios.ts` |
| AuthGuard | `frontend/src/components/guards/AuthGuard.tsx` |
| ログインページ | `frontend/src/pages/auth/Login.tsx` |
| サインアップページ | `frontend/src/pages/auth/Register.tsx` |

### バックエンド（fastapi-devに準拠）

| ファイル | 配置先 |
|---------|--------|
| Clerk設定 | `core/config.py`（Settings内にClerk関連フィールド追加） |
| トークン検証 | `utils/auth.py` |
| CORS設定 | `main.py` |

## セキュリティ規約

- JWTの`exp`（有効期限）・`nbf`（有効開始）は必ず検証する（PyJWKClientがデフォルトで検証）
- `azp`（authorized parties）クレームでフロントエンドオリジンを検証する
- `iss`（issuer）クレームでClerkインスタンスを検証する
- アルゴリズムは`RS256`のみ許可。`algorithms=["RS256"]`を明示指定
- JWKSキーは`cache_keys=True`でキャッシュし、リクエスト毎のフェッチを避ける
- 本番環境ではHTTPSを強制する
- カスタムクレームのサイズは合計1.2KB以下に抑える

## Clerk JWTクレーム構造（JWT v2）

> **注意**: 2025年4月以降、ClerkはSession Token JWT v2をデフォルトで発行する。v1とはOrganizationクレームの形式が異なるため注意。

```json
{
  "v": "2",
  "sub": "user_xxxxx",
  "iss": "https://<instance>.clerk.accounts.dev",
  "azp": "http://localhost:5173",
  "exp": 1234567890,
  "nbf": 1234567890,
  "iat": 1234567890,
  "jti": "jwt_xxxxx",
  "sid": "sess_xxxxx",
  "fva": [7, -1],
  "o": {
    "id": "org_xxxxx",
    "slg": "my-org",
    "rol": "admin",
    "per": "manage,read",
    "fpm": "1,2"
  }
}
```

| クレーム | 用途 | v1→v2の変更点 |
|---------|------|--------------|
| `v` | トークンバージョン | v2で新規追加 |
| `sub` | ユーザーID | 変更なし |
| `sid` | セッションID | 変更なし |
| `azp` | Authorized Party（フロントエンドオリジン） | 変更なし |
| `jti` | JWT ID | v2で新規追加 |
| `fva` | 認証要素の検証年齢（[first, second]、秒単位、-1は未検証） | v2で新規追加 |
| `o.id` | 組織ID（Organization使用時） | 変更なし |
| `o.slg` | 組織スラッグ（Organization使用時） | v2で新規追加 |
| `o.rol` | 組織ロール（Organization使用時） | **v1: `"org:admin"` → v2: `"admin"`**（`org:` prefix削除） |
| `o.per` | 組織パーミッション（Organization使用時） | **v1: `["org:team:read"]`（配列） → v2: `"manage,read"`（カンマ区切り文字列）** |
| `o.fpm` | Feature-permissionマップ（ビットマスク） | v2で新規追加 |
