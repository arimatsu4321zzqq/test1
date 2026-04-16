# ツール定義パターン

ツール関数、AgentTool、新ツール（v1.26+）の実装パターン。

## Contents

- [基本的なツール（Context 付き）](#基本的なツールcontext-付き)
- [非同期ツール](#非同期ツール)
- [状態を更新するツール](#状態を更新するツール)
- [確認フロー付きツール](#確認フロー付きツール)
- [エージェントへの引き継ぎツール](#エージェントへの引き継ぎツール)
- [アーティファクト（ファイル）操作ツール](#アーティファクトファイル操作ツール)
- [AgentTool（エージェントをツールとして使用）](#agenttoolエージェントをツールとして使用)
- [LongRunningFunctionTool（長時間実行）](#longrunningfunctiontool長時間実行)
- [MCPToolset（MCP サーバー連携）](#mcptoolsetmcp-サーバー連携)
- [ExampleTool（Few-shot）](#exampletool-few-shot)

## 基本的なツール（Context 付き）

```python
from google.adk import Context


def get_customer_info(customer_id: str, context: Context) -> dict:
    """顧客情報を取得する。

    Args:
        customer_id: 顧客ID（例: CUST-001）

    Returns:
        顧客の基本情報
    """
    # context は型アノテーションで自動検出され、LLM の引数リストには含まれない
    # state から補助情報を取得
    app_region = context.state.get("app:region", "jp")

    # 実装
    return {
        "id": customer_id,
        "name": "田中太郎",
        "region": app_region,
    }
```

## 非同期ツール

```python
import httpx
from google.adk import Context


async def fetch_external_data(endpoint: str, context: Context) -> dict:
    """外部APIからデータを取得する。

    Args:
        endpoint: APIエンドポイントパス（例: /api/v1/products）

    Returns:
        API レスポンスデータ
    """
    base_url = context.state.get("app:api_base_url", "https://api.example.com")
    async with httpx.AsyncClient() as client:
        try:
            response = await client.get(f"{base_url}{endpoint}", timeout=30)
            response.raise_for_status()
            return {"success": True, "data": response.json()}
        except httpx.HTTPStatusError as e:
            return {"success": False, "error": f"HTTP {e.response.status_code}"}
        except httpx.RequestError as e:
            return {"success": False, "error": str(e)}
```

## 状態を更新するツール

```python
from google.adk import Context


def add_to_cart(product_id: str, quantity: int, context: Context) -> dict:
    """商品をカートに追加する。

    Args:
        product_id: 商品ID
        quantity: 数量（1以上）

    Returns:
        カートの更新結果
    """
    # 現在のカートを取得（セッションスコープ）
    cart = context.state.get("cart_items", [])

    # カートに追加（state は不変操作で更新する）
    new_item = {"product_id": product_id, "quantity": quantity}
    context.state["cart_items"] = cart + [new_item]

    # ユーザースコープの統計も更新
    total = context.state.get("user:total_items_added", 0)
    context.state["user:total_items_added"] = total + quantity

    return {
        "added": new_item,
        "cart_size": len(cart) + 1,
    }
```

## 確認フロー付きツール

```python
from google.adk import Context
from google.adk.tools import FunctionTool


def delete_account(user_id: str, context: Context) -> dict:
    """ユーザーアカウントを削除する（確認必須）。

    Args:
        user_id: 削除対象のユーザーID
    """
    # 実際の削除処理
    return {"deleted": True, "user_id": user_id}


# require_confirmation=True でユーザー確認を要求
delete_tool = FunctionTool(
    func=delete_account,
    require_confirmation=True,
)
```

## エージェントへの引き継ぎツール

```python
from google.adk import Context


def escalate_to_human(reason: str, context: Context) -> dict:
    """対応を人間のオペレーターに引き継ぐ。

    Args:
        reason: 引き継ぎ理由
    """
    context.state["escalation_reason"] = reason
    context.actions.escalate = True
    return {"status": "escalated", "reason": reason}


def transfer_to_specialist(department: str, context: Context) -> dict:
    """専門エージェントに転送する。

    Args:
        department: 転送先部門名（billing, technical, shipping のいずれか）
    """
    agent_map = {
        "billing": "billing_agent",
        "technical": "technical_agent",
        "shipping": "shipping_agent",
    }
    target = agent_map.get(department)
    if target:
        context.actions.transfer_to_agent = target
        return {"transferred_to": target}
    return {"error": f"Unknown department: {department}"}
```

## アーティファクト（ファイル）操作ツール

```python
from google.adk import Context
from google.genai import types


async def save_report(title: str, content: str, context: Context) -> dict:
    """レポートをアーティファクトとして保存する。

    Args:
        title: レポートタイトル
        content: レポート本文
    """
    artifact = types.Part.from_text(text=content)
    version = await context.save_artifact(
        filename=f"{title}.md",
        artifact=artifact,
    )
    return {"saved": True, "filename": f"{title}.md", "version": version}


async def load_report(filename: str, context: Context) -> dict:
    """保存済みレポートを読み込む。

    Args:
        filename: ファイル名（例: report.md）
    """
    artifact = await context.load_artifact(filename=filename)
    if artifact and hasattr(artifact, "text"):
        return {"content": artifact.text}
    return {"error": f"File not found: {filename}"}
```

## AgentTool（エージェントをツールとして使用）

```python
from google.adk import Agent
from google.adk.tools.agent_tool import AgentTool

# ツールとして使われるサブエージェント
data_analyst = Agent(
    name="data_analyst",
    model="gemini-2.5-flash",
    instruction="与えられたデータを分析し、洞察を提供してください。",
    output_key="analysis_result",
)

report_generator = Agent(
    name="report_generator",
    model="gemini-2.5-flash",
    instruction="分析結果をフォーマットされたレポートに変換してください。",
    output_key="report",
)

# AgentTool でラップして親エージェントに渡す
coordinator = Agent(
    name="coordinator",
    model="gemini-2.5-flash",
    instruction="""あなたはデータ分析コーディネーターです。
ユーザーのリクエストに応じて:
1. data_analyst でデータを分析
2. report_generator でレポートを生成
してください。""",
    tools=[
        AgentTool(agent=data_analyst),
        AgentTool(agent=report_generator),
    ],
)
```

**AgentTool の特徴:**
- LLM が必要と判断したときに呼び出す（自動ルーティングとの違い）
- ラップされたエージェントは独立した `InMemorySessionService` で実行される
- state delta は親セッションに反映される
- 同一エージェントインスタンスを複数の親に追加すると `ValueError`

**`skip_summarization` オプション:**

```python
# skip_summarization=True: サブエージェントの生出力をそのまま返す
# skip_summarization=False（デフォルト）: 親の LLM が結果を要約する
tool = AgentTool(agent=sub_agent, skip_summarization=True)
```

## LongRunningFunctionTool（長時間実行）

```python
from google.adk.tools import LongRunningFunctionTool


async def process_large_dataset(dataset_id: str) -> dict:
    """大規模データセットを処理する（数分かかる場合がある）。

    Args:
        dataset_id: データセットID
    """
    # 長時間処理...
    return {"status": "completed", "records": 10000}


# 中断・再開可能なツールとしてラップ
long_tool = LongRunningFunctionTool(func=process_large_dataset)
```

## MCPToolset（MCP サーバー連携）

```python
from google.adk.tools import MCPToolset

# MCP サーバーのツールを ADK エージェントに統合
mcp_tools, mcp_exit = await MCPToolset.from_server(
    connection_params=StdioServerParameters(
        command="npx",
        args=["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
    )
)

agent = Agent(
    name="file_agent",
    tools=mcp_tools,
)
```

## ExampleTool（Few-shot）

```python
from google.adk.tools import ExampleTool
from google.genai import types

# Few-shot 例をツールとして提供
example = ExampleTool(
    name="greeting_example",
    input=types.Content(parts=[types.Part(text="こんにちは")]),
    output=[types.Content(parts=[types.Part(text="こんにちは！何かお手伝いできますか？")])],
)
```
