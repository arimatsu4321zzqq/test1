---
name: sdd-database
description: データベース設計書の作成・更新を行う。DB設計方針、テーブル定義（1テーブル1ファイル）、ER図、インデックス設計、マイグレーション計画に対応。「テーブル定義」「DB設計」「データベース設計」「スキーマ設計」「カラム定義」「ER図」「インデックス設計」等のキーワードで自動起動。ユーザーが「テーブルを追加したい」「カラムを足したい」「リレーションを整理したい」「データ構造を決めたい」と言った場合も、明示的にDB設計と言わなくても本スキルを使用すること。マイグレーション実行・SQLクエリ実装・DB接続設定の相談・API設計（→ /sdd-design）・テスト計画（→ /sdd-testing）では起動しない。
allowed-tools: Read, Write, Edit, Grep, Glob
---

# DB設計スキル

## 出力先ルール（最重要）

このスキルの出力先は specs/database/ 配下に集約する。**機能別ディレクトリ（features/F-XXX/）にはDB設計ファイルを作成しない。**

| 出力先 | ファイル | テンプレート |
|--------|---------|------------|
| 設計方針・命名規則・共通定義・全体ER図 | specs/database/overview.md | template-db-overview.md |
| テーブル定義 | specs/database/tables/DB-XXX-テーブル名.md | template-table.md |
| マイグレーション方針・履歴 | specs/database/migrations.md | template-migrations.md |

## Docレベルチェック

特定機能のためにテーブルを新規作成する場合、対象機能のDocレベルをPRD.mdで確認する。Docレベル「-（なし）」の機能専用のテーブルは作成しない（Docレベルの引き上げをユーザーに提案する）。ただし、横断設計（overview.md の設計方針・ER図）や複数機能で共有されるテーブルの作成はDocレベルに依存しない。

## 新しいテーブルを追加する手順

1. specs/database/overview.md のテーブルインデックスにDB-XXXを採番して追加する
   - 採番前に全specs/を検索して既存最大のDB-IDを確認する
   - 複数人開発時はID予約プロトコルに従い、overview.mdへの行追加を先行PRでマージする
2. specs/database/overview.md の全体ER図（簡略版）にテーブルとリレーションを追加する
   - 全体ER図にはテーブル名とリレーションのみ記載し、カラム詳細は含めない
   - テーブル数が20を超えた場合はドメイン別ER図（2.2）にもカラム詳細付きで追加する
3. specs/database/tables/DB-XXX-テーブル名.md をtemplate-table.mdに従って作成する
4. 関連する機能のrequirements.mdとdesign.mdの「関連テーブル」にDB-XXXを追記する

## 設計原則

### 正規化方針
- 原則として第3正規形まで正規化する
- パフォーマンス要件がある場合のみ非正規化を許容し、その理由をテーブル定義に明記する

### 命名規則
- テーブル名: snake_case、複数形（例: users, order_items）
- カラム名: snake_case（例: first_name, created_at）
- 外部キー: `参照先テーブル単数形_id`（例: user_id, product_id）
- インデックス名: `idx_テーブル名_カラム名`（例: idx_users_email）
- ユニーク制約名: `uq_テーブル名_カラム名`

### 共通カラム定義
すべてのテーブルに以下を含める:
- `id`: プライマリキー（型はプロジェクトで統一。UUID推奨だが整数連番も可）
- `created_at`: レコード作成日時（NOT NULL、デフォルト現在時刻）
- `updated_at`: レコード更新日時（NOT NULL、更新時自動更新）
- 論理削除採用時は `deleted_at`（NULL許容、NULLなら有効）

### インデックス設計の判断基準
- WHERE句で頻繁に使用されるカラム → INDEX
- UNIQUE制約が必要なカラム → UNIQUE INDEX
- 外部キーカラム → INDEX（RDBが自動作成しない場合）
- 複合条件で使う場合 → 複合INDEX（カーディナリティの高い方を先に）
- 全文検索が必要 → 全文検索INDEX（DB製品依存）
- なんでもインデックスを貼らない。書き込み性能とのトレードオフを考慮する

## Skill間連携

- テーブル追加・変更時はAPI設計（specs/features/F-XXX/api-design.md）との整合性を確認する
- 機能の要件書（specs/features/F-XXX/requirements.md）の受け入れ条件を満たすデータ構造になっているか確認する
- テーブルが複数機能から参照される場合、「対応機能」に全機能のF-IDを列挙する
- **実装先行フローの場合**: api-design.md や requirements.md が未作成の場合は、実装コード（モデル定義・API実装）から直接制約を読み取る。仕様書は `/sdd-reverse` で後追い生成した後に整合性を確認する

## 記述ルール

- .claude/rules/documentation.md の「スキル実行時の共通ルール」に従うこと
- ER図はMermaid erDiagram記法で記述する

## 完了時チェックリスト

以下はスキル固有の項目。共通チェック項目は .claude/rules/documentation.md の「共通チェックリスト」を併せて確認すること。

### overview.md更新時
- [ ] 設計方針（正規化・命名規則・共通カラム・論理/物理削除・ID採番）が記載されているか
- [ ] 全体ER図（2.1）が全テーブルを反映しているか
- [ ] テーブルインデックスが全テーブルを網羅しているか
- [ ] テーブルインデックスの「対応機能」に参照する全F-IDが列挙されているか
- [ ] Enum/マスタデータ定義が必要な場合、記載されているか

### テーブル定義ファイル（DB-XXX-*.md）作成・更新時
- [ ] 共通カラム（id, created_at, updated_at）が含まれているか
- [ ] 論理削除対象テーブルの場合、deleted_atカラムが含まれているか
- [ ] 外部キーカラムの命名が「参照先テーブル単数形_id」に従っているか
- [ ] インデックスに種別（INDEX / UNIQUE / PARTIAL等）と理由が記載されているか
- [ ] リレーションのON DELETE方針が記載されているか
- [ ] 対応機能の全F-IDが記載されているか
- [ ] overview.mdのテーブルインデックスとER図を更新したか
- [ ] 関連する機能のrequirements.mdとdesign.mdの「関連テーブル」にDB-IDを追記したか

## セッション管理

本スキルの作業完了後、次の工程（設計・実装等）に移行する場合はセッション分割を提案する。仕様書はファイルに永続化されているため、新セッションで必要な部分だけ読み直せば十分。

## 関連スキル

- 仕様先行の場合、要件を先に定義しておくとデータモデルの精度が上がる → `/sdd-prd`
- 実装先行の場合、既存のマイグレーションやスキーマからテーブル定義を生成する → `/sdd-reverse`
- API設計との整合性確認 → `/sdd-design`
- テスト設計でバリデーション導出 → `/sdd-testing`
- 実装コードと仕様書の乖離を検出する場合 → `@spec-code-checker`
