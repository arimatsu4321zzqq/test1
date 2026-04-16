# CI/CD 品質ゲート詳細

GitHub Actionsワークフロー例と品質チェックコマンド一覧。

## Contents

- [GitHub Actions ワークフロー例](#github-actions-ワークフロー例) — PR時の自動チェック
- [品質チェックコマンド一覧](#品質チェックコマンド一覧) — ローカル実行用コマンド

## GitHub Actions ワークフロー例

```yaml
name: Terraform CI

on:
  pull_request:
    paths:
      - 'terraform/**'

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v4

      - name: Terraform Format
        run: terraform fmt -recursive -check

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate

      - name: TFLint
        uses: terraform-linters/setup-tflint@v6

      - name: Run TFLint
        run: tflint --recursive

      # NOTE: tfsecは非推奨（Trivyに統合済み）。
      # 2026年3月にtrivy-actionがサプライチェーン攻撃を受けたため、
      # コミットSHAでピン留めすること（バージョンタグは信頼しない）。
      - name: Trivy IaC Scan
        uses: aquasecurity/trivy-action@<commit-sha>  # 必ず検証済みSHAを使用
        with:
          scan-type: config
          scan-ref: terraform/

      - name: Infracost
        uses: infracost/actions/setup@v3
        with:
          api-key: ${{ secrets.INFRACOST_API_KEY }}

      - name: Generate Infracost diff
        run: |
          infracost diff --path=terraform/ \
            --format=json \
            --out-file=/tmp/infracost.json

      - name: Post Infracost comment
        run: |
          infracost comment github --path=/tmp/infracost.json \
            --repo=$GITHUB_REPOSITORY \
            --pull-request=${{ github.event.pull_request.number }} \
            --github-token=${{ github.token }}
```

## 品質チェックコマンド一覧

```bash
# フォーマットチェック
terraform fmt -recursive -check

# 構文検証
terraform validate

# Linter
tflint --recursive

# セキュリティスキャン（tfsecは非推奨、Trivyに統合済み）
trivy config .
# または
checkov -d .

# Plan（差分確認）
terraform plan -detailed-exitcode

# コスト見積もり
infracost breakdown --path=.
```
