---
paths:
  - ".github/**/*"
  - ".git*"
---

# Git ワークフロー

## ブランチ命名規則

| 種別 | 形式 | 例 |
|------|------|-----|
| 機能開発 | `feature/F-XXX-short-description` | `feature/F-001-user-auth` |
| バグ修正 | `fix/F-XXX-short-description` | `fix/F-001-login-error` |
| ドキュメント | `specs/short-description` | `specs/prd-update` |
| リファクタリング | `refactor/F-XXX-short-description` | `refactor/F-002-search-query` |

## コミットメッセージ形式

```
type(F-XXX): description
```

### type の定義

| type | 用途 |
|------|------|
| `feat` | 新機能の追加 |
| `fix` | バグ修正 |
| `docs` | ドキュメントの変更 |
| `refactor` | リファクタリング（機能変更なし） |
| `test` | テストの追加・修正 |
| `style` | コードフォーマット（機能変更なし） |
| `chore` | ビルド設定、依存関係等の雑務 |

### スコープ（括弧内）の記載ルール

| 変更対象 | スコープ | 例 |
|---------|---------|-----|
| 単一機能 | `F-XXX` | `feat(F-001): add login endpoint` |
| 複数機能にまたがる | `F-XXX,F-YYY` | `feat(F-001,F-002): add shared auth middleware` |
| DB設計 | `DB-XXX` | `docs(DB-001): add users table definition` |
| 横断ドキュメント | 省略 | `docs: update architecture` |
| 横断ドキュメント（特定方針） | 方針名（例: `api`, `auth`, `ui`, `db`, `testing`） | `docs(api): add rate limiting policy` |
| ビルド・依存関係等 | 省略 | `chore: update dependency versions` |

### 例

```
feat(F-001): ログインエンドポイントを追加
fix(F-003): カート合計金額の計算を修正
docs(F-002): 商品検索の要件定義を更新
docs(DB-001,DB-002): usersテーブルとsessionsテーブルの定義を追加
docs: アーキテクチャ設計を更新
docs(api): ページネーション方針を追加
test(F-001): トークンリフレッシュのテストを追加
chore: 依存関係を更新
```

## PRの粒度

- 原則1機能1PR
- 横断ドキュメント（architecture.md, api-overview.md等）の更新は独立したPRにする
- DB設計の更新（database/配下）も独立したPRにする
- PRタイトルには対応する機能ID（F-XXX）を含める

## 複数人開発時のマージ順序

横断ドキュメントと機能別ドキュメントを同時に作成する場合、以下の順序でPRをマージする:

```
1. ID予約PR（横断インデックスへのID追加のみ）
   → PRD.md, api-overview.md, database/overview.md への行追加
2. 横断設計PR（必要な場合）
   → architecture.md, api-overview.md の方針追加
3. DB設計PR
   → database/tables/DB-XXX-*.md の作成、overview.md のER図更新
4. 機能別PR
   → features/F-XXX/ 配下の作成・更新
```

- 手順1のID予約PRを先にマージすることで、他の開発者とのID競合を防止する
- 手順2〜4は依存関係がなければ並行してPRを作成してよいが、マージは上記順序を推奨する
- 小規模チーム（2〜3名）でコンフリクトリスクが低い場合は、手順1〜3を1つのPRにまとめてもよい

## リリースベースライン

リリース時にはGitタグ（例: `v1.0.0`）を打つ。その時点のspecs/配下が当該リリースの仕様ベースラインとなる。過去リリースの仕様はGitタグを参照することで復元・比較できる。
