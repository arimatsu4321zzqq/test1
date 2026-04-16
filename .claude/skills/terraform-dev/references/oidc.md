# Workload Identity Federation (OIDC) 詳細

GitHub Actions等からGCPリソースへアクセスするためのOIDC設定。APIバグ・命名戦略・トラブルシューティング。

## Contents

- [API バグとライフサイクル管理](#api-バグとライフサイクル管理) — 削除後の残骸問題、影響範囲
- [推奨命名戦略](#推奨命名戦略) — プロジェクト接頭辞・バージョニング・タイムスタンプ
- [トラブルシューティング](#トラブルシューティング) — エラー別対処方法
- [再作成が必要になった場合の手順](#再作成が必要になった場合の手順) — 即座の対応・待機・サポート経由
- [undeletable ディレクトリ構成例](#undeletable-ディレクトリ構成例) — ファイル構成・outputs・remote_state参照

## API バグとライフサイクル管理

**削除後の残骸問題（Critical）**:
- Workload Identity Pool/Providerを削除しても、Google Cloud API内部にメタデータが残存
- 同一名での再作成時に `entity already exists` または `ALREADY_EXISTS` エラーが発生
- 原因: Google Cloud IAM API の Soft Delete 機能の副作用（推測）

**影響範囲**:
| 対象 | 対応 |
|------|------|
| Workload Identity Pool/Provider | **必須対応** |
| Service Account | 推奨対応 |
| GCS Bucket | 推奨対応 |
| その他グローバルユニークリソース | 推奨対応 |

**影響度**: apply → destroy → apply のサイクルで確実にエラーが発生

## 推奨命名戦略

### 1. プロジェクト接頭辞を必須化

```hcl
# terraform/environments/prd/undeletable/local.tf
locals {
  prefix = "tm-gen"  # プロジェクト固有の識別子（必須）

  # OIDC リソース
  wlid_pool_name     = "${local.prefix}-${local.env}-wlid-pool"
  wlid_provider_name = "${local.prefix}-${local.env}-wlid-provider"

  # サービスアカウント
  gha_tf_ac_id = "${local.prefix}-${local.env}-sa-gha-tf"
}
```

### 2. バージョニング戦略（再作成が予想される場合）

```hcl
# 初回作成
wlid_pool_name = "${local.prefix}-${local.env}-wlid-pool-v1"

# 削除後の再作成（v2, v3... でバージョンアップ）
wlid_pool_name = "${local.prefix}-${local.env}-wlid-pool-v2"
```

### 3. タイムスタンプ戦略（テスト環境）

```bash
# テスト環境での一時的なリソース作成
POOL_ID="test-wlid-pool-$(date +%Y%m%d)"  # 例: test-wlid-pool-20250117
```

## トラブルシューティング

| エラーメッセージ | 原因 | 対処方法 | 優先度 |
|----------------|------|---------|--------|
| `entity already exists` | 削除後の残骸がAPI内部に残存 | リソース名を変更（v2, 日付サフィックス等） | High |
| `ALREADY_EXISTS` | 同上 | 1) リソース名変更（推奨）<br>2) 24時間待機<br>3) GCPサポート連絡 | High |
| `PERMISSION_DENIED` | IAM権限不足 | `roles/iam.workloadIdentityPoolAdmin` を付与 | Medium |
| `INVALID_ARGUMENT` | attribute_condition の構文エラー | CEL式の構文確認、ドキュメント参照 | Low |

## 再作成が必要になった場合の手順

**シナリオ**: Workload Identity Pool を誤って削除してしまった

**1. 即座の対応（推奨）**
```hcl
# terraform/environments/prd/undeletable/local.tf のリソース名を変更
wlid_pool_name     = "tm-gen-prd-wlid-pool-v2"  # v1 → v2
wlid_provider_name = "tm-gen-prd-wlid-provider-v2"
```

**2. 待機による対応（非推奨）**
- 削除後24時間待機すると再作成できる場合がある
- 確実性が低いため、本番環境では推奨しない

**3. GCP サポート経由（確実だが時間がかかる）**
- Google Cloudサポートへ連絡し、API内部の残骸削除を依頼
- 対応まで数営業日かかる可能性

## undeletable ディレクトリ構成例

```
terraform/environments/{env}/
├── undeletable/
│   ├── 00_setup_guide.tf     # セットアップ手順（コメント）
│   ├── provider.tf           # Backend: state/undeletable
│   ├── local.tf              # OIDC関連変数
│   ├── 01_workloadidentity.tf  # 手動作成ガイド（コメント）
│   ├── 02_iam.tf             # Service Account, IAM Binding
│   └── outputs.tf            # SA email等をexport
│
└── default/
    ├── provider.tf           # Backend: state/default
    └── ...
```

### outputs.tf での出力例

```hcl
# undeletable/outputs.tf
output "gha_service_account_email" {
  description = "GitHub Actions用サービスアカウントのメールアドレス"
  value       = google_service_account.gha_terraform.email
}

output "workload_identity_pool_name" {
  description = "Workload Identity Pool名"
  value       = local.wlid_pool_name
}
```

### default/からの参照例

```hcl
# default/data.tf
data "terraform_remote_state" "undeletable" {
  backend = "gcs"
  config = {
    bucket = "tfstate-myorg-${local.env}"
    prefix = "terraform/state/${local.env}/undeletable"
  }
}

# 使用例
output "sa_email" {
  value = data.terraform_remote_state.undeletable.outputs.gha_service_account_email
}
```
