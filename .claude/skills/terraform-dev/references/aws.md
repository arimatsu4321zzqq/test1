# AWS リソース実装パターン

AWS Provider設定、主要リソースの完全例。

## Contents

- [AWS Provider + 共通タグ](#aws-provider--共通タグ) — default_tags、S3 backend
- [VPC + サブネット例](#vpc--サブネット例) — VPC・サブネット・セキュリティグループ
- [RDS 完全例](#rds-完全例) — RDSインスタンス・Secrets Manager連携

## AWS Provider + 共通タグ

```hcl
# -----------------------------------------
# Provider: AWS
# -----------------------------------------
terraform {
  required_version = "~> 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  backend "s3" {
    bucket         = "tfstate-myorg-dev"
    key            = "terraform/state/dev/default/terraform.tfstate"
    region         = "ap-northeast-1"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}

provider "aws" {
  region = local.region

  default_tags {
    tags = {
      Environment = local.env
      Managed     = "terraform"
      Owner       = "platform"
      System      = local.prefix
    }
  }
}

locals {
  prefix = "myproj"
  env    = "dev"
  region = "ap-northeast-1"
}
```

## VPC + サブネット例

```hcl
# -----------------------------------------
# Network: VPC
# -----------------------------------------
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = { Name = "${local.prefix}-${local.env}-vpc" }
}

# -----------------------------------------
# Network: Subnets
# -----------------------------------------
resource "aws_subnet" "private_a" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.1.0/24"
  availability_zone = "${local.region}a"

  tags = { Name = "${local.prefix}-${local.env}-subnet-private-a" }
}

resource "aws_subnet" "private_c" {
  vpc_id            = aws_vpc.main.id
  cidr_block        = "10.0.2.0/24"
  availability_zone = "${local.region}c"

  tags = { Name = "${local.prefix}-${local.env}-subnet-private-c" }
}

# -----------------------------------------
# Network: Security Group (RDS)
# -----------------------------------------
resource "aws_security_group" "rds" {
  name   = "${local.prefix}-${local.env}-rds-sg"
  vpc_id = aws_vpc.main.id

  ingress {
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
    description = "PostgreSQL from VPC"
  }

  tags = { Name = "${local.prefix}-${local.env}-rds-sg" }
}

resource "aws_db_subnet_group" "main" {
  name       = "${local.prefix}-${local.env}-db-subnet"
  subnet_ids = [aws_subnet.private_a.id, aws_subnet.private_c.id]

  tags = { Name = "${local.prefix}-${local.env}-db-subnet" }
}
```

## RDS 完全例

```hcl
# -----------------------------------------
# Database: RDS Instance
# -----------------------------------------
resource "aws_db_instance" "main" {
  identifier     = "${local.prefix}-${local.env}-rds"
  engine         = "postgres"
  engine_version = "17"

  instance_class      = local.env == "prd" ? "db.r6g.large" : "db.t3.micro"
  allocated_storage   = local.env == "prd" ? 100 : 20
  storage_encrypted   = true
  multi_az            = local.env == "prd"
  deletion_protection = local.env == "prd"
  skip_final_snapshot = local.env != "prd"

  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  username = "app_user"
  password = data.aws_secretsmanager_secret_version.db_password.secret_string

  backup_retention_period = local.env == "prd" ? 30 : 7
  backup_window           = "03:00-04:00"
  maintenance_window      = "sun:04:00-sun:05:00"

  tags = { Name = "${local.prefix}-${local.env}-rds" }
}

# -----------------------------------------
# Secret: DB Password
# -----------------------------------------
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "${local.prefix}-${local.env}-db-password"
}
# NOTE: 本番ではIAM DB Authの採用も検討すること
```
