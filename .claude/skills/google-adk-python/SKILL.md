---
name: google-adk-python
description: >-
  Google Agent Development Kit (ADK) を使用したPythonエージェント開発。
  Agent (LlmAgent)、SequentialAgent、ParallelAgent、LoopAgent、BaseAgent、
  Runner、DatabaseSessionService、AgentTool、Context、output_key、App、
  EventsCompactionConfig、Cloud Run デプロイ、PostgreSQL セッション永続化、
  LiveRequestQueue、run_live、音声ストリーミング、Bidiストリーミング、
  リアルタイム音声エージェント、WebSocket、Gemini Live APIを含む。
  ADKエージェント作成、Geminiエージェント開発、マルチエージェント構築、
  AIエージェント実装、ADK実装、ADK開発、エージェント開発、ワークフローオーケストレーション、
  音声対話、ボイスエージェント、リアルタイム通信時に使用。
  「エージェント作って」「エージェント実装」「エージェント開発」「ADK実装」「ADK開発」
  「ADKでマルチエージェント」「音声エージェント実装」
  「Geminiエージェント開発」等のリクエストや、
  既存ADKプロジェクトへの機能追加・修正時にも必ず使用すること。
---

# Google ADK Python 開発ガイド

Google ADK は Gemini 向けに最適化されたオープンソースの Python フレームワーク。AIエージェントの構築・オーケストレーション・デプロイをサポートする。

## 技術スタック

| 技術 | バージョン | 用途 |
|------|-----------|------|
| Python | 3.10+（3.10以上必須。fastapi-devと併用時は3.13+推奨） | ランタイム |
| google-adk | 最新 | エージェントフレームワーク |
| google-genai | 最新 | Gemini API クライアント |
| asyncpg | 最新 | PostgreSQL 非同期ドライバ |
| SQLAlchemy | 2.x | DB接続（ADK内部使用） |
| FastAPI | 0.135+（fastapi-devスキルと同一） | APIサーバー（ADK組み込み） |
| Pydantic | 2.x | スキーマ定義 |
| uvicorn | 最新 | ASGIサーバー |

## 制約

### 厳守（変更不可）

- **セッションサービスは `InMemorySessionService`（開発・テスト）と `DatabaseSessionService`（本番）の2種を使い分ける**。本番で `DatabaseSessionService` を使用する場合は Cloud SQL（PostgreSQL）を接続先とする
  - **Why:** InMemoryはプロセス再起動でデータが消失するため本番環境では不適切。Cloud SQLはマネージドでバックアップ・HA対応が容易
- **デプロイ先は Cloud Run（コンテナ環境）**。Agent Engine へのデプロイは行わない
  - **Why:** Agent Engineはエンタープライズ向けで柔軟性が低い。Cloud Runならカスタムミドルウェア・認証・エンドポイントを自由に構成できる
- **FastAPI のコーディング規約は fastapi-dev スキルに従う**。カスタム FastAPI でエンドポイントを実装する場合（方法2）、ルーティング・スキーマ定義・エラーハンドリング・ディレクトリ構成等は fastapi-dev スキルのルールを優先する。ADK 組み込みの `get_fast_api_app`（方法1）を使用する場合はこの限りではない
  - **Why:** プロジェクト全体のコード一貫性を保ち、ADK固有コードと通常のFastAPIコードで規約が分裂するのを防ぐ
- **`Agent`（`LlmAgent` のエイリアス）を標準 import として使用する**: `from google.adk import Agent`
  - **Why:** 公式のエイリアスを統一使用することでコードの可読性を保つ。`LlmAgent` は内部実装名
- **`Context` を統一コンテキストとして使用する**: `from google.adk import Context`（旧 `ToolContext` / `CallbackContext` は非推奨エイリアス）
  - **Why:** 旧APIとの混在を防ぎ、ツール・コールバック間で一貫したコンテキストアクセスを保証する
- **ツール関数には型ヒントと docstring を必須とする**。LLM がツール選択に使用する
  - **Why:** LLMはdocstringからツールの用途を判断し、型ヒントから引数の型を推論する。不足するとツールが正しく呼び出されない
- **エージェント名は Python 識別子として有効な文字列のみ使用**（`"user"` は予約語で使用不可）
  - **Why:** ADK内部でPython識別子として処理されるため、ハイフンや予約語を使うとランタイムエラーが発生する
- **`session.state` を直接変更しない**。必ず `context.state['key'] = value` または `output_key` 経由で更新する
  - **Why:** 直接変更はイベントに記録されず、永続化・追跡・デバッグができなくなる
- **`output_schema` と `tools` は同時指定不可**。構造化出力時はツールを使えない
  - **Why:** Gemini APIの制約。構造化出力モードではモデルがツール呼び出しを生成できない
- **Clerk認証との統合**: ADKエンドポイントをClerk認証で保護する場合、カスタムFastAPI（方法2）を使い、clerk-authスキルの `utils/auth.py` でトークン検証を行う。認証済みユーザー情報は `session.state['clerk_user_id']` 経由でADKエージェントに渡す
  - **Why:** ADK組み込みの`get_fast_api_app`は認証ミドルウェアの追加が困難なため、認証が必要な場合はカスタムFastAPIが前提となる

### 推奨（標準パターン）

- `App` クラスで Runner を構成し、Plugins・圧縮・キャッシュを統合管理する
  - **Why:** Runner を直接使うと Plugins や圧縮設定がバラバラになり、設定の重複や不整合が起きやすい
- `GlobalInstructionPlugin` でアプリ全体の指示を統一する（`global_instruction` は非推奨）
  - **Why:** 公式に非推奨化された `global_instruction` を使い続けると将来のAPIバージョンで互換性が失われるリスクがある
- エージェント1つにつき責務を1つに限定する（単一責任）
  - **Why:** 複数責務を持つエージェントはinstructionが肥大化し、ツール選択精度が低下する
- `output_key` と `{key}` テンプレートでエージェント間データ共有する
  - **Why:** state の直接操作よりもイベント追跡が容易で、パイプラインの依存関係が明示的になる
- 非同期パターン（`async/await`）をデフォルトで使用する
  - **Why:** ADK内部は非同期で動作するため、同期ツールはスレッドプールを消費しパフォーマンスが低下する
- コールバックは単一関数ではなくリスト形式で渡す（拡張性のため）
  - **Why:** リスト形式なら後からコールバックを追加する際に既存コードを変更する必要がない
- `generate_content_config` で safety_settings を明示的に設定する
  - **Why:** デフォルトのsafety設定はツール呼び出しを含むレスポンスをブロックすることがあり、エージェントの動作が不安定になる

### 自由（状況に応じて判断）

- モデル選択（Gemini / LiteLLM 経由で GPT・Claude・Ollama 等 / Anthropic直接 / Gemma）
- ワークフローエージェントの組み合わせ（Sequential / Parallel / Loop / Custom）
- ツール定義方式（関数 / クラス / AgentTool / MCPToolset / LongRunningFunctionTool）
- A2A（Agent-to-Agent）プロトコルの使用有無（experimental）

## ディレクトリ構造

```
<service>/
├── agents/
│   ├── __init__.py          # root_agent のエクスポート
│   ├── root_agent.py        # ルートエージェント定義
│   ├── <domain>_agent.py    # ドメイン別サブエージェント
│   └── workflows/           # ワークフローエージェント
│       └── <name>_flow.py
├── tools/
│   ├── __init__.py
│   ├── <domain>_tools.py    # ドメイン別ツール
│   └── shared_tools.py      # 共通ツール
├── callbacks/
│   ├── __init__.py
│   └── <purpose>.py         # コールバック定義
├── schemas/
│   ├── __init__.py
│   └── <domain>.py          # Pydantic スキーマ
├── config.py                # 設定（環境変数）
├── session.py               # セッションサービス初期化
├── main.py                  # FastAPI エントリーポイント
├── Dockerfile
└── requirements.txt
```

## エージェントの種類

### 1. Agent（LlmAgent）— 推論エージェント

LLM を核とした動的意思決定エージェント。`Agent` は `LlmAgent` の公式エイリアス。

**主要パラメータ:**

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `name` | `str` | 一意識別子（Python 識別子、`"user"` 不可） |
| `model` | `str \| BaseLlm` | モデル名。未設定時は親から継承。デフォルト `gemini-2.5-flash` |
| `instruction` | `str \| InstructionProvider` | 動的指示。`{key}` で state 値注入、`{key?}` で省略可能 |
| `description` | `str` | 機能概要（マルチエージェントルーティングに使用） |
| `tools` | `list[ToolUnion]` | 関数 / BaseTool / BaseToolset |
| `sub_agents` | `list[BaseAgent]` | 委任先サブエージェント |
| `output_key` | `str \| None` | 最終応答を state に保存するキー |
| `output_schema` | `type[BaseModel] \| None` | JSON 構造化出力（tools と併用不可） |
| `input_schema` | `type[BaseModel] \| None` | AgentTool 使用時の入力スキーマ |
| `include_contents` | `'default' \| 'none'` | `'none'` でステートレス（履歴なし） |
| `planner` | `BasePlanner \| None` | 計画サポート（ThinkingConfig 等） |
| `generate_content_config` | `GenerateContentConfig \| None` | temperature / safety 設定 |

### 2. SequentialAgent — 順次実行

サブエージェントを登録順に実行。`output_key` → `{key}` でパイプライン的にデータを渡す。

### 3. ParallelAgent — 並列実行

サブエージェントを同時実行。各エージェントは分離ブランチで動作し、状態の自動共有はない。

### 4. LoopAgent — 反復実行

サブエージェントを繰り返し実行。`max_iterations` またはツール内 `context.actions.escalate = True` で終了。

### 5. CustomAgent（BaseAgent 継承）

`_run_async_impl` をオーバーライドして独自のオーケストレーションロジックを実装する。

## Plugins（v1.26+）

`App` にアプリ全体で適用されるプラグインを設定できる。

| プラグイン | 用途 |
|-----------|------|
| `GlobalInstructionPlugin` | 全エージェントへの共通指示（`global_instruction` の後継） |
| `DebugLoggingPlugin` | デバッグログ出力 |
| `ReflectAndRetryToolPlugin` | ツール失敗時の自動リトライ |
| `SaveFilesAsArtifactsPlugin` | ファイルをアーティファクトとして保存 |
| `ContextFilterPlugin` | コンテキストフィルタリング |
| `BigQueryAgentAnalyticsPlugin` | BigQuery分析 |

## 新ツール（v1.26+）

| ツール | 用途 |
|--------|------|
| `LongRunningFunctionTool` | 中断・再開可能な長時間実行ツール |
| `MCPToolset` / `McpToolset` | MCP（Model Context Protocol）サーバー連携 |
| `ExampleTool` | Few-shot例をツールとして提供 |
| `get_user_choice` | ユーザー確認（HITL）ツール |
| `load_memory` / `preload_memory` | メモリ操作ツール |
| `load_artifacts` | アーティファクト読み込みツール |

## モデルプロバイダ

| プロバイダ | import | 備考 |
|-----------|--------|------|
| Gemini（デフォルト） | `model="gemini-2.5-flash"` | デフォルトモデル |
| LiteLLM | `from google.adk.models.lite_llm import LiteLlm` | GPT/Claude/Ollama等 |
| Anthropic直接 | `from google.adk.models.anthropic_llm import Claude` | `pip install google-adk[extensions]` |
| Gemma | `from google.adk.models import Gemma` | ローカルGemma |

## A2A（Agent-to-Agent）プロトコル（experimental）

リモートのA2A対応エージェントと連携する。

- `RemoteA2aAgent`: リモートA2Aエージェントを呼び出す
- `A2aAgentExecutor`: ADKエージェントをA2Aサーバーとして公開
- `get_fast_api_app(a2a=True)` でA2Aエンドポイントを有効化

## セッションと状態管理

### セッションサービス

| サービス | 用途 | 永続化 | 接続先 |
|---------|------|--------|--------|
| `InMemorySessionService` | 開発・テスト・プロトタイプ | なし | — |
| `DatabaseSessionService` | **本番・ステージング** | あり | **Cloud SQL（PostgreSQL）** |

- 開発時は `InMemorySessionService` で手軽に動作確認できる
- 本番では `DatabaseSessionService` + Cloud SQL（PostgreSQL + asyncpg）を使用する
- 環境変数 `DATABASE_URL` の有無で自動切り替えするパターンを推奨（[references/session.md](references/session.md) の session.py 例を参照）

### 状態スコープ

| プレフィックス | スコープ | 永続化 | 例 |
|--------------|---------|--------|-----|
| （なし） | セッション内 | DB時あり | `state['step'] = 'confirm'` |
| `user:` | ユーザーの全セッション | DB時あり | `state['user:lang'] = 'ja'` |
| `app:` | アプリ全体 | DB時あり | `state['app:version'] = '1.0'` |
| `temp:` | 現在の呼び出しのみ | なし | `state['temp:flag'] = True` |

## エージェント間通信パターン

| パターン | 方式 | 適用場面 |
|---------|------|---------|
| 状態共有 | `output_key` + `{key}` テンプレート | SequentialAgent パイプライン |
| LLM 駆動委任 | `transfer_to_agent()` 自動生成 | 動的ルーティング（`description` 必須） |
| AgentTool | エージェントをツールとしてラップ | 明示的な呼び出し制御 |
| BaseAgent 直接呼び出し | `_run_async_impl` 内で `run_async` | カスタムオーケストレーション |

## コールバック

| コールバック | タイミング | 戻り値で制御 |
|------------|----------|-------------|
| `before_agent_callback` | エージェント実行前 | `Content` 返却でスキップ |
| `after_agent_callback` | エージェント実行後 | `Content` 返却で追加応答 |
| `before_model_callback` | LLM 呼び出し前 | `LlmResponse` 返却でスキップ |
| `after_model_callback` | LLM 呼び出し後 | `LlmResponse` 返却で差し替え |
| `before_tool_callback` | ツール実行前 | `dict` 返却でスキップ |
| `after_tool_callback` | ツール実行後 | `dict` 返却で差し替え |

## ストリーミングモード

ADK は3つのストリーミングモードを提供する。

| モード | プロトコル | メソッド | 用途 |
|--------|----------|---------|------|
| `NONE` | HTTP | `runner.run_async()` | テキスト応答（非ストリーミング） |
| `SSE` | HTTP (Server-Sent Events) | `runner.run_async()` | テキスト逐次表示（タイプライター） |
| `BIDI` | WebSocket | `runner.run_live()` | **リアルタイム音声/映像の双方向通信** |

### 音声ストリーミング（BIDI / Live Mode）

Gemini Live API を使用した双方向リアルタイム音声エージェント。

- `runner.run_live()` + `LiveRequestQueue` で音声データを送受信
- 入力音声: PCM 16bit mono 16kHz (`audio/pcm;rate=16000`)
- 出力音声: PCM 16bit mono 24kHz (`audio/pcm;rate=24000`)
- VAD（音声区間検出）はデフォルト有効。Push-to-talk も可能
- 音声トランスクリプション（文字起こし）はデフォルト有効
- マルチエージェント転送、ツール呼び出しも音声セッション中に動作する
- セッション上限: 約10分/接続（`session_resumption` で自動再接続可能）

詳細な実装パターン・コード例は [references/streaming.md](references/streaming.md) を参照。

## デプロイ

Cloud Run（コンテナ）にデプロイする。Agent Engine は使用しない。

- **方法1（推奨）**: ADK 組み込み `get_fast_api_app` を使用 → ADK が FastAPI アプリを自動構成
- **方法2**: カスタム FastAPI で Runner を直接管理 → **fastapi-dev スキルの規約に従う**
- 本番セッションは Cloud SQL（PostgreSQL）に接続（`DATABASE_URL` 環境変数で指定）
- 環境変数: `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`, `GOOGLE_GENAI_USE_VERTEXAI=True`
- Cloud SQL Auth Proxy またはプライベート IP で接続
- **音声ストリーミング**: `get_fast_api_app(web=True)` で `/run_live` WebSocket エンドポイントが自動構成される。カスタム WebSocket は方法2で実装

## リファレンスガイド

作業内容に応じて必要なリファレンスだけを読む。全部読む必要はない。

| やりたいこと | 読むファイル |
|-------------|-------------|
| 環境セットアップ・インストール | [references/setup.md](references/setup.md) |
| エージェント定義・ワークフロー・カスタムAgent | [references/agent-patterns.md](references/agent-patterns.md) |
| ツール定義・AgentTool・MCP連携 | [references/tools.md](references/tools.md) |
| セッション管理・PostgreSQL設定 | [references/session.md](references/session.md) |
| コールバック実装 | [references/callbacks.md](references/callbacks.md) |
| App・Runner・RunConfig | [references/runner.md](references/runner.md) |
| Cloud Runデプロイ・マルチエージェント設計 | [references/deployment.md](references/deployment.md) |
| 音声ストリーミング（Live Mode / BIDI） | [references/streaming.md](references/streaming.md) |
| 命名規則・コーディング規約 | [conventions.md](conventions.md) |

**複数の作業を同時に行う場合**（例: エージェント定義 + デプロイ）は、該当する複数のリファレンスを読む。
