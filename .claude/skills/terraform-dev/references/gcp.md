# GCP リソース実装パターン

GCP Provider設定、環境別構成、主要リソースの完全例。

## Contents

- [GCP Provider設定](#gcp-provider設定) — required_providers・バージョン制約・backend
- [完全なlocals.tf テンプレート](#完全なlocalstf-テンプレート) — 共通変数・リソース名定義
- [環境別リソース構成パターン](#環境別リソース構成パターン) — dev/stg/prd方針、Cloud SQL・Cloud Run構成例
- [VPC + サブネット 完全例](#vpc--サブネット-完全例) — ネットワーク・Private IP構成
- [Cloud SQL 完全例](#cloud-sql-完全例) — インスタンス・ユーザー・Secret Manager連携
- [Cloud Run 完全例](#cloud-run-完全例) — サービス・VPCアクセス・IAM
- [Artifact Registry 完全例](#artifact-registry-完全例) — Dockerリポジトリ・クリーンアップ

## GCP Provider設定

```hcl
terraform {
  required_version = "~> 1.10"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 7.0"
    }
  }

  backend "gcs" {
    bucket = "tfstate-myorg-dev"
    prefix = "terraform/state/dev/default"
  }
}

provider "google" {
  project = local.project_id
  region  = local.region
}
```

## 完全なlocals.tf テンプレート

```hcl
# -----------------------------------------
# Common Variables
# -----------------------------------------
locals {
  # 環境・プロジェクト
  env    = terraform.workspace != "" ? terraform.workspace : "dev"
  prefix = "dsk-pocpay"
  region = "asia-northeast1"
  zone   = "asia-northeast1-a"

  # 環境別設定
  force_destroy = local.env == "dev"

  # 共通ラベル
  common_labels = {
    environment = local.env
    managed     = "terraform"
    owner       = "platform"
    system      = local.prefix
  }
}

# -----------------------------------------
# Resource Names
# -----------------------------------------
locals {
  # VPC
  vpc_name_main = "${local.prefix}-${local.env}-vpc"

  # Cloud SQL
  csql_main_ins_name   = "${local.prefix}-csql-ins01"
  csql_private_ip_name = "${local.prefix}-csql-private-ip"

  # Artifact Registry
  artifactregistry_repository_name = "${local.prefix}-afr-store"

  # Cloud Armor
  security_policy_name = "${local.prefix}-security-policy"

  # Cloud Run
  cloudrun_service_name = "${local.prefix}-${local.env}-app"
}
```

## 環境別リソース構成パターン

環境（dev/stg/prd）によって可用性・性能要件が異なるため、構成を分岐。

### 設計方針

| 環境 | 方針 |
|------|------|
| **dev/stg** | 単一ゾーン、最小リソース、コスト最適化優先 |
| **prd** | マルチゾーン（高可用性）、十分なリソース確保、自動フェイルオーバー対応 |

### Cloud SQL 構成例

```hcl
# dev/stg: ZONAL構成（コスト優先）
resource "google_sql_database_instance" "main" {
  name             = local.csql_main_ins_name
  database_version = "POSTGRES_17"
  region           = local.region

  settings {
    tier              = local.env == "prd" ? "db-custom-4-16384" : "db-f1-micro"
    availability_type = local.env == "prd" ? "REGIONAL" : "ZONAL"

    backup_configuration {
      enabled            = true
      point_in_time_recovery_enabled = local.env == "prd"
    }
  }
}
```

### Cloud Run 構成例

```hcl
resource "google_cloud_run_v2_service" "app" {
  name     = local.cloudrun_service_name
  location = local.region

  template {
    scaling {
      min_instance_count = local.env == "prd" ? 2 : 0
      max_instance_count = local.env == "prd" ? 10 : 2
    }

    containers {
      image = local.container_image

      resources {
        limits = {
          cpu    = local.env == "prd" ? "2" : "1"
          memory = local.env == "prd" ? "2Gi" : "512Mi"
        }
      }
    }
  }
}
```

## VPC + サブネット 完全例

```hcl
# -----------------------------------------
# Network: VPC
# -----------------------------------------
resource "google_compute_network" "vpc_network_main" {
  name                    = local.vpc_name_main
  auto_create_subnetworks = false

  labels = merge(local.common_labels, {
    component = "network"
  })
}

# -----------------------------------------
# Network: Subnet
# -----------------------------------------
resource "google_compute_subnetwork" "subnet_main" {
  name          = "${local.prefix}-${local.env}-subnet-main"
  ip_cidr_range = local.env == "prd" ? "10.0.0.0/16" : "10.1.0.0/24"
  region        = local.region
  network       = google_compute_network.vpc_network_main.id

  private_ip_google_access = true

  log_config {
    aggregation_interval = "INTERVAL_10_MIN"
    flow_sampling        = 0.5
    metadata             = "INCLUDE_ALL_METADATA"
  }
}

# -----------------------------------------
# Network: Cloud SQL Private IP
# -----------------------------------------
resource "google_compute_global_address" "csql_private_ip" {
  name          = local.csql_private_ip_name
  purpose       = "VPC_PEERING"
  address_type  = "INTERNAL"
  prefix_length = 16
  network       = google_compute_network.vpc_network_main.id
}

resource "google_service_networking_connection" "private_vpc_connection" {
  network                 = google_compute_network.vpc_network_main.id
  service                 = "servicenetworking.googleapis.com"
  reserved_peering_ranges = [google_compute_global_address.csql_private_ip.name]
}
```

## Cloud SQL 完全例

```hcl
# -----------------------------------------
# Database: Cloud SQL Instance
# -----------------------------------------
resource "google_sql_database_instance" "main_csql_ins" {
  name             = local.csql_main_ins_name
  database_version = "POSTGRES_17"
  region           = local.region

  # NOTE: 削除保護。本番では true にすること
  deletion_protection = local.env == "prd"

  settings {
    tier              = local.env == "prd" ? "db-custom-4-16384" : "db-f1-micro"
    availability_type = local.env == "prd" ? "REGIONAL" : "ZONAL"
    disk_size         = local.env == "prd" ? 100 : 10
    disk_type         = "PD_SSD"
    disk_autoresize   = true

    ip_configuration {
      ipv4_enabled    = false
      private_network = google_compute_network.vpc_network_main.id
    }

    backup_configuration {
      enabled                        = true
      point_in_time_recovery_enabled = local.env == "prd"
      start_time                     = "03:00"
      location                       = local.region

      backup_retention_settings {
        retained_backups = local.env == "prd" ? 30 : 7
      }
    }

    maintenance_window {
      day          = 7  # Sunday
      hour         = 3
      update_track = "stable"
    }

    database_flags {
      name  = "log_min_duration_statement"
      value = "1000"  # 1秒以上のクエリをログ
    }
  }

  depends_on = [google_service_networking_connection.private_vpc_connection]

  labels = merge(local.common_labels, {
    component = "database"
  })
}

# -----------------------------------------
# Database: User
# -----------------------------------------
data "google_secret_manager_secret_version" "db_password" {
  secret  = "db-password"
  version = "latest"
}

resource "google_sql_user" "app_user" {
  instance = google_sql_database_instance.main_csql_ins.name
  name     = "app_user"
  password = data.google_secret_manager_secret_version.db_password.secret_data
}
# NOTE: Cloud SQL は IAM DB Auth の採用も検討すること
```

## Cloud Run 完全例

```hcl
# -----------------------------------------
# Compute: Cloud Run Service
# -----------------------------------------
resource "google_cloud_run_v2_service" "app" {
  name     = local.cloudrun_service_name
  location = local.region
  ingress  = "INGRESS_TRAFFIC_ALL"

  template {
    service_account = google_service_account.cloudrun_sa.email

    scaling {
      min_instance_count = local.env == "prd" ? 2 : 0
      max_instance_count = local.env == "prd" ? 10 : 2
    }

    vpc_access {
      connector = google_vpc_access_connector.connector.id
      egress    = "PRIVATE_RANGES_ONLY"
    }

    containers {
      image = "${local.region}-docker.pkg.dev/${local.project_id}/${local.artifactregistry_repository_name}/app:latest"

      ports {
        container_port = 8000
      }

      resources {
        limits = {
          cpu    = local.env == "prd" ? "2" : "1"
          memory = local.env == "prd" ? "2Gi" : "512Mi"
        }
        cpu_idle = local.env != "prd"
      }

      env {
        name  = "ENV"
        value = local.env
      }

      env {
        name = "DATABASE_URL"
        value_source {
          secret_key_ref {
            secret  = "database-url"
            version = "latest"
          }
        }
      }

      startup_probe {
        http_get {
          path = "/health"
          port = 8000
        }
        initial_delay_seconds = 10
        period_seconds        = 3
        failure_threshold     = 3
      }
    }
  }

  labels = merge(local.common_labels, {
    component = "compute"
  })
}

# -----------------------------------------
# IAM: Cloud Run Invoker
# -----------------------------------------
resource "google_cloud_run_v2_service_iam_member" "invoker" {
  project  = google_cloud_run_v2_service.app.project
  location = google_cloud_run_v2_service.app.location
  name     = google_cloud_run_v2_service.app.name
  role     = "roles/run.invoker"
  member   = "allUsers"
}
# NOTE: 本番では適切な認証を設定すること
```

## Artifact Registry 完全例

```hcl
# -----------------------------------------
# Storage: Artifact Registry
# -----------------------------------------
resource "google_artifact_registry_repository" "artifact_registry_store" {
  repository_id = local.artifactregistry_repository_name
  location      = local.region
  format        = "DOCKER"
  description   = "Container images for ${local.prefix}"

  cleanup_policies {
    id     = "keep-minimum-versions"
    action = "KEEP"

    most_recent_versions {
      keep_count = 5
    }
  }

  labels = merge(local.common_labels, {
    component = "storage"
  })
}
```
