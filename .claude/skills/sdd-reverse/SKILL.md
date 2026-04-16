---
name: sdd-reverse
description: 実装コードから仕様書を生成する。実装先行で開発した機能の仕様書化、レガシーコードのドキュメント化、ハイブリッド開発での仕様補完に使用。「仕様化」「ドキュメント化」「逆引き」「仕様書起こし」「リバース」「実装から仕様」等のキーワードで自動起動。ユーザーが「先に実装したから仕様書がない」「コードはあるがドキュメントがない」「既存コードの仕様を整理したい」と言った場合も、明示的にリバースと言わなくても本スキルを使用すること。ゼロからの要件定義（→ /sdd-prd）・設計書の新規作成（→ /sdd-design）・テスト計画の新規作成（→ /sdd-testing）では起動しない。
allowed-tools: Read, Write, Edit, Grep, Glob
---

# 実装からの仕様書生成スキル

## 責務

指定されたコード（ファイルまたはディレクトリ）を解析し、テンプレートに沿った仕様書を生成する。実装先行フロー・ハイブリッドフローの中核スキルとして、以下の2つのモードで動作する。

## ドキュメントレベルの確認

生成開始前に、対象機能のDocレベル（PRD.mdの機能一覧テーブルで管理）を確認する。Docレベルによって生成するドキュメントの範囲が異なる:

- **レベル「-（なし）」**: PRD.mdへの1行登録のみ。仕様書は生成しない
- **レベル「最小」**: PRD.md登録 + requirements.md（概要レベル）のみ生成する
- **レベル「標準」**: 全ドキュメントを生成する（下記の動作モードに従う）

対象機能がPRD.mdに未登録の場合は、F-XXXを採番して登録し、適切なDocレベルを設定する。レベルが未指定または判断に迷う場合は、ユーザーに確認する。

## 動作モード（標準レベル向け）

### 一括生成モード
実装済みの機能全体を解析し、必要な仕様書をまとめて生成する。レガシーコードの文書化や、実装完了後の仕様書一括作成に使用する。

### 段階的生成モード
実装の進行に合わせて、完成した部分から順次仕様書を生成・更新する。実装しながら仕様を固めていくハイブリッド開発に使用する。

段階的生成の進め方:
1. **実装初期**: PRD.mdへの機能登録（F-XXX採番）と概要レベルのrequirements.mdを生成
2. **API実装後**: api-design.mdを生成、api-overview.mdのインデックスを更新
3. **DB実装後**: テーブル定義ファイルを生成、database/overview.mdを更新
4. **画面実装後**: ui-design.mdを生成、ui-overview.mdの画面一覧・ルート一覧を更新
5. **実装完了後**: test-plan.mdを生成・更新する（テストコードがある場合はそこから抽出、ない場合は実装とAPI/UI仕様から導出する。既存のtest-plan.mdがある場合は追記で対応する）
6. **完了時**: design.md（処理フロー）を作成し、全ドキュメントの品質基準を満たしているか確認し、不足を補完

**最小レベルの場合**: 手順1のみ実施する。手順2以降はレベルを「標準」に引き上げた場合にのみ実施する。

## 解析手順

1. 指定されたコード（ファイルまたはディレクトリ）をRead, Grep, Globツールで読み取る
2. 以下の情報を抽出する:
   - 機能の目的と振る舞い → requirements.md の素材
   - データモデル → database/tables/DB-XXX-*.md の素材
   - APIエンドポイント → api-design.md の素材
   - 画面構成・コンポーネント → ui-design.md の素材
   - ビジネスルール
   - 既存テストケース → test-plan.md の素材
   - ドメイン用語 → specs/glossary.md の素材

## 重複チェック手順（生成前に必ず実施）

ファイルを生成する前に、以下の手順で既存仕様との重複・矛盾がないことを確認する。重複が見つかった場合は、新規作成ではなく既存ファイルへの追記で対応する。

1. **機能の重複チェック**: specs/PRD.md の機能一覧を確認し、解析対象と同一または類似の機能が既に登録されていないか確認する。類似機能が存在する場合は、既存のF-XXXへの追記・更新で対応する
   - **類似の判定基準**: 同一エンティティに対するCRUD操作は同一機能。異なるユーザーフローや異なる業務目的を持つ場合は別機能。判断に迷う場合はユーザーに確認する
2. **テーブルの重複チェック**: specs/database/overview.md のテーブルインデックスを確認し、解析で抽出したデータモデルに対応する既存テーブルがないか確認する。既存テーブルがある場合は、カラム追加で対応する（新規テーブルファイルを作成しない）
3. **APIエンドポイントの重複チェック**: specs/api-overview.md のエンドポイントインデックスを確認し、解析で抽出したエンドポイントと同一パス・同一メソッドのものがないか確認する。既存エンドポイントがある場合は、該当design.mdの更新で対応する
4. **矛盾チェック**: 解析結果が既存のarchitecture.md（技術選定・レイヤー構成）やapi-overview.md（共通方針・レスポンス形式）と矛盾しないか確認する。矛盾がある場合は未決事項に記録する

## 出力後の反映手順

1. PRD.mdの機能一覧にF-XXXを追加する（既存機能への追記の場合はステータス更新のみ）
2. specs/features/F-XXX-機能名/ を作成し各ドキュメントを作成する（重複チェック通過後のみ）
3. specs/database/tables/ にテーブル定義ファイルを作成する（重複チェック通過後のみ）
4. 横断ドキュメントのインデックスを更新する:
   - database/overview.md のテーブルインデックスとER図
   - api-overview.md のエンドポイントインデックス
   - ui-overview.md の画面一覧・ルート一覧
5. 新規ドメイン用語があれば specs/glossary.md に追加する

## テンプレート・記入例マッピング

生成する各ドキュメントは、対応するスキルのテンプレートと記入例に従う:

| 出力ファイル | テンプレート | 記入例 |
|-------------|-------------|--------|
| specs/PRD.md | sdd-prd/template-prd.md | sdd-prd/examples/sample-prd.md |
| specs/features/F-XXX/requirements.md | sdd-prd/template-feature-req.md | sdd-prd/examples/sample-feature-req.md |
| specs/features/F-XXX/design.md | sdd-design/template-feature-design.md | sdd-design/examples/sample-feature-design.md |
| specs/features/F-XXX/ui-design.md | sdd-design/template-ui-design.md | sdd-design/examples/sample-ui-design.md |
| specs/features/F-XXX/api-design.md | sdd-design/template-api-design.md | sdd-design/examples/sample-api-design.md |
| specs/features/F-XXX/batch-design.md | sdd-design/template-batch-design.md | sdd-design/examples/sample-batch-design.md |
| specs/features/F-XXX/report-design.md | sdd-design/template-report-design.md | sdd-design/examples/sample-report-design.md |
| specs/api-overview.md（インデックス更新） | sdd-design/template-api-overview.md | sdd-design/examples/sample-api-overview.md |
| specs/ui-overview.md（インデックス更新） | sdd-design/template-ui-overview.md | sdd-design/examples/sample-ui-overview.md |
| specs/database/tables/DB-XXX-*.md | sdd-database/template-table.md | sdd-database/examples/sample-table.md |
| specs/database/overview.md（インデックス更新） | sdd-database/template-db-overview.md | sdd-database/examples/sample-db-overview.md |
| specs/features/F-XXX/test-plan.md | sdd-testing/template-feature-test.md | sdd-testing/examples/sample-feature-test.md |

## 注意事項

- .claude/rules/documentation.md の「スキル実行時の共通ルール」に従うこと
- 読み取れなかった情報は「未決事項」セクションに明記する
- ID採番前に全specs/を検索して既存最大IDを確認する
- .claude/rules/documentation.md の「追記優先の原則」に従い、新規ファイル作成は許可条件に該当する場合のみとすること
- 段階的生成モードでは、未完成のセクションに「<!-- 実装進行中: 次回補完予定 -->」コメントを残してよい。ただし最終的には .claude/rules/documentation.md の品質基準を満たすこと
- プロジェクトで使用中の技術スキル（`.claude/skills/` 配下の conventions.md）がある場合、コード構造の解釈に活用する

## 完了時チェックリスト

以下はスキル固有の項目。共通チェック項目は .claude/rules/documentation.md の「共通チェックリスト」を併せて確認すること。

### 一括生成モード
- [ ] 対象機能のDocレベルを確認し、レベルに応じた範囲のドキュメントを生成したか
- [ ] 重複チェック手順（機能・テーブル・API・矛盾）を実施したか
- [ ] PRD.mdの機能一覧に対象機能が登録されているか
- [ ] 読み取れなかった情報を「未決事項」セクションに明記したか

### 段階的生成モード
- [ ] 現段階で生成可能なドキュメントのみを生成したか（未実装部分を推測で埋めていないか）
- [ ] 未完成のセクションに `<!-- 実装進行中: 次回補完予定 -->` コメントを残したか
- [ ] PRD.mdの機能一覧に対象機能が登録されているか

## セッション管理

本スキルの作業完了後、次の工程（仕様補完・レビュー等）に移行する場合はセッション分割を提案する。仕様書はファイルに永続化されているため、新セッションで必要な部分だけ読み直せば十分。

## 関連スキル

- 要件の補完・精緻化 → `/sdd-prd`
- 設計の補完・精緻化 → `/sdd-design`
- DB設計の補完・精緻化 → `/sdd-database`
- テスト計画の補完・精緻化 → `/sdd-testing`
- 実装コードと仕様書の乖離を検出する場合 → `@spec-code-checker`
