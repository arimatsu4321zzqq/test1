# Google ADK Python 音声ストリーミング リファレンス

## 目次

- [アーキテクチャ概要](#アーキテクチャ概要)
- [音声フォーマット仕様](#音声フォーマット仕様)
- [LiveRequestQueue](#liverequestqueue)
- [RunConfig（ストリーミング設定）](#runconfigストリーミング設定)
- [音声エージェントの定義](#音声エージェントの定義)
- [run_live() による実行](#run_live-による実行)
- [イベント処理](#イベント処理)
- [音声設定（ボイス・VAD・トランスクリプション）](#音声設定ボイスvadトランスクリプション)
- [WebSocket サーバー実装（カスタム FastAPI）](#websocket-サーバー実装カスタム-fastapi)
- [ADK 組み込み WebSocket（get_fast_api_app）](#adk-組み込み-websocketget_fast_api_app)
- [ツール呼び出し（Live Mode）](#ツール呼び出しlive-mode)
- [マルチエージェント（Live Mode）](#マルチエージェントlive-mode)
- [セッション再接続と長時間会話](#セッション再接続と長時間会話)
- [Cloud Run デプロイ（音声対応）](#cloud-run-デプロイ音声対応)
- [完全な実装例（音声エージェント + WebSocket サーバー）](#完全な実装例音声エージェント--websocket-サーバー)
- [トラブルシューティング（音声固有）](#トラブルシューティング音声固有)

## アーキテクチャ概要

```
クライアント（ブラウザ/アプリ）
    │
    │ WebSocket（双方向）
    │
    ▼
FastAPI WebSocket エンドポイント
    │
    ├── upstream:  WebSocket → LiveRequestQueue → Agent → Gemini Live API
    │
    └── downstream: Gemini Live API → Agent → run_live() → WebSocket → クライアント
```

**データフロー:**

1. クライアントがマイクから音声チャンクを WebSocket で送信
2. サーバーが `LiveRequestQueue.send_realtime()` でキューに投入
3. ADK が Gemini Live API へ音声を転送
4. Gemini がリアルタイムで音声応答を生成
5. `runner.run_live()` が音声イベントを yield
6. サーバーが WebSocket でクライアントへ音声チャンクを返送
7. クライアントがスピーカーで再生

**4つのフェーズ:**

| フェーズ | タイミング | 処理内容 |
|---------|----------|---------|
| 1. アプリ初期化 | 起動時（1回） | Agent, SessionService, Runner の生成 |
| 2. セッション初期化 | 接続ごと | RunConfig, LiveRequestQueue の生成 |
| 3. 双方向ストリーミング | 通信中 | `asyncio.gather()` で upstream/downstream を並行実行 |
| 4. 終了 | 切断時 | `LiveRequestQueue.close()` |

## 音声フォーマット仕様

### 入力音声（クライアント → サーバー）

| 項目 | 値 |
|------|-----|
| フォーマット | PCM (signed 16-bit integer) |
| サンプルレート | 16,000 Hz |
| チャンネル | モノラル |
| MIME タイプ | `audio/pcm;rate=16000` |

### 出力音声（サーバー → クライアント）

| 項目 | 値 |
|------|-----|
| フォーマット | PCM (signed 16-bit integer) |
| サンプルレート | 24,000 Hz |
| チャンネル | モノラル |
| MIME タイプ | `audio/pcm;rate=24000` |

### チャンクサイズの目安

| レイテンシ | 時間幅 | バイト数（16kHz入力） | 用途 |
|-----------|--------|---------------------|------|
| 超低遅延 | 10-20ms | 320-640 bytes | リアルタイム応答重視 |
| バランス（推奨） | 50-100ms | 1,600-3,200 bytes | 一般的な音声エージェント |
| 低オーバーヘッド | 100-200ms | 3,200-6,400 bytes | 帯域節約 |

計算式: `サンプルレート × 秒数 × 2バイト/サンプル = チャンクバイト数`

## LiveRequestQueue

クライアントからの音声/テキスト入力を ADK に渡すキュー。

```python
from google.adk.agents.live_request_queue import LiveRequestQueue, LiveRequest
from google.genai import types

# セッション初期化時に生成（async コンテキスト内で）
live_request_queue = LiveRequestQueue()
```

### メソッド一覧

```python
# 音声/映像チャンクを送信（リアルタイム）
live_request_queue.send_realtime(
    types.Blob(mime_type="audio/pcm;rate=16000", data=audio_bytes)
)

# テキストメッセージを送信（ターンベース）
live_request_queue.send_content(
    types.Content(parts=[types.Part(text="こんにちは")])
)

# 手動 VAD: 発話開始を通知
live_request_queue.send_activity_start()

# 手動 VAD: 発話終了を通知
live_request_queue.send_activity_end()

# セッション終了を通知
live_request_queue.close()

# 低レベル API: LiveRequest を直接送信
live_request_queue.send(LiveRequest(blob=audio_blob))
```

**LiveRequest のフィールド:**

```python
class LiveRequest(BaseModel):
    content: types.Content | None = None     # テキスト入力
    blob: types.Blob | None = None           # 音声/映像チャンク
    activity_start: types.ActivityStart | None = None  # 手動 VAD 開始
    activity_end: types.ActivityEnd | None = None      # 手動 VAD 終了
    close: bool = False                      # セッション終了
```

**注意点:**
- すべての `send_*` メソッドは同期的（`put_nowait`）。async でなくても呼べる
- キューは FIFO・アンバウンド（上限なし）
- 処理優先順位: `activity_start > activity_end > blob > content`

## RunConfig（ストリーミング設定）

```python
from google.adk.agents.run_config import RunConfig, StreamingMode
from google.genai import types

run_config = RunConfig(
    # --- ストリーミングモード ---
    streaming_mode=StreamingMode.BIDI,

    # --- 応答モダリティ ---
    # ["AUDIO"]: 音声応答（デフォルト、run_live 時）
    # ["TEXT"]: テキスト応答（音声入力 → テキスト出力）
    response_modalities=["AUDIO"],

    # --- 音声設定 ---
    speech_config=types.SpeechConfig(
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(
                voice_name="Puck"  # 使用する音声
            )
        ),
        language_code="ja-JP",  # 言語
    ),

    # --- トランスクリプション（文字起こし）---
    # デフォルトで入出力とも有効
    input_audio_transcription=types.AudioTranscriptionConfig(),
    output_audio_transcription=types.AudioTranscriptionConfig(),
    # 無効化する場合: None を設定
    # input_audio_transcription=None,
    # output_audio_transcription=None,

    # --- VAD（音声区間検出）---
    # デフォルト有効。手動制御する場合は下記で無効化
    # speech_config=types.SpeechConfig(
    #     voice_activity_detection_config=types.VoiceActivityDetectionConfig(
    #         mode=types.VoiceActivityDetectionConfig.VadMode.OFF
    #     )
    # ),

    # --- セッション再接続（長時間会話用）---
    session_resumption=types.SessionResumptionConfig(),

    # --- コンテキストウィンドウ圧縮（長時間会話用）---
    context_window_compression=types.ContextWindowCompressionConfig(
        trigger_tokens=100_000,
        sliding_window=types.SlidingWindow(target_tokens=80_000),
    ),

    # --- 音声データ永続化 ---
    save_live_blob=False,  # True で音声データをアーティファクトに保存

    # --- ツール実行スレッドプール ---
    # tool_thread_pool_config=ToolThreadPoolConfig(max_workers=8),

    # --- その他 ---
    # max_llm_calls は BIDI モードでは適用されない
    # enable_affective_dialog=True,  # 感情対話（Native Audio モデル専用）
    # proactivity=types.ProactivityConfig(),  # プロアクティブ応答
)
```

### StreamingMode の違い

| 項目 | `NONE` | `SSE` | `BIDI` |
|------|--------|-------|--------|
| プロトコル | HTTP | HTTP (SSE) | WebSocket |
| 方向 | 単方向 | サーバー→クライアント | 双方向 |
| メソッド | `run_async()` | `run_async()` | `run_live()` |
| 音声 | 不可 | 不可 | 可 |
| 映像 | 不可 | 不可 | 可 |
| 割り込み | 不可 | 不可 | 可（ユーザーが発話で中断） |
| 接続 | リクエスト単位 | リクエスト単位 | 持続的 |
| `max_llm_calls` | 適用 | 適用 | **非適用** |

## 音声エージェントの定義

音声エージェントの定義自体は通常のエージェントと同じ。音声固有の設定は `RunConfig` で行う。

```python
from google.adk import Agent, Context


def get_weather(city: str) -> dict:
    """指定した都市の天気を取得する。

    Args:
        city: 都市名（例: 東京, 大阪）

    Returns:
        天気情報
    """
    weather_data = {
        "東京": {"weather": "晴れ", "temp": 25},
        "大阪": {"weather": "曇り", "temp": 22},
    }
    return weather_data.get(city, {"weather": "不明", "temp": 0})


def end_conversation(context: Context) -> dict:
    """会話を終了する。ユーザーが「さようなら」等と言ったら呼び出す。"""
    context.actions.escalate = True
    return {"status": "conversation_ended"}


# 音声エージェント定義（通常の Agent と同じ）
voice_agent = Agent(
    name="voice_assistant",
    model="gemini-2.5-flash",
    instruction="""あなたは音声アシスタントです。

## ルール
- 簡潔に応答してください（音声なので長文は避ける）
- 天気を聞かれたら get_weather ツールを使ってください
- ユーザーが会話を終了したがっていたら end_conversation を呼んでください
- 日本語で応答してください
""",
    tools=[get_weather, end_conversation],
)
```

### Gemini モデルでの音声設定（エージェントレベル）

```python
from google.adk.models.google_llm import Gemini
from google.genai import types

# エージェントレベルで音声設定を行う場合（RunConfig より優先される）
custom_llm = Gemini(
    model="gemini-2.5-flash",
    speech_config=types.SpeechConfig(
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(
                voice_name="Aoede"
            )
        ),
        language_code="ja-JP",
    ),
)

voice_agent = Agent(
    name="voice_assistant",
    model=custom_llm,
    instruction="あなたは音声アシスタントです。",
    tools=[...],
)
```

### 利用可能なボイス

| ボイス名 | 特徴 |
|---------|------|
| Puck | 明るくフレンドリー |
| Charon | 落ち着いた男性的 |
| Kore | 自然な女性的 |
| Fenrir | 力強い |
| Aoede | 柔らかく親しみやすい |
| Leda | 明瞭で丁寧 |
| Orus | 深みのある |
| Zephyr | 軽やかな |

## run_live() による実行

```python
from google.adk import Agent, Runner
from google.adk.agents.live_request_queue import LiveRequestQueue
from google.adk.agents.run_config import RunConfig, StreamingMode
from google.adk.sessions import InMemorySessionService
from google.genai import types

# 初期化
session_service = InMemorySessionService()
runner = Runner(
    agent=voice_agent,
    app_name="voice_app",
    session_service=session_service,
)

# セッション作成
session = await session_service.create_session(
    app_name="voice_app",
    user_id="user_1",
)

# RunConfig 設定
run_config = RunConfig(
    streaming_mode=StreamingMode.BIDI,
    response_modalities=["AUDIO"],
    speech_config=types.SpeechConfig(
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(voice_name="Puck")
        ),
    ),
    input_audio_transcription=types.AudioTranscriptionConfig(),
    output_audio_transcription=types.AudioTranscriptionConfig(),
)

# LiveRequestQueue 作成
live_request_queue = LiveRequestQueue()

# run_live() でストリーミング開始
async for event in runner.run_live(
    user_id="user_1",
    session_id=session.id,
    live_request_queue=live_request_queue,
    run_config=run_config,
):
    # イベント処理（後述）
    process_event(event)
```

### run_live() のシグネチャ

```python
async def run_live(
    self,
    *,
    user_id: str,
    session_id: str,
    live_request_queue: LiveRequestQueue,
    run_config: RunConfig | None = None,
) -> AsyncGenerator[Event, None]:
```

**注意点:**
- `response_modalities` 未設定時は自動で `["AUDIO"]` が設定される
- マルチエージェント（`sub_agents` あり）の場合、トランスクリプションは設定に関わらず自動有効化される
- `max_llm_calls` は BIDI モードでは適用されない

## イベント処理

`run_live()` が yield するイベントの種類と処理方法。

```python
async for event in runner.run_live(...):
    # --- 音声データ（クライアントへ転送して再生）---
    if event.content and event.content.parts:
        for part in event.content.parts:
            # inline_data: 生の音声バイト（PCM 24kHz）
            if part.inline_data and part.inline_data.mime_type.startswith("audio/"):
                audio_bytes = part.inline_data.data
                await websocket.send_bytes(audio_bytes)

            # テキスト応答（response_modalities=["TEXT"] の場合）
            if part.text:
                await websocket.send_json({"type": "text", "text": part.text})

    # --- トランスクリプション（文字起こし）---
    if event.input_transcription:
        # ユーザーの発話テキスト
        text = event.input_transcription.text
        is_final = event.input_transcription.finished
        await websocket.send_json({
            "type": "input_transcription",
            "text": text,
            "finished": is_final,
        })

    if event.output_transcription:
        # エージェントの応答テキスト
        text = event.output_transcription.text
        is_final = event.output_transcription.finished
        await websocket.send_json({
            "type": "output_transcription",
            "text": text,
            "finished": is_final,
        })

    # --- ターン完了 ---
    if event.turn_complete:
        await websocket.send_json({"type": "turn_complete"})

    # --- ユーザー割り込み ---
    if event.interrupted:
        await websocket.send_json({"type": "interrupted"})
```

### イベント永続化ルール（Live Mode）

| イベント種別 | セッションに保存 | 備考 |
|------------|---------------|------|
| 音声（inline_data） | **保存しない** | 生の音声バイト。帯域が大きい |
| 音声（file_data） | `save_live_blob=True` 時のみ | アーティファクト参照 |
| テキスト（非 partial） | する | |
| トランスクリプション（非 partial） | する | partial=True は保存しない |
| ファンクションコール | する | |
| ファンクションレスポンス | する | |
| 使用量メタデータ | する | トークン数等 |

## 音声設定（ボイス・VAD・トランスクリプション）

### ボイス設定

```python
# RunConfig で設定（セッションレベル）
run_config = RunConfig(
    response_modalities=["AUDIO"],
    speech_config=types.SpeechConfig(
        voice_config=types.VoiceConfig(
            prebuilt_voice_config=types.PrebuiltVoiceConfig(
                voice_name="Puck"
            )
        ),
        language_code="ja-JP",
    ),
)
```

### VAD（音声区間検出）の制御

```python
# デフォルト: VAD 有効（自動で発話を検出）
# → クライアントは音声を連続送信するだけでよい

# VAD を無効化（Push-to-talk モード）
run_config = RunConfig(
    response_modalities=["AUDIO"],
    speech_config=types.SpeechConfig(
        voice_activity_detection_config=types.VoiceActivityDetectionConfig(
            mode=types.VoiceActivityDetectionConfig.VadMode.OFF
        )
    ),
)

# Push-to-talk 時のクライアント側制御
live_request_queue.send_activity_start()   # ボタン押下
# ... 音声チャンクを send_realtime() で送信 ...
live_request_queue.send_activity_end()     # ボタン離す
```

### トランスクリプション設定

```python
# デフォルト: 入出力とも有効
run_config = RunConfig(response_modalities=["AUDIO"])

# 入力のみ有効
run_config = RunConfig(
    response_modalities=["AUDIO"],
    input_audio_transcription=types.AudioTranscriptionConfig(),
    output_audio_transcription=None,
)

# 両方無効
run_config = RunConfig(
    response_modalities=["AUDIO"],
    input_audio_transcription=None,
    output_audio_transcription=None,
)
```

**マルチエージェント時の注意**: `sub_agents` を持つエージェントでは、エージェント間の転送コンテキスト維持のため、設定に関わらずトランスクリプションが自動的に有効化される。

## WebSocket サーバー実装（カスタム FastAPI）

```python
import asyncio
import base64
import json
import logging

from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from google.adk import Agent, Runner
from google.adk.agents.live_request_queue import LiveRequestQueue
from google.adk.agents.run_config import RunConfig, StreamingMode
from google.adk.sessions import InMemorySessionService
from google.genai import types

from agents.root_agent import voice_agent
from session import get_session_service

logger = logging.getLogger(__name__)

app = FastAPI()
session_service = get_session_service()
runner = Runner(
    agent=voice_agent,
    app_name="voice_app",
    session_service=session_service,
)


@app.websocket("/ws/{user_id}/{session_id}")
async def websocket_endpoint(
    websocket: WebSocket,
    user_id: str,
    session_id: str,
):
    await websocket.accept()

    # RunConfig 設定
    run_config = RunConfig(
        streaming_mode=StreamingMode.BIDI,
        response_modalities=["AUDIO"],
        input_audio_transcription=types.AudioTranscriptionConfig(),
        output_audio_transcription=types.AudioTranscriptionConfig(),
        session_resumption=types.SessionResumptionConfig(),
    )

    live_request_queue = LiveRequestQueue()

    async def upstream_task():
        """クライアント → ADK: 音声/テキストを受信してキューに投入。"""
        try:
            while True:
                message = await websocket.receive()

                # バイナリ: 生の音声データ（PCM 16kHz）
                if "bytes" in message:
                    audio_blob = types.Blob(
                        mime_type="audio/pcm;rate=16000",
                        data=message["bytes"],
                    )
                    live_request_queue.send_realtime(audio_blob)

                # テキスト: JSON メッセージ
                elif "text" in message:
                    data = json.loads(message["text"])
                    msg_type = data.get("type")

                    if msg_type == "text":
                        content = types.Content(
                            parts=[types.Part(text=data["text"])]
                        )
                        live_request_queue.send_content(content)

                    elif msg_type == "image":
                        image_blob = types.Blob(
                            mime_type=data.get("mimeType", "image/jpeg"),
                            data=base64.b64decode(data["data"]),
                        )
                        live_request_queue.send_realtime(image_blob)

                    elif msg_type == "activity_start":
                        live_request_queue.send_activity_start()

                    elif msg_type == "activity_end":
                        live_request_queue.send_activity_end()

        except WebSocketDisconnect:
            logger.info(f"Client disconnected: {user_id}/{session_id}")

    async def downstream_task():
        """ADK → クライアント: エージェントの応答を WebSocket で送信。"""
        try:
            async for event in runner.run_live(
                user_id=user_id,
                session_id=session_id,
                live_request_queue=live_request_queue,
                run_config=run_config,
            ):
                # 音声データはバイナリで送信
                if event.content and event.content.parts:
                    for part in event.content.parts:
                        if (
                            part.inline_data
                            and part.inline_data.mime_type
                            and part.inline_data.mime_type.startswith("audio/")
                        ):
                            await websocket.send_bytes(part.inline_data.data)
                            continue

                # その他のイベントは JSON で送信
                event_data = {}

                if event.content and event.content.parts:
                    for part in event.content.parts:
                        if part.text:
                            event_data = {"type": "text", "text": part.text}

                if event.input_transcription:
                    event_data = {
                        "type": "input_transcription",
                        "text": event.input_transcription.text or "",
                        "finished": event.input_transcription.finished or False,
                    }

                if event.output_transcription:
                    event_data = {
                        "type": "output_transcription",
                        "text": event.output_transcription.text or "",
                        "finished": event.output_transcription.finished or False,
                    }

                if event.turn_complete:
                    event_data = {"type": "turn_complete"}

                if event.interrupted:
                    event_data = {"type": "interrupted"}

                if event_data:
                    await websocket.send_json(event_data)

        except WebSocketDisconnect:
            pass

    try:
        await asyncio.gather(upstream_task(), downstream_task())
    except WebSocketDisconnect:
        pass
    finally:
        live_request_queue.close()
        logger.info(f"Session closed: {user_id}/{session_id}")
```

## ADK 組み込み WebSocket（get_fast_api_app）

`get_fast_api_app(web=True)` を使うと `/run_live` WebSocket エンドポイントが自動構成される。

```python
import os
import uvicorn
from google.adk.cli.fast_api import get_fast_api_app

app = get_fast_api_app(
    agents_dir=os.path.dirname(os.path.abspath(__file__)),
    session_service_uri=os.environ.get("DATABASE_URL", ""),
    allow_origins=["*"],
    web=True,  # /run_live WebSocket エンドポイントを有効化
)

if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

### 組み込み WebSocket エンドポイント

```
ws://<host>:<port>/run_live?app_name=X&user_id=Y&session_id=Z&modalities=AUDIO
```

**クエリパラメータ:**

| パラメータ | 必須 | デフォルト | 説明 |
|-----------|------|-----------|------|
| `app_name` | Yes | — | エージェントアプリ名 |
| `user_id` | Yes | — | ユーザーID |
| `session_id` | Yes | — | セッションID |
| `modalities` | No | `["AUDIO"]` | 応答モダリティ |
| `enable_affective_dialog` | No | — | 感情対話の有効化 |
| `enable_session_resumption` | No | — | セッション再接続 |

**メッセージ形式（クライアント → サーバー）:**

```json
// テキスト送信
{"content": {"parts": [{"text": "こんにちは"}]}}

// 音声送信（base64 エンコード）
{"blob": {"mime_type": "audio/pcm;rate=16000", "data": "<base64>"}}

// セッション終了
{"close": true}
```

### ローカル開発（adk web）

```bash
# adk web で起動すると音声対応 UI が表示される
adk web --port 8000

# ブラウザで http://localhost:8000 を開き、マイクアイコンで音声対話開始
```

## ツール呼び出し（Live Mode）

音声セッション中もツールは通常どおり動作する。ADK が自動的にツール実行を処理する。

```python
from google.adk import Agent, Context


def search_restaurant(
    area: str,
    cuisine: str,
    context: Context,
) -> dict:
    """指定エリアのレストランを検索する。

    Args:
        area: エリア名（例: 渋谷, 新宿）
        cuisine: 料理ジャンル（例: 和食, イタリアン）

    Returns:
        レストラン検索結果
    """
    # ツール実行中、クライアントへの音声応答は一時停止する
    # ツール完了後、結果を含めた応答が音声で返される
    return {
        "restaurants": [
            {"name": "レストランA", "rating": 4.5},
            {"name": "レストランB", "rating": 4.2},
        ]
    }


voice_agent = Agent(
    name="restaurant_guide",
    model="gemini-2.5-flash",
    instruction="""あなたはレストランガイドです。
ユーザーがレストランを探していたら search_restaurant を使ってください。
結果は簡潔に音声で伝えてください。""",
    tools=[search_restaurant],
)
```

### ツール実行のスレッドプール

ツール実行がイベントループをブロックしないよう、スレッドプールを設定できる。

```python
from google.adk.agents.run_config import RunConfig, ToolThreadPoolConfig

run_config = RunConfig(
    response_modalities=["AUDIO"],
    tool_thread_pool_config=ToolThreadPoolConfig(max_workers=8),
)
```

## マルチエージェント（Live Mode）

音声セッション中にエージェント間の転送が可能。

```python
from google.adk import Agent

# 一般問い合わせエージェント
general_agent = Agent(
    name="general_agent",
    model="gemini-2.5-flash",
    description="一般的な質問に回答する",
    instruction="一般的な質問に答えてください。技術的な質問は技術エージェントに転送してください。",
)

# 技術サポートエージェント
tech_agent = Agent(
    name="tech_agent",
    model="gemini-2.5-flash",
    description="技術的な質問やトラブルシューティングに対応する",
    instruction="技術的な質問に答えてください。",
    tools=[check_system_status, run_diagnostic],
)

# ルートエージェント（音声対話の入口）
root_agent = Agent(
    name="support_agent",
    model="gemini-2.5-flash",
    instruction="あなたはサポート窓口です。問い合わせ内容に応じて適切なエージェントに引き継いでください。",
    sub_agents=[general_agent, tech_agent],
)

# run_live() で root_agent を使用
# → 音声会話中に LLM が sub_agents の description を見て自動転送
# → トランスクリプションが自動有効化され、転送先でも会話コンテキストが維持される
```

## セッション再接続と長時間会話

Gemini Live API のセッションは約10分で切断される。長時間会話には以下の対策を使う。

### セッション再接続（Session Resumption）

```python
run_config = RunConfig(
    response_modalities=["AUDIO"],
    session_resumption=types.SessionResumptionConfig(),
)

# ADK が自動的に再接続を処理する
# クライアント側は WebSocket の再接続ロジックを実装する
```

### コンテキストウィンドウ圧縮

```python
run_config = RunConfig(
    response_modalities=["AUDIO"],
    context_window_compression=types.ContextWindowCompressionConfig(
        trigger_tokens=100_000,
        sliding_window=types.SlidingWindow(target_tokens=80_000),
    ),
)
```

### クライアント側の再接続パターン

```javascript
// ブラウザ側の再接続ロジック（参考）
class AudioWebSocket {
    constructor(url) {
        this.url = url;
        this.maxRetries = 5;
        this.retryCount = 0;
        this.connect();
    }

    connect() {
        this.ws = new WebSocket(this.url);
        this.ws.binaryType = "arraybuffer";

        this.ws.onopen = () => {
            this.retryCount = 0;
            this.startAudioStream();
        };

        this.ws.onclose = (event) => {
            if (this.retryCount < this.maxRetries) {
                this.retryCount++;
                setTimeout(() => this.connect(), 1000 * this.retryCount);
            }
        };

        this.ws.onmessage = (event) => {
            if (event.data instanceof ArrayBuffer) {
                this.playAudio(event.data);  // PCM 24kHz
            } else {
                const data = JSON.parse(event.data);
                this.handleEvent(data);
            }
        };
    }
}
```

## Cloud Run デプロイ（音声対応）

### Dockerfile（WebSocket 対応）

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

RUN adduser --disabled-password --gecos "" appuser \
    && chown -R appuser:appuser /app
COPY --chown=appuser:appuser . .
USER appuser

# Cloud Run は HTTP/2 と WebSocket をサポート
CMD ["sh", "-c", "uvicorn main:app --host 0.0.0.0 --port ${PORT:-8080}"]
```

### requirements.txt

```
google-adk
asyncpg
uvicorn[standard]
websockets
```

### デプロイ

```bash
gcloud run deploy voice-agent-service \
    --source . \
    --region us-central1 \
    --project my-project \
    --allow-unauthenticated \
    --session-affinity \
    --timeout=600 \
    --set-env-vars="\
GOOGLE_CLOUD_PROJECT=my-project,\
GOOGLE_CLOUD_LOCATION=us-central1,\
GOOGLE_GENAI_USE_VERTEXAI=True,\
DATABASE_URL=postgresql+asyncpg://user:pass@10.0.0.1:5432/agentdb"
```

**Cloud Run 音声デプロイのポイント:**

| 設定 | 値 | 理由 |
|------|-----|------|
| `--session-affinity` | 有効 | WebSocket 接続を同一インスタンスに維持 |
| `--timeout` | `600`（秒） | 音声セッションの長さに対応 |
| `--allow-unauthenticated` | 必要に応じて | クライアントからの直接接続用 |
| `--min-instances` | `1` 以上推奨 | コールドスタート回避 |

## 完全な実装例（音声エージェント + WebSocket サーバー）

### プロジェクト構成

```
voice-agent/
├── agents/
│   ├── __init__.py
│   └── root_agent.py
├── tools/
│   ├── __init__.py
│   └── assistant_tools.py
├── session.py
├── main.py
├── Dockerfile
└── requirements.txt
```

### agents/root_agent.py

```python
from google.adk import Agent
from tools.assistant_tools import get_weather, get_time, end_conversation

root_agent = Agent(
    name="voice_assistant",
    model="gemini-2.5-flash",
    instruction="""あなたは日本語の音声アシスタントです。

## ルール
- 簡潔に応答してください（1-2文程度）
- 天気を聞かれたら get_weather を使ってください
- 時刻を聞かれたら get_time を使ってください
- 「さようなら」「終了」と言われたら end_conversation を呼んでください
""",
    tools=[get_weather, get_time, end_conversation],
)
```

### tools/assistant_tools.py

```python
from datetime import datetime

from google.adk import Context


def get_weather(city: str) -> dict:
    """指定した都市の天気を取得する。

    Args:
        city: 都市名（例: 東京, 大阪, 福岡）

    Returns:
        天気情報
    """
    data = {
        "東京": {"weather": "晴れ", "temp": 25, "humidity": 45},
        "大阪": {"weather": "曇り", "temp": 22, "humidity": 60},
        "福岡": {"weather": "雨", "temp": 18, "humidity": 80},
    }
    return data.get(city, {"weather": "不明", "temp": 0, "humidity": 0})


def get_time(timezone: str = "Asia/Tokyo") -> str:
    """現在時刻を取得する。

    Args:
        timezone: タイムゾーン（デフォルト: Asia/Tokyo）

    Returns:
        現在時刻の文字列
    """
    return datetime.now().strftime("%Y年%m月%d日 %H時%M分")


def end_conversation(context: Context) -> dict:
    """会話を終了する。ユーザーが終了を希望した場合に呼び出す。"""
    context.actions.escalate = True
    return {"status": "ended"}
```

### session.py

```python
import os
from functools import lru_cache

from google.adk.sessions import DatabaseSessionService, InMemorySessionService


@lru_cache(maxsize=1)
def get_session_service():
    db_url = os.environ.get("DATABASE_URL")
    if db_url:
        return DatabaseSessionService(db_url=db_url)
    return InMemorySessionService()
```

### main.py

```python
import asyncio
import json
import logging
import os

import uvicorn
from fastapi import FastAPI, WebSocket, WebSocketDisconnect
from fastapi.middleware.cors import CORSMiddleware
from google.adk import Runner
from google.adk.agents.live_request_queue import LiveRequestQueue
from google.adk.agents.run_config import RunConfig, StreamingMode
from google.genai import types

from agents.root_agent import root_agent
from session import get_session_service

logger = logging.getLogger(__name__)

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

session_service = get_session_service()
runner = Runner(
    agent=root_agent,
    app_name="voice_app",
    session_service=session_service,
)


@app.post("/sessions")
async def create_session(user_id: str):
    session = await session_service.create_session(
        app_name="voice_app",
        user_id=user_id,
    )
    return {"session_id": session.id}


@app.websocket("/ws/{user_id}/{session_id}")
async def websocket_endpoint(
    websocket: WebSocket,
    user_id: str,
    session_id: str,
):
    await websocket.accept()
    logger.info(f"WebSocket connected: {user_id}/{session_id}")

    run_config = RunConfig(
        streaming_mode=StreamingMode.BIDI,
        response_modalities=["AUDIO"],
        speech_config=types.SpeechConfig(
            voice_config=types.VoiceConfig(
                prebuilt_voice_config=types.PrebuiltVoiceConfig(
                    voice_name="Puck"
                )
            ),
            language_code="ja-JP",
        ),
        input_audio_transcription=types.AudioTranscriptionConfig(),
        output_audio_transcription=types.AudioTranscriptionConfig(),
        session_resumption=types.SessionResumptionConfig(),
    )

    live_request_queue = LiveRequestQueue()

    async def upstream():
        try:
            while True:
                message = await websocket.receive()
                if "bytes" in message:
                    live_request_queue.send_realtime(
                        types.Blob(
                            mime_type="audio/pcm;rate=16000",
                            data=message["bytes"],
                        )
                    )
                elif "text" in message:
                    data = json.loads(message["text"])
                    if data.get("type") == "text":
                        live_request_queue.send_content(
                            types.Content(
                                parts=[types.Part(text=data["text"])]
                            )
                        )
        except WebSocketDisconnect:
            pass

    async def downstream():
        try:
            async for event in runner.run_live(
                user_id=user_id,
                session_id=session_id,
                live_request_queue=live_request_queue,
                run_config=run_config,
            ):
                if event.content and event.content.parts:
                    for part in event.content.parts:
                        if (
                            part.inline_data
                            and part.inline_data.mime_type
                            and part.inline_data.mime_type.startswith("audio/")
                        ):
                            await websocket.send_bytes(part.inline_data.data)
                        elif part.text:
                            await websocket.send_json(
                                {"type": "text", "text": part.text}
                            )

                if event.input_transcription:
                    await websocket.send_json({
                        "type": "input_transcription",
                        "text": event.input_transcription.text or "",
                        "finished": event.input_transcription.finished or False,
                    })

                if event.output_transcription:
                    await websocket.send_json({
                        "type": "output_transcription",
                        "text": event.output_transcription.text or "",
                        "finished": event.output_transcription.finished or False,
                    })

                if event.turn_complete:
                    await websocket.send_json({"type": "turn_complete"})

                if event.interrupted:
                    await websocket.send_json({"type": "interrupted"})

        except WebSocketDisconnect:
            pass

    try:
        await asyncio.gather(upstream(), downstream())
    except WebSocketDisconnect:
        pass
    finally:
        live_request_queue.close()
        logger.info(f"Session closed: {user_id}/{session_id}")


if __name__ == "__main__":
    uvicorn.run(app, host="0.0.0.0", port=int(os.environ.get("PORT", 8080)))
```

## トラブルシューティング（音声固有）

| 問題 | 原因 | 解決策 |
|------|------|--------|
| 音声が再生されない | 出力サンプルレートの不一致 | クライアントで 24kHz PCM として再生する |
| エージェントが応答しない | VAD が発話を検出できていない | チャンクサイズを確認（推奨 1600-3200 bytes）。または手動 VAD に切り替え |
| 音声が途切れる | チャンクが大きすぎる | 50-100ms 単位に分割して送信 |
| `run_live()` がすぐ終了する | `LiveRequestQueue` が close された | close() を呼ぶタイミングを確認 |
| トランスクリプションが表示されない | 無効化されている | `input_audio_transcription=types.AudioTranscriptionConfig()` を設定 |
| マルチエージェント転送後に音声が止まる | トランスクリプション未設定 | `sub_agents` 使用時は ADK が自動有効化するが、モデル側の対応を確認 |
| セッションが10分で切断される | Gemini Live API のセッション上限 | `session_resumption=types.SessionResumptionConfig()` を設定 |
| Cloud Run で WebSocket が切れる | タイムアウト設定不足 | `--timeout=600 --session-affinity` を設定 |
| `response_modalities` エラー | Native Audio モデルで TEXT 指定 | Native Audio モデルは `["AUDIO"]` のみ対応 |
| 音声入力+テキスト出力したい | Half-Cascade モデルが必要 | `response_modalities=["TEXT"]` を設定（モデルが対応している必要あり） |
| 同時接続数オーバー | API クォータ制限 | Gemini: 最大50-1000、Vertex AI: 最大1000。クォータ引き上げを申請 |
