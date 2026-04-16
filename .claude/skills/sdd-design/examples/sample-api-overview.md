# API設計概要

## 1. API設計方針

### 1.1 アーキテクチャスタイル
- RESTful API
- リソース指向の設計（URL はリソースを表し、HTTP メソッドで操作を表現する）

### 1.2 ベースURL・バージョニング戦略
- ベースURL: `https://api.shopnow.example.com/v1`
- バージョニング: URLパスにメジャーバージョンを含める（`/v1/`, `/v2/`）
- 破壊的変更はメジャーバージョンアップで対応する

### 1.3 認証・認可方式
- JWT（Bearer Token）をAuthorizationヘッダに付与する
- アクセストークン有効期限: 15分
- リフレッシュトークン: HttpOnly Cookie で管理、有効期限7日
- 公開エンドポイント（認証不要）は明示的に定義する

### 1.4 共通リクエストヘッダ
| ヘッダ | 必須 | 説明 |
|--------|------|------|
| Authorization | 認証必要時 | `Bearer {access_token}` |
| Content-Type | POST/PUT/PATCH | `application/json` |
| Accept-Language | 任意 | `ja`, `en`（デフォルト: `ja`） |

### 1.5 共通レスポンス形式

**成功時:**
```json
{
  "data": { ... },
  "meta": {
    "timestamp": "2025-02-15T10:30:00Z"
  }
}
```

**一覧取得時:**
```json
{
  "data": [ ... ],
  "meta": {
    "total": 100,
    "page": 1,
    "per_page": 20
  }
}
```

**エラー時:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "入力内容に誤りがあります",
    "details": [
      { "field": "email", "message": "メールアドレスの形式が正しくありません" }
    ]
  }
}
```

### 1.6 ページネーション方式
- オフセットベースのページネーション
- クエリパラメータ: `?page=1&per_page=20`
- デフォルト: `page=1`, `per_page=20`、最大: `per_page=100`

### 1.7 レート制限方針
- 認証済みユーザー: 100リクエスト/分
- 未認証: 20リクエスト/分
- レスポンスヘッダ: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

## 2. エンドポイントインデックス
<!-- 各エンドポイントの詳細は specs/features/F-XXX-機能名/api-design.md を参照 -->

### 認証（Auth）
| API ID | メソッド | パス | 対応機能 | 概要 | 認証 |
|--------|---------|------|---------|------|------|
| API-001 | POST | /api/v1/auth/register | F-001 | ユーザー登録 | 不要 |
| API-002 | POST | /api/v1/auth/login | F-001 | ログイン | 不要 |
| API-003 | POST | /api/v1/auth/refresh | F-001 | トークンリフレッシュ | 不要（Cookie） |
| API-004 | POST | /api/v1/auth/logout | F-001 | ログアウト | 必要 |
| API-009 | POST | /api/v1/auth/password-reset-request | F-001 | パスワードリセット要求 | 不要 |
| API-010 | POST | /api/v1/auth/password-reset | F-001 | パスワードリセット実行 | 不要 |

### 商品（Products）
| API ID | メソッド | パス | 対応機能 | 概要 | 認証 |
|--------|---------|------|---------|------|------|
| API-005 | GET | /api/v1/products | F-002 | 商品一覧取得 | 不要 |
| API-006 | GET | /api/v1/products/:id | F-002 | 商品詳細取得 | 不要 |

### カート（Cart）
| API ID | メソッド | パス | 対応機能 | 概要 | 認証 |
|--------|---------|------|---------|------|------|
| API-007 | POST | /api/v1/cart/items | F-003 | カートに商品追加 | 必要 |
| API-008 | GET | /api/v1/cart | F-003 | カート内容取得 | 必要 |

## 3. 共通エラーコード定義

| エラーコード | HTTPステータス | メッセージ | 説明 |
|-------------|---------------|-----------|------|
| VALIDATION_ERROR | 400 | 入力内容に誤りがあります | リクエストボディのバリデーションエラー |
| UNAUTHORIZED | 401 | 認証が必要です | トークン未提供または無効 |
| FORBIDDEN | 403 | アクセスが拒否されました | 権限不足 |
| NOT_FOUND | 404 | リソースが見つかりません | 指定されたリソースが存在しない |
| CONFLICT | 409 | リソースが競合しています | メールアドレス重複等 |
| RATE_LIMITED | 429 | リクエスト数が上限を超えました | レート制限超過 |
| INTERNAL_ERROR | 500 | サーバーエラーが発生しました | 予期しないエラー |

