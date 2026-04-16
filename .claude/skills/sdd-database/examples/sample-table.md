# DB-001: users

## 1. 概要
- **テーブル名**: users
- **説明**: ユーザーアカウント情報を管理するテーブル。認証情報、プロフィール情報を保持する。
- **対応機能**: F-001（ユーザー認証）, F-003（カート管理 - 購入者情報）, F-004（レビュー投稿 - 投稿者情報）, F-005（お気に入り登録 - ユーザー紐付け）

## 2. カラム定義
| カラム名 | 型 | NULL | デフォルト | 説明 |
|----------|------|------|------------|------|
| id | UUID | NO | gen_random_uuid() | プライマリキー |
| email | VARCHAR(255) | NO | - | メールアドレス（ログインID） |
| password_hash | VARCHAR(255) | NO | - | bcryptハッシュ化パスワード |
| display_name | VARCHAR(30) | NO | - | 表示名（2〜30文字） |
| email_verified_at | TIMESTAMP WITH TIME ZONE | YES | NULL | メール確認日時（NULLなら未確認） |
| last_login_at | TIMESTAMP WITH TIME ZONE | YES | NULL | 最終ログイン日時 |
| login_failure_count | INTEGER | NO | 0 | 連続ログイン失敗回数 |
| locked_until | TIMESTAMP WITH TIME ZONE | YES | NULL | アカウントロック解除日時 |
| deleted_at | TIMESTAMP WITH TIME ZONE | YES | NULL | 論理削除日時（NULLなら有効） |
| created_at | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | 作成日時 |
| updated_at | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | 更新日時 |

## 3. インデックス
| インデックス名 | カラム | 種別 | 理由 |
|---------------|--------|------|------|
| uq_users_email | email | UNIQUE | ログインIDとして一意性を保証。WHERE検索でも使用 |
| idx_users_deleted_at | deleted_at | PARTIAL (WHERE deleted_at IS NULL) | 論理削除されていないレコードの高速検索 |
| idx_users_display_name | display_name | INDEX | レビュー表示時の投稿者名検索に使用 |

## 4. リレーション
| 関連テーブル | 関係 | 外部キー | ON DELETE | 説明 |
|-------------|------|---------|-----------|------|
| orders | 1:N | orders.user_id → users.id | RESTRICT | ユーザーの注文履歴 |
| reviews | 1:N | reviews.user_id → users.id | RESTRICT | ユーザーのレビュー |
| favorites | 1:N | favorites.user_id → users.id | CASCADE | ユーザーのお気に入り（ユーザー削除時に連動削除） |
| cart_items | 1:N | cart_items.user_id → users.id | CASCADE | ユーザーのカート（ユーザー削除時に連動削除） |
| products | 1:N | products.seller_id → users.id | RESTRICT | 出品した商品 |

## 5. パフォーマンス考慮

### 5.1 想定データ量
- ローンチ後1年で10万レコード
- 年間成長率: 200%

### 5.2 主要クエリパターン
| クエリ | 頻度 | 対応インデックス |
|--------|------|----------------|
| `SELECT * FROM users WHERE email = ? AND deleted_at IS NULL` | 高（毎ログイン） | uq_users_email + idx_users_deleted_at |
| `SELECT * FROM users WHERE id = ?` | 高（各種参照） | PK |
| `SELECT display_name FROM users WHERE id = ?` | 高（レビュー表示） | PK |

### 5.3 非正規化の判断
現時点では非正規化は行わない。レビュー表示のパフォーマンスが問題になった場合、reviewsテーブルにdisplay_nameのキャッシュカラム追加を検討する。

