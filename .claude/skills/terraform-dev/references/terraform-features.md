# Terraform新機能（1.7〜1.11）

`required_version = "~> 1.10"` 以降で利用可能な主要機能とProvider変更点。

## Contents

- [removedブロック（1.7+）](#removedブロック17) — stateからリソースを安全に除外
- [importブロック（1.5+）](#importブロック15) — 既存リソースをstateに取り込む
- [Ephemeralリソース（1.10+）](#ephemeralリソース110) — stateに永続化されない一時データ
- [Write-only属性（1.11+）](#write-only属性111) — plan/stateに保存されない機密値
- [AWS Provider v6 主要変更点](#aws-provider-v6-主要変更点)
- [Google Provider v7 主要変更点](#google-provider-v7-主要変更点)

## removedブロック（1.7+）

stateからリソースを安全に除外する。`terraform state rm`の宣言的代替。

```hcl
# リソースをTerraform管理から外す（実体は残す）
removed {
  from = google_compute_instance.legacy_server

  lifecycle {
    destroy = false  # 実体を削除しない
  }
}
```

## importブロック（1.5+）

既存リソースをstateに取り込む。`terraform import`の宣言的代替。

```hcl
import {
  to = google_compute_network.existing_vpc
  id = "projects/my-project/global/networks/existing-vpc"
}

resource "google_compute_network" "existing_vpc" {
  name                    = "existing-vpc"
  auto_create_subnetworks = false
}
```

## Ephemeralリソース（1.10+）

一時的なデータ（短命トークン等）を参照する。stateに永続化されない。

```hcl
# Secret Managerの値を一時参照（stateに保存されない）
ephemeral "google_secret_manager_secret_version" "db_password" {
  secret  = "db-password"
  version = "latest"
}

resource "google_sql_user" "app_user" {
  instance = google_sql_database_instance.main.name
  name     = "app_user"
  password = ephemeral.google_secret_manager_secret_version.db_password.secret_data
}
```

## Write-only属性（1.11+）

パスワード等の機密値をplan/stateに一切保存しない。

```hcl
resource "aws_db_instance" "main" {
  identifier     = "${local.prefix}-${local.env}-rds"
  engine         = "postgres"
  engine_version = "17"

  # write_only: plan/stateに保存されない（対応リソースのみ）
  password_wo         = var.db_password
  password_wo_version = 1  # 値を更新する際にインクリメント
}
```

> **NOTE**: Ephemeral/Write-onlyはProvider側の対応も必要。Google Provider v7.x / AWS Provider v6.x で主要リソースが対応済み。

## AWS Provider v6 主要変更点

| 項目 | v5 | v6 |
|------|-----|-----|
| `tags_all` 属性 | 利用可能 | **削除** — `tags`のみ使用 |
| Boolean引数 | `0`/`1`許容 | `true`/`false`のみ |
| `default_tags` | 利用可能 | 利用可能（変更なし） |

## Google Provider v7 主要変更点

| 項目 | v6以前 | v7 |
|------|--------|-----|
| importフォーマット | 緩い検証 | **厳格化** — ドキュメント通りの形式が必須 |
| `labels` | 利用可能 | 利用可能（変更なし） |
| `google_compute_network` の `labels` | 一部v6でサポート | 完全サポート |
