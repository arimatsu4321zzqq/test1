# インストールと環境設定

## Contents

- [基本インストール](#基本インストール)
- [環境変数](#環境変数)

## 基本インストール

```bash
pip install google-adk
# PostgreSQL 用
pip install asyncpg
```

## 環境変数

```bash
# Vertex AI 使用時（本番推奨）
export GOOGLE_GENAI_USE_VERTEXAI=TRUE
export GOOGLE_CLOUD_PROJECT="your-project-id"
export GOOGLE_CLOUD_LOCATION="us-central1"

# Google AI Studio 使用時（開発用）
export GOOGLE_API_KEY="your-api-key"
export GOOGLE_GENAI_USE_VERTEXAI=FALSE

# LiteLLM 経由（他社モデル使用時）
export OPENAI_API_KEY="your-openai-key"
export ANTHROPIC_API_KEY="your-anthropic-key"
export OLLAMA_API_BASE="http://localhost:11434"

# PostgreSQL 接続
export DATABASE_URL="postgresql+asyncpg://user:pass@host:5432/dbname"
```
