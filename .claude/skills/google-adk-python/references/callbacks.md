# コールバック詳細

エージェント・モデル・ツール各レベルのコールバック実装パターン。

## Contents

- [エージェントレベル](#エージェントレベル) — before/after_agent_callback
- [モデルレベル](#モデルレベル) — before/after_model_callback（PII ガード等）
- [ツールレベル](#ツールレベル) — before/after_tool_callback（監査・計測）
- [エラーコールバック](#エラーコールバック) — on_model_error / on_tool_error

## エージェントレベル

```python
from google.adk import Context
from google.genai import types
import logging

logger = logging.getLogger(__name__)


def log_agent_start(context: Context) -> types.Content | None:
    """エージェント実行前のログ記録。"""
    logger.info(
        f"Agent starting: {context.agent_name}, "
        f"session: {context.session.id}"
    )
    # None を返すと通常実行
    # Content を返すとエージェント実行をスキップ
    return None


def log_agent_end(context: Context) -> types.Content | None:
    """エージェント実行後のログ記録。"""
    logger.info(f"Agent completed: {context.agent_name}")
    return None


agent = Agent(
    name="my_agent",
    before_agent_callback=log_agent_start,
    after_agent_callback=log_agent_end,
)
```

## モデルレベル

```python
from google.adk import Context
from google.adk.models import LlmRequest, LlmResponse
import logging

logger = logging.getLogger(__name__)


def guard_pii(context: Context, llm_request: LlmRequest) -> LlmResponse | None:
    """PII を含むリクエストをブロックする。"""
    for content in llm_request.contents or []:
        for part in content.parts or []:
            if hasattr(part, "text") and "社会保障番号" in (part.text or ""):
                return LlmResponse(
                    content=types.Content(
                        role="model",
                        parts=[types.Part(text="個人情報を含むリクエストは処理できません。")],
                    )
                )
    return None  # 通常の LLM 呼び出しを続行


def log_model_response(
    context: Context, llm_response: LlmResponse
) -> LlmResponse | None:
    """LLM レスポンスをログに記録。"""
    if llm_response.content:
        for part in llm_response.content.parts or []:
            if hasattr(part, "text"):
                logger.info(f"Model response: {part.text[:100]}...")
    return None  # レスポンスをそのまま通過


agent = Agent(
    name="guarded_agent",
    before_model_callback=guard_pii,
    after_model_callback=log_model_response,
)
```

## ツールレベル

```python
from google.adk import Context
from google.adk.tools import BaseTool
import time
import logging

logger = logging.getLogger(__name__)


def audit_tool_call(
    tool: BaseTool, args: dict, context: Context
) -> dict | None:
    """ツール呼び出しを監査ログに記録。"""
    logger.info(
        f"Tool call: {tool.name}, args: {args}, "
        f"user: {context.session.user_id}"
    )
    context.state["temp:tool_start_time"] = time.time()
    return None  # ツールを通常実行


def measure_tool_duration(
    tool: BaseTool, args: dict, context: Context, tool_response: dict
) -> dict | None:
    """ツール実行時間を計測。"""
    start = context.state.get("temp:tool_start_time", 0)
    duration = time.time() - start
    logger.info(f"Tool {tool.name} completed in {duration:.2f}s")
    return None  # レスポンスをそのまま通過


agent = Agent(
    name="audited_agent",
    before_tool_callback=audit_tool_call,
    after_tool_callback=measure_tool_duration,
)
```

## エラーコールバック

```python
from google.adk import Context
from google.adk.models import LlmRequest, LlmResponse
from google.adk.tools import BaseTool
import logging

logger = logging.getLogger(__name__)


def handle_model_error(
    context: Context, llm_request: LlmRequest, error: Exception
) -> LlmResponse | None:
    """LLM エラーのフォールバック。"""
    logger.error(f"LLM error: {error}")
    # None: デフォルトのエラー処理
    # LlmResponse: エラーを置換（フォールバック応答）
    return None


def handle_tool_error(
    tool: BaseTool, args: dict, context: Context, error: Exception
) -> dict | None:
    """ツールエラーのフォールバック。"""
    logger.error(f"Tool {tool.name} error: {error}")
    return {"error": str(error), "tool": tool.name}


agent = Agent(
    name="resilient_agent",
    on_model_error_callback=handle_model_error,
    on_tool_error_callback=handle_tool_error,
)
```
