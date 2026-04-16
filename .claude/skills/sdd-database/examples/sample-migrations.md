# マイグレーション管理

## 1. マイグレーション方針

### 1.1 ツール
- Flyway を採用する
- マイグレーションファイルは `db/migrations/` に配置する

### 1.2 命名規則
- 形式: `V{番号}__{説明}.sql`（Flyway標準）
- 番号: タイムスタンプ形式 `YYYYMMDDHHMMSS`
- 説明: snake_case で変更内容を記述
- 例: `V20250201120000__create_users_table.sql`

### 1.3 ロールバック方針
- 各マイグレーションに対応するロールバックスクリプトを `db/rollbacks/` に配置する
- ロールバックファイル名: `U{番号}__{説明}.sql`
- カラム追加のロールバックは `ALTER TABLE ... DROP COLUMN` で対応する
- データ破壊を伴うロールバック（テーブル削除等）は本番適用前にバックアップを必須とする

## 2. スキーマ変更履歴

| 日付 | 変更内容 | 対象テーブル | マイグレーション名 | 実行者 |
|------|---------|-------------|-------------------|--------|
| 2025-02-01 | テーブル作成 | DB-001 users | V20250201120000__create_users_table.sql | 山田 |
| 2025-02-01 | テーブル作成 | DB-002 products | V20250201120100__create_products_table.sql | 山田 |
| 2025-02-03 | テーブル作成 | DB-003 orders, DB-004 order_items | V20250203100000__create_orders_tables.sql | 鈴木 |
| 2025-02-03 | テーブル作成 | DB-005 reviews | V20250203100100__create_reviews_table.sql | 鈴木 |
| 2025-02-03 | テーブル作成 | DB-006 favorites | V20250203100200__create_favorites_table.sql | 鈴木 |
| 2025-02-03 | テーブル作成 | DB-007 cart_items | V20250203100300__create_cart_items_table.sql | 鈴木 |
| 2025-02-10 | カラム追加 | DB-002 products | V20250210090000__add_seller_id_to_products.sql | 田中 |

