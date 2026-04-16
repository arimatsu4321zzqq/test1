# SDD（仕様駆動開発）スターター

Claude Codeでプロダクト開発を効率化するための**仕様駆動開発（Specification-Driven Development）**フレームワークです。

要件定義・設計・DB設計・テスト設計の全工程を、スラッシュコマンド（スキル）とエージェントで体系化。仕様と実装の整合性を保ちながら、仕様先行・実装先行・ハイブリッドのいずれのスタイルでも開発できます。

## クイックスタート

### 1. プロジェクトを作成

```bash
# テンプレートとしてコピー
git clone <this-repo> my-project
cd my-project

# 自分のリポジトリとして初期化
rm -rf .git && git init
```

### 2. 最初の機能を登録

Claude Codeで `/sdd-prd` を実行し、対話的にプロダクト概要と最初の機能（F-001）を `specs/PRD.md` に登録します。

### 3. 仕様書を作成（必要に応じて）

機能のDocレベルに応じて、必要なスキルを実行します:

```
/sdd-design           → 設計書
/sdd-database         → DB設計
/sdd-testing             → テスト計画（単体・結合・E2E）
```

### 4. 実装してレビュー

コーディング後、`@spec-reviewer` で仕様との整合性を検証します。

> **Note:** 実装はドキュメントに依存しません。コーディングはいつでも開始でき、仕様書は後から `/sdd-reverse` で逆生成することもできます。

## コマンド一覧

### SDD スキル（仕様書作成）

Claude Codeで `/スキル名` と入力して実行します。

| コマンド | 用途 |
|---------|------|
| `/sdd-prd` | PRDに機能を登録し、要件定義書を作成 |
| `/sdd-design` | アーキテクチャ・API・画面・コンポーネント設計 |
| `/sdd-database` | テーブル定義・ER図・マイグレーション計画 |
| `/sdd-testing` | 要件・設計・DB制約からテストケースを導出（単体・結合・E2E） |
| `/sdd-reverse` | 実装コードから仕様書を逆生成 |

### 技術スキル（コーディング支援）

プロジェクトの技術スタックに応じて利用できます。不要なものは `.claude/skills/` から削除し、必要に応じて新しい技術スタック用のスキルを追加してください。以下は同梱されている技術スキルの一覧です。

| コマンド | 用途 |
|---------|------|
| `/fastapi-dev` | FastAPI（3層アーキテクチャ、Pydantic v2、SQLAlchemy） |
| `/react-spa-dev` | React/TypeScript SPA（shadcn/ui、TailwindCSS、React Router v7） |
| `/terraform-dev` | Terraform/IaC（Google Cloud中心、AWS併用可） |
| `/google-adk-python` | Google ADKによるPythonエージェント開発 |
| `/clerk-auth` | Clerk認証（React SPA + FastAPI JWKS検証、RBAC） |

### Git スキル

| コマンド | 用途 |
|---------|------|
| `/git-branch` | ブランチを作成 |
| `/git-commit` | コミットメッセージを作成 |
| `/git-pr` | プルリクエストを作成 |
| `/git-pr-review` | プルリクエストをレビュー |
| `/git-issue` | GitHubにIssueを作成 |

### エージェント

Claude Codeで `@エージェント名` と入力して実行します。

| コマンド | 用途 |
|---------|------|
| `@spec-writer` | 複数スキルを横断して仕様書を一括作成・更新 |
| `@spec-reviewer` | 3層間の整合性チェック・ID重複検出・品質検証 |
| `@spec-code-checker` | 実装コードと仕様書の乖離を検出・レポート |
| `@e2e-playwright` | E2Eテスト計画に基づくテストコードの実装・実行・ステータス更新 |

## ワークフロー

### 仕様先行

要件を固めてから実装する。複数人開発や外部連携がある場合に推奨。

```
/sdd-prd → /sdd-design → /sdd-database → /sdd-testing → 実装 → @spec-reviewer
```

### 実装先行

まずコードを書き、必要に応じて後から仕様書を整備する。プロトタイプや技術検証に最適。

```
実装 → /sdd-prd（1行登録）→ /sdd-reverse → @spec-reviewer
```

### ハイブリッド

軽い要件定義の後に実装し、仕様を補完していく。

```
/sdd-prd（軽量）→ 実装 → /sdd-reverse で補完 → @spec-reviewer
```

## ドキュメントレベル

機能ごとに仕様書の粒度を選択できます。PRD.mdの機能一覧テーブルの「Docレベル」列で管理します。

| Docレベル | 作成されるもの | 適用場面 |
|-----------|--------------|---------|
| **-（なし）** | PRD.mdへの1行登録のみ | プロトタイプ、技術検証 |
| **最小** | + requirements.md（概要レベル） | 小規模機能、要件が自明な場合 |
| **標準** | + design.md + 詳細設計（ui-design.md/api-design.md等） + DB定義 + test-plan.md + 横断インデックス更新 | 複数人開発、外部連携、長期保守 |

レベルはいつでも引き上げ可能（なし → 最小 → 標準）。引き下げは不可。

## ディレクトリ構成

```
project-root/
├── CLAUDE.md                            # Claude Code用の指示書
├── .mcp.json                            # MCP サーバー設定
├── compose.yaml                         # Docker Compose設定
├── <service>/                           # サービスディレクトリ（Dockerfile含む）
├── docs/                                # ドキュメント（仕様以外）
│   ├── guides/                          #   利用者向け（セットアップ、使い方等）
│   ├── operations/                      #   運用（デプロイ手順、障害対応等）
│   └── legacy/                          #   旧システム資料（参照専用・編集禁止）
├── specs/                               # 仕様書（3層構造）
│   ├── PRD.md                           #   プロダクト要件定義・機能一覧
│   ├── architecture.md                  #   システムアーキテクチャ
│   ├── api-overview.md                  #   API設計方針・エンドポイントインデックス
│   ├── ui-overview.md                   #   UI設計方針・画面マップ・ルーティング
│   ├── glossary.md                      #   用語集
│   ├── database/                        #   DB設計（共通領域）
│   │   ├── overview.md                  #     設計方針・ER図・テーブルインデックス
│   │   ├── migrations.md                #     マイグレーション方針・履歴
│   │   └── tables/                      #     テーブル定義（1テーブル1ファイル）
│   │       └── DB-XXX-テーブル名.md
│   ├── features/                        #   機能別ドキュメント
│   │   └── F-XXX-機能名/
│   │       ├── requirements.md          #     要件定義
│   │       ├── design.md                #     基本設計（処理フロー）
│   │       ├── ui-design.md             #     UI設計（該当時のみ）
│   │       ├── api-design.md            #     API設計（該当時のみ）
│   │       ├── batch-design.md          #     バッチ設計（該当時のみ）
│   │       ├── report-design.md         #     帳票設計（該当時のみ）
│   │       └── test-plan.md             #     テスト計画
├── .github/
│   └── pull_request_template.md         # PRテンプレート
└── .claude/                             # Claude Code設定
    ├── settings.json                    #   権限設定
    ├── agents/                          #   エージェント定義
    │   ├── spec-writer.md
    │   ├── spec-reviewer.md
    │   ├── spec-code-checker.md
    │   └── e2e-playwright.md
    ├── commands/                        #   Gitコマンド定義
    │   ├── git-branch.md
    │   ├── git-commit.md
    │   ├── git-issue.md
    │   ├── git-pr.md
    │   └── git-pr-review.md
    ├── rules/                           #   自動適用ルール
    │   ├── documentation.md             #     ドキュメント管理ルール
    │   ├── coding-standards.md          #     コーディング規約
    │   ├── git-workflow.md              #     Git運用規約
    │   ├── implementation.md            #     実装時ドキュメント更新ルール
    │   └── testing.md                   #     テスト基本方針
    └── skills/                          #   スキル定義
        ├── sdd-prd/                     #     PRD・要件定義
        ├── sdd-design/                  #     設計
        ├── sdd-database/                #     DB設計
        ├── sdd-testing/                    #     テスト設計（単体・結合・E2E統合）
        ├── sdd-reverse/                 #     実装→仕様書生成
        ├── fastapi-dev/                 #     FastAPI開発規約
        ├── react-spa-dev/               #     React SPA開発規約
        ├── terraform-dev/               #     Terraform開発規約
        ├── google-adk-python/           #     Google ADK開発規約
        └── clerk-auth/                  #     Clerk認証規約
```

### ドキュメント3層構造

| 層 | 配置先 | 内容 | 理由 |
|---|--------|------|------|
| 横断 | `specs/` 直下 | PRD・アーキテクチャ・API方針・UI方針・用語集 | 複数機能に共通する方針を一元管理 |
| DB設計 | `specs/database/` | テーブル定義・ER図・マイグレーション | テーブルは機能横断で参照されるため共通領域に集約 |
| 機能別 | `specs/features/F-XXX/` | 要件・設計・テスト計画 | 機能固有の情報を分離して並行開発を可能に |

## ID体系

| ID | 形式 | スコープ | 採番場所 |
|----|------|---------|---------|
| 機能ID | `F-XXX` | グローバル | PRD.md |
| テーブルID | `DB-XXX` | グローバル | database/overview.md |
| API ID | `API-XXX` | グローバル | api-overview.md |
| 画面ID | `S-XXX` | グローバル | ui-overview.md |
| テストID | `T-XXX` | 機能内 | 各 test-plan.md |
| 結合テストID | `INT-XXX` | グローバル | integration-test.md |
| E2EテストID | `E2E-XXX` | グローバル | e2e-test.md |
| バッチID | `BATCH-XXX` | 機能内 | 各 batch-design.md |
| 帳票ID | `RPT-XXX` | 機能内 | 各 report-design.md |

## カスタマイズ

### プロジェクト固有の設定

このテンプレートを実プロジェクトで使用する際は、以下を編集してください:

1. **specs/PRD.md** — プロダクト概要（名称・目的・スコープ等）を記入
2. **specs/architecture.md** — 技術選定・レイヤー構成を記入
3. **specs/database/overview.md** — DB設計方針・命名規則・ID採番戦略を記入
4. **CLAUDE.md** — プロジェクト固有のルールがあれば追記

### 技術スキルの取捨選択

`.claude/skills/` 配下の技術スキルは、プロジェクトで使わないものを削除してください:

```bash
# 例: FastAPIとReactだけ残す場合
rm -rf .claude/skills/terraform-dev .claude/skills/google-adk-python
```

### テンプレートの変更

各スキルのテンプレート（`.claude/skills/*/template-*.md`）はプロジェクトに合わせて変更できます。変更時は `specs/` 配下の初期ファイルも同期してください。

### ルールの追加

`.claude/rules/` にMarkdownファイルを追加すると、Claude Codeが自動適用します。
