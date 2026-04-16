# F-001: ユーザー認証 - 基本設計書

## 1. 設計概要
メールアドレス・パスワードによるユーザー認証機能の設計。JWT（アクセストークン＋リフレッシュトークン）によるステートレス認証を採用する。

## 2. 処理フロー

### ログイン処理

```mermaid
sequenceDiagram
    actor User
    participant FE as フロントエンド
    participant API as APIサーバー
    participant DB as データベース
    participant Cache as Redis

    User->>FE: メールアドレス・パスワード入力
    FE->>FE: クライアントバリデーション
    FE->>API: POST /api/v1/auth/login
    API->>Cache: ログイン試行回数チェック
    alt アカウントロック中
        API-->>FE: 423 Locked
        FE-->>User: ロック中エラー表示
    end
    API->>DB: ユーザー検索 (email)
    alt ユーザーが存在しない
        API->>Cache: 失敗回数インクリメント
        API-->>FE: 401 Unauthorized
        FE-->>User: エラーメッセージ表示
    end
    API->>API: パスワード照合 (bcrypt)
    alt パスワード不一致
        API->>Cache: 失敗回数インクリメント
        API-->>FE: 401 Unauthorized
        FE-->>User: エラーメッセージ表示
    end
    API->>API: アクセストークン生成 (JWT, 15min)
    API->>Cache: リフレッシュトークン保存 (7days)
    API->>DB: last_login_at 更新
    API->>Cache: 失敗回数リセット
    API-->>FE: 200 OK (access_token + Set-Cookie: refresh_token)
    FE->>FE: アクセストークンをメモリに保存
    FE-->>User: トップページへリダイレクト
```

### トークンリフレッシュ処理

```mermaid
sequenceDiagram
    participant FE as フロントエンド
    participant API as APIサーバー
    participant Cache as Redis

    FE->>API: POST /api/v1/auth/refresh (Cookie: refresh_token)
    API->>Cache: リフレッシュトークン検証
    alt トークン無効 or 期限切れ
        API-->>FE: 401 Unauthorized
        FE-->>FE: ログイン画面へリダイレクト
    end
    API->>API: 新アクセストークン生成
    API->>Cache: 旧リフレッシュトークン無効化
    API->>Cache: 新リフレッシュトークン保存
    API-->>FE: 200 OK (new access_token + Set-Cookie: new refresh_token)
```

## 3. 関連項目
- **対応要件**: → features/F-001-user-auth/requirements.md
- **詳細設計**: ui-design.md, api-design.md
- **関連テーブル**: DB-001（→ specs/database/tables/DB-001-users.md）
- **横断設計**: → specs/architecture.md, specs/api-overview.md, specs/ui-overview.md
- **対応テスト**: → features/F-001-user-auth/test-plan.md

