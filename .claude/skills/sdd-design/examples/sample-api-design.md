# F-001: ユーザー認証 - API設計書

## 1. エンドポイント一覧

| API ID | メソッド | パス | 概要 | 認証 |
|--------|---------|------|------|------|
| API-001 | POST | /api/v1/auth/register | ユーザー登録 | 不要 |
| API-002 | POST | /api/v1/auth/login | ログイン | 不要 |
| API-003 | POST | /api/v1/auth/refresh | トークンリフレッシュ | 不要（Cookie必須） |
| API-004 | POST | /api/v1/auth/logout | ログアウト | 要 |
| API-009 | POST | /api/v1/auth/password-reset-request | パスワードリセット要求 | 不要 |
| API-010 | POST | /api/v1/auth/password-reset | パスワードリセット実行 | 不要 |

## 2. エンドポイント詳細

### API-001: ユーザー登録
- **メソッド**: POST
- **パス**: /api/v1/auth/register
- **認証**: 不要

#### リクエスト
- **リクエストボディ**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass1",
  "display_name": "山田太郎"
}
```

#### レスポンス
- **成功時**（201 Created）:
```json
{
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "display_name": "山田太郎",
      "email_verified": false,
      "created_at": "2025-01-15T10:30:00Z"
    }
  },
  "message": "登録が完了しました。確認メールをご確認ください。"
}
```
- **エラー時**:

| ステータス | エラーコード | 条件 |
|-----------|-------------|------|
| 400 | VALIDATION_ERROR | 入力値バリデーション失敗 |
| 409 | EMAIL_ALREADY_EXISTS | メールアドレス重複 |

#### ビジネスルール
- メールアドレスは大文字小文字を区別しない（保存時に小文字化）
- パスワードは8〜72文字、英大文字・小文字・数字を各1文字以上含む
- 表示名は2〜30文字
- 登録成功時に確認メールを非同期送信する

### API-002: ログイン
- **メソッド**: POST
- **パス**: /api/v1/auth/login
- **認証**: 不要

#### リクエスト
- **リクエストボディ**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass1"
}
```

#### レスポンス
- **成功時**（200 OK）:
```json
{
  "data": {
    "access_token": "eyJhbGci...",
    "token_type": "Bearer",
    "expires_in": 900,
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "display_name": "山田太郎",
      "email_verified": true
    }
  }
}
```
レスポンスヘッダ: `Set-Cookie: refresh_token=...; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=604800`

- **エラー時**:

| ステータス | エラーコード | 条件 |
|-----------|-------------|------|
| 401 | INVALID_CREDENTIALS | メールアドレスまたはパスワードが不正 |
| 423 | ACCOUNT_LOCKED | アカウントロック中 |
| 429 | RATE_LIMIT_EXCEEDED | レート制限超過 |

#### ビジネスルール
- 5回連続失敗でアカウントロック（30分間）
- エラーメッセージでメールアドレスとパスワードのどちらが間違いかは明示しない
- 同一IPからのログイン試行は1分間に10回まで

<!-- 記入例の簡潔さのため、API-003, API-004, API-009, API-010 の詳細は省略しています。
     実際の api-design.md では全エンドポイントのリクエスト/レスポンス/エラー/ビジネスルールを記載してください。 -->

