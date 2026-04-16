---
name: terraform-dev
description: >-
  Terraform/IaCによるクラウドインフラ構築。Google CloudとAWSの両方に対応。
  モジュール禁止・CI限定applyの方針。
  Terraformリソース作成、HCL実装、インフラ構築、Terraform開発、
  IaC実装、インフラ実装、クラウドリソース管理時に使用。
  「インフラ作って」「Terraformリソース追加」「HCL実装」「Terraform実装」
  「IaC開発」「インフラ実装」
  「クラウドリソース管理」「VPC作成」「RDS構築」「Cloud Run設定」等のリクエストや、
  既存Terraformプロジェクトへの機能追加・修正時にも必ず使用すること。
---

# Terraform Development

Google CloudとAWSに対応したTerraform/IaC開発ガイド。

## 技術スタック

| カテゴリ | バージョン |
|---------|-----------|
| Terraform | 1.10+（`required_version = "~> 1.10"`） |
| Google Provider | ~> 7.0 |
| AWS Provider | ~> 6.0 |
| Linter | tflint |
| セキュリティスキャン | Trivy（tfsecは非推奨・統合済み） |

## 制約

### 厳守（変更不可）

- **モジュール禁止**: `module`ブロックは一切使用しない
  - **Why:** 可読性・透明性を最優先。モジュールの抽象化はデバッグ時の追跡を困難にし、小〜中規模プロジェクトではオーバーヘッドが大きい
- **CI限定apply**: `terraform apply`はCI上のみ実行。ローカルは`plan`まで
  - **Why:** 本番環境への変更を監査可能にし、手動操作による事故を防止する
- **秘密情報の直書き禁止**: Secret Manager（GCP）/ Secrets Manager（AWS）を使用
  - **Why:** tfstateにクレデンシャルが永続化されるリスクを排除する
- **Providerバージョン固定**: `required_providers`でバージョンを明示（AWS `~> 6.0`、Google `~> 7.0`）
  - **Why:** CI環境とローカル環境でのProvider不一致を防止し、再現可能なplanを保証する

### 推奨（標準パターン）

- **`for_each`優先**: 類似リソースの複数作成には`for_each`を使用。`count`は条件付き作成（`count = var.enabled ? 1 : 0`）に限定
  - **Why:** `for_each`はキーベースの参照でリソース追加・削除時のインデックスずれを防ぐ
- **variables/locals使い分け**: `variable`は環境間で変わる値・外部注入する値。`locals`は内部で計算・結合する値・定数
  - **Why:** 混同するとplanの差分が読みにくくなり、環境切り替え時に変更箇所を見落とすリスクがある
- **命名規則**: 実体名は`{prefix}-{env}-{service}`形式。HCL識別子はスネークケース
  - **Why:** チーム全体でリソース名の一貫性を保ち、コンソールやCLIでの識別・フィルタリングを容易にする
- **定義順序**: `data → resource → output`
  - **Why:** 依存の方向に沿った順序でファイルを読み進められるため、レビュー時の認知負荷を下げる
- **ラベル/タグ**: 全リソースに共通ラベル（GCP: `labels`）/タグ（AWS: `default_tags`）を付与
  - **Why:** コスト配分、リソース管理、IAMポリシーのフィルタリングに不可欠
- **日本語コメント**: 理由（Why）を残す。`TODO` / `NOTE`を活用
  - **Why:** コードの意図を将来のメンテナンスのために残し、リソースの変更理由を追跡可能にする
- **セクション区切り**: `# -----------------------------------------` 形式
  - **Why:** 長大なTerraformファイルでリソースブロック間の境界を視覚的に明確にし、可読性を向上させる

### 自由（状況に応じて判断）

- リソース構成（環境別の分岐方法）
- バックエンド構成（GCS / S3）
- CI/CDツール選定
- セキュリティスキャンツール（Trivy / checkov / conftest）

## リソース内パラメータ順序

1. 識別子（name / parent）
2. 機能（フラグ / 挙動）
3. ネットワーク
4. セキュリティ（IAM / Firewall / Encryption）
5. メタデータ（labels / tags は最後）

## tfstate ディレクトリ構成

```
environment/
└── {prd|stg|dev}/
   ├── default/       # 通常リソース
   ├── undeletable/   # 削除不可（OIDC/Org/Shared基盤等）
   └── bootstrap/     # 初期セットアップ
```

- 1ディレクトリ = 1 state
- 削除後の再作成が困難なリソース（Workload Identity Pool等）は必ず`undeletable/`で管理

## CI品質ゲート（PR時）

1. `terraform fmt -recursive -check`
2. `terraform validate`
3. `tflint`
4. セキュリティスキャン（Trivy / checkov）
5. `terraform plan -detailed-exitcode`
6. `infracost`（コスト差分をPRにコメント）

> **注意**: tfsecは非推奨（Trivyに統合済み）。`tfsec .` → `trivy config .` に移行すること。CI Actionはサプライチェーン攻撃リスクのためコミットSHAピン留め必須。

prod applyは2名以上の承認 + 手動承認を必須とする。

## リファレンスガイド

作業内容に応じて必要なリファレンスだけを読む。全部読む必要はない。

| やりたいこと | 読むファイル |
|-------------|-------------|
| GCPリソース作成（VPC, Cloud SQL, Cloud Run, Artifact Registry） | [references/gcp.md](references/gcp.md) |
| AWSリソース作成（VPC, RDS） | [references/aws.md](references/aws.md) |
| OIDC / Workload Identity Federation | [references/oidc.md](references/oidc.md) |
| CI/CDパイプライン構築・品質チェック | [references/ci-cd.md](references/ci-cd.md) |
| Terraform新機能（1.7〜1.11）・Provider変更点 | [references/terraform-features.md](references/terraform-features.md) |
| 命名規則・コメント規約・tflint設定 | [conventions.md](conventions.md) |

**複数の作業を同時に行う場合**（例: GCPリソース作成 + CI/CD構築）は、該当する複数のリファレンスを読む。
