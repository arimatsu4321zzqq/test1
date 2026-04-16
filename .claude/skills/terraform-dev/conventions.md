# Terraform 命名規則・ツール設定

## 命名規則

| 対象 | 規則 | 例 |
|------|------|-----|
| HCL識別子（resource / variable / local / output） | snake_case | `main_vpc`, `api_server`, `db_password` |
| 実体名（リソースに付ける名前） | `{prefix}-{env}-{service}` | `myapp-prd-api`, `myapp-dev-db` |
| ファイル名 | snake_case、リソース種別単位で分割 | `cloud_run.tf`, `cloud_sql.tf`, `vpc.tf` |
| 変数定義ファイル | `variables.tf`（定義）、`terraform.tfvars`（値） | — |
| ローカル値ファイル | `locals.tf` に集約 | — |
| 出力値ファイル | `outputs.tf` に集約 | — |
| プロバイダ設定 | `provider.tf` | — |

### リソースブロック命名例

```hcl
# resource "プロバイダ_サービス" "HCL識別子"
resource "google_cloud_run_v2_service" "api_server" {
  name = "${local.prefix}-${local.env}-api"  # 実体名
  # ...
}

resource "aws_db_instance" "main" {
  identifier = "${local.prefix}-${local.env}-db"  # 実体名
  # ...
}
```

## コメント規約

- 日本語で記述する
- 理由（Why）を残す: 何をしているかより「なぜそうしているか」を記述
- プレフィックス活用:
  - `TODO`: 未対応のタスク
  - `NOTE`: 特記事項・注意点
- セクション区切り: `# -----------------------------------------`

```hcl
# -----------------------------------------
# Cloud SQL — メインDB
# -----------------------------------------

# NOTE: point_in_time_recovery は prd のみ有効
#       dev/stg は不要（コスト削減のため）
resource "google_sql_database_instance" "main" {
  # ...
}
```

## tflint 設定

```hcl
# .tflint.hcl
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "google" {
  enabled = true
  version = "0.31.0"
  source  = "github.com/terraform-linters/tflint-ruleset-google"
}

plugin "aws" {
  enabled = true
  version = "0.38.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
```

## terraform fmt

```bash
# フォーマットチェック（CI用）
terraform fmt -recursive -check

# 自動フォーマット（ローカル用）
terraform fmt -recursive
```
