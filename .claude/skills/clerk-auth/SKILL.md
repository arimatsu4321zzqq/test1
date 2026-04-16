---
name: clerk-auth
description: >-
  Clerk認証の実装。React SPA（@clerk/react Core 3）とFastAPI（JWKS検証）の
  統合パターン。認証フロー実装、トークン検証、RBAC、組織機能、
  Clerk実装、Clerk開発、認証機能開発、Clerk関連の実装・設定時に使用。
  「Clerk設定」「Clerk実装」「Clerk開発」「認証実装」「認証機能開発」
  「ログイン実装」「トークン検証」
  「RBAC設定」等のリクエストや、
  既存Clerk認証プロジェクトへの機能追加・修正時にも必ず使用すること。
---

# Clerk Authentication

React SPA + FastAPI構成におけるClerk認証の統合実装ガイド。

## 技術スタック

| カテゴリ | フロントエンド | バックエンド |
|---------|-------------|------------|
| SDK | @clerk/react（Core 3） | PyJWT[crypto] + requests |
| 補助 | — | clerk-backend-api v5.x（管理API・authenticate_request()使用時） |
| 認証方式 | ClerkProvider + useAuth() | RS256 JWKS検証 |

## アーキテクチャ

```
React SPA (Vite)                    FastAPI Backend
@clerk/react                        PyJWT + JWKS
useAuth().getToken()                 verify_clerk_token()
        |                                   |
        |  Authorization: Bearer <JWT>      |
        +---------------------------------->+
        |      (Cross-origin HTTPS)         |
        |                                   |
        |  CORS: allow frontend origin      |
        +<----------------------------------+
```

## 制約

### 厳守（変更不可）

- **@clerk/react（Core 3）**: `@clerk/clerk-react`は非推奨。`@clerk/react`を使用
  - **Why:** Core 3以降`@clerk/clerk-react`はメンテナンスされない。API互換性もないため、新規プロジェクトでは必ず`@clerk/react`を使用する
- **JWKS検証**: バックエンドはClerkのJWKSエンドポイントからRS256公開鍵を取得して検証。対称鍵（HS256）は使用しない
  - **Why:** 非対称鍵検証によりシークレットキーなしで安全にトークン検証が可能。HS256は共有シークレットの漏洩リスクが高い
- **azp検証必須**: JWTの`azp`（authorized parties）クレームを検証。未検証はCSRF脆弱性の原因
  - **Why:** azp未検証では悪意あるサイトからのリクエストを正規のフロントエンドからのものとして受け入れてしまう
- **環境変数分離**: フロントエンドに`CLERK_SECRET_KEY`を絶対に露出させない
  - **Why:** CLERK_SECRET_KEYが露出するとClerk管理APIを通じてユーザーの作成・削除・データアクセスが可能になり、アプリケーション全体のセキュリティが侵害される
- **CORS制限**: 本番環境で`allow_origins=["*"]`は禁止。フロントエンドのオリジンを明示的に指定
  - **Why:** ワイルドカードは任意のオリジンからの認証付きリクエストを許可し、CSRF攻撃やデータ漏洩のリスクがある

### 推奨（標準パターン）

- **Showコンポーネント**: `<SignedIn>`/`<SignedOut>`/`<Protect>`より`<Show when="...">`を優先
  - **Why:** Core 3で統合された後継API。旧コンポーネントは将来的に非推奨化される可能性がある
- **JWKSキャッシュ**: `PyJWKClient(url, cache_keys=True)`で公開鍵をキャッシュ
  - **Why:** リクエスト毎のJWKSフェッチはレイテンシ増加とClerk側のレート制限リスクがある
- **AuthenticatedUserモデル**: `dataclass`でユーザー情報を構造化し、Dependsで注入
  - **Why:** dictアクセスよりも型安全で可読性が高く、エディタの補完も効く
- **react-spa-devとの統合**: Axios interceptorは`useAuthAxios`フック（react-spa-dev参照）を使用
- **fastapi-devとの統合**: `utils/auth.py`に配置し、`CurrentUser`型エイリアスを提供
- **google-adk-pythonとの統合**: ADKエンドポイントの保護にはカスタムFastAPI（方法2）を使用し、`CurrentUser`依存をルーターに適用する。認証情報のADKエージェントへの受け渡しは `session.state` 経由

### 自由（状況に応じて判断）

- Clerk管理API（clerk-backend-api v5.x）の使用有無
- clerk-backend-api `authenticate_request()` の採用（PyJWT手動検証の代替、CLERK_SECRET_KEYが必要）
- Organization / RBAC機能の使用有無
- Webhook処理の実装有無
- fastapi-clerk-authパッケージの採用（PyJWT手動検証の代替）

## ディレクトリ構造

### フロントエンド（react-spa-devの構造に準拠）

```
frontend/src/
├── components/
│   └── guards/
│       ├── AuthGuard.tsx         # 認証ガード
│       └── PermissionGuard.tsx   # 権限ガード
├── hooks/
│   ├── useAuthCheck.ts          # 認証状態チェック
│   └── useAuthAxios.ts          # 認証付きAxios
├── pages/
│   ├── LoginPage.tsx            # ログインページ
│   └── RegisterPage.tsx         # 登録ページ
└── main.tsx                     # ClerkProvider設定
```

### バックエンド（fastapi-devの構造に準拠）

```
<project_root>/
└── utils/
    └── auth.py                  # verify_clerk_token, CurrentUser, require_permission
```

## 既存スキルとの関係

| スキル | 関係 |
|--------|------|
| react-spa-dev | フロントエンドの認証フック・AuthGuard・ClerkProviderはclerk-authが定義。その他のReact実装パターンはreact-spa-devに従う |
| fastapi-dev | `utils/auth.py`のClerk版トークン検証をclerk-authが定義。ディレクトリ構造・CRUD・スキーマ等はfastapi-devに従う |

## リファレンスガイド

作業内容に応じて必要なリファレンスだけを読む。全部読む必要はない。

| やりたいこと | 読むファイル |
|-------------|-------------|
| フロントエンドの認証実装（ClerkProvider、Show、フック、AuthGuard、ページ） | [references/frontend.md](references/frontend.md) |
| バックエンドの認証実装（JWKS検証、RBAC、CORS、環境変数） | [references/backend.md](references/backend.md) |
| API呼び出し統合・エラーハンドリング・テスト | [references/integration.md](references/integration.md) |
| Webhook処理（ユーザーDB同期） | [references/webhook.md](references/webhook.md) |
| Core 3移行・代替パッケージ | [references/migration.md](references/migration.md) |
| 命名規則・セキュリティ規約・JWTクレーム構造 | [conventions.md](conventions.md) |

**複数の作業を同時に行う場合**（例: フロントエンド + バックエンド実装）は、該当する複数のリファレンスを読む。
