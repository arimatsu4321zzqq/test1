# データベース設計概要

## 1. 設計方針

### 1.1 正規化方針
原則として第3正規形まで正規化する。パフォーマンス要件がある場合のみ非正規化を許容し、その理由を該当テーブル定義に明記する。

### 1.2 命名規則
| 対象 | 規則 | 例 |
|------|------|-----|
| テーブル名 | snake_case、複数形 | users, order_items |
| カラム名 | snake_case | first_name, created_at |
| 外部キー | 参照先テーブル単数形_id | user_id, product_id |
| インデックス名 | idx_テーブル名_カラム名 | idx_users_email |
| ユニーク制約名 | uq_テーブル名_カラム名 | uq_users_email |

### 1.3 共通カラム定義
すべてのテーブルに以下のカラムを含める:

| カラム名 | 型 | NULL | デフォルト | 説明 |
|----------|------|------|------------|------|
| id | UUID | NO | gen_random_uuid() | プライマリキー |
| created_at | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | レコード作成日時 |
| updated_at | TIMESTAMP WITH TIME ZONE | NO | CURRENT_TIMESTAMP | レコード更新日時（トリガーで自動更新） |

### 1.4 論理削除/物理削除の方針
- 原則として論理削除を採用する（`deleted_at` カラム、NULL = 有効）
- 論理削除対象テーブル: users, products, reviews
- 物理削除対象テーブル: cart_items, favorites（ユーザー操作で即座に削除）
- 論理削除テーブルには `deleted_at IS NULL` の部分インデックスを作成する

### 1.5 ID採番戦略
- UUID v4を採用する
- 理由: 分散環境での衝突回避、URLへの安全な埋め込み、ID推測攻撃の防止

## 2. ER図

### 2.1 全体ER図（簡略版）

テーブル名とリレーションのみ記載。カラム詳細は各テーブル定義またはドメイン別ER図を参照。

```mermaid
erDiagram
    users ||--o{ orders : "places"
    users ||--o{ reviews : "writes"
    users ||--o{ favorites : "has"
    users ||--o{ cart_items : "has"
    users ||--o{ products : "sells"
    products ||--o{ order_items : "included_in"
    products ||--o{ reviews : "receives"
    products ||--o{ favorites : "favorited_by"
    products ||--o{ cart_items : "added_to"
    orders ||--|{ order_items : "contains"
```

### 2.2 ドメイン別ER図

#### 注文・カートドメイン

```mermaid
erDiagram
    users ||--o{ orders : "places"
    users ||--o{ cart_items : "has"
    users ||--o{ products : "sells"
    products ||--o{ order_items : "included_in"
    products ||--o{ cart_items : "added_to"
    orders ||--|{ order_items : "contains"

    orders {
        uuid id PK
        uuid user_id FK
        integer total_amount
        varchar status
        timestamp ordered_at
        timestamp created_at
        timestamp updated_at
    }

    order_items {
        uuid id PK
        uuid order_id FK
        uuid product_id FK
        integer quantity
        integer unit_price
        timestamp created_at
        timestamp updated_at
    }

    cart_items {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        integer quantity
        timestamp created_at
        timestamp updated_at
    }
```

#### コミュニティドメイン（レビュー・お気に入り）

```mermaid
erDiagram
    users ||--o{ reviews : "writes"
    users ||--o{ favorites : "has"
    products ||--o{ reviews : "receives"
    products ||--o{ favorites : "favorited_by"

    reviews {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        integer rating
        text comment
        timestamp deleted_at
        timestamp created_at
        timestamp updated_at
    }

    favorites {
        uuid id PK
        uuid user_id FK
        uuid product_id FK
        timestamp created_at
        timestamp updated_at
    }
```

## 3. テーブルインデックス

| テーブルID | テーブル名 | 対応機能 | 概要 |
|-----------|-----------|---------|------|
| DB-001 | users | F-001, F-003, F-004, F-005 | ユーザーアカウント情報 |
| DB-002 | products | F-002, F-003, F-004, F-005 | 商品情報 |
| DB-003 | orders | F-003 | 注文ヘッダ |
| DB-004 | order_items | F-003 | 注文明細 |
| DB-005 | reviews | F-004 | レビュー・評価 |
| DB-006 | favorites | F-005 | お気に入り |
| DB-007 | cart_items | F-003 | カート内商品 |

## 4. Enum/マスタデータ定義

### 商品ステータス（products.status）
| 値 | 説明 |
|-----|------|
| draft | 下書き |
| published | 公開中 |
| sold_out | 売り切れ |
| archived | アーカイブ済み |

### 注文ステータス（orders.status）
| 値 | 説明 |
|-----|------|
| pending | 未決済 |
| paid | 決済完了 |
| shipped | 発送済み |
| delivered | 配達完了 |
| cancelled | キャンセル |

### 商品カテゴリ（products.category）
| 値 | 説明 |
|-----|------|
| electronics | 家電・電子機器 |
| fashion | ファッション |
| books | 書籍 |
| food | 食品 |
| home | ホーム・キッチン |
| other | その他 |

