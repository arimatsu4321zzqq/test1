# Clerk Auth — Webhook処理

ClerkのユーザーデータをアプリのDBに同期する場合、Webhookが推奨パターン。

## セットアップ

1. Clerk Dashboard → Webhooks → Add Endpoint
2. エンドポイントURL: `https://your-api.com/api/webhooks/clerk`
3. 購読するイベント: `user.created`, `user.updated`, `user.deleted`（必要に応じて `organization.*` も）
4. Signing Secret をコピーして環境変数 `CLERK_WEBHOOK_SIGNING_SECRET` に設定

## パッケージインストール

```bash
pip install svix
```

## Webhook設定（core/config.py）

```python
class Settings(BaseSettings):
    # ... 既存の設定 ...
    CLERK_WEBHOOK_SIGNING_SECRET: str = ""  # Clerkダッシュボードで取得
```

## Webhookエンドポイント（ユーザーDB同期パターン）

```python
# routers/webhook.py
import logging

from fastapi import APIRouter, HTTPException, Request, status
from svix.webhooks import Webhook, WebhookVerificationError

from core.dependencies import SettingsDep
from db.session import DbSession

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/api/webhooks", tags=["webhooks"])


@router.post("/clerk")
async def clerk_webhook(request: Request, settings: SettingsDep, db: DbSession):
    """Clerk Webhookイベントを受信し、ローカルDBにユーザーを同期する。"""
    body = await request.body()
    headers = dict(request.headers)

    try:
        wh = Webhook(settings.CLERK_WEBHOOK_SIGNING_SECRET)
        payload = wh.verify(body, headers)
    except WebhookVerificationError:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Webhook署名の検証に失敗しました",
        )

    event_type = payload.get("type")
    data = payload.get("data", {})

    match event_type:
        case "user.created":
            clerk_user_id = data["id"]
            email = data["email_addresses"][0]["email_address"]
            first_name = data.get("first_name", "")
            last_name = data.get("last_name", "")
            logger.info("ユーザー作成: %s (%s)", clerk_user_id, email)
            # await create_user_in_db(db, clerk_user_id, email, first_name, last_name)
        case "user.updated":
            clerk_user_id = data["id"]
            logger.info("ユーザー更新: %s", clerk_user_id)
            # await update_user_in_db(db, clerk_user_id, data)
        case "user.deleted":
            clerk_user_id = data["id"]
            logger.info("ユーザー削除: %s", clerk_user_id)
            # await soft_delete_user_in_db(db, clerk_user_id)
        case "organization.created":
            logger.info("組織作成: %s", data.get("id"))
        case _:
            logger.debug("未処理のイベント: %s", event_type)

    return {"status": "ok"}
```

## 運用上の注意

- **署名検証は必須**: `svix`ライブラリでリクエストの真正性を確認する。Webhookエンドポイント自体は認証不要（Clerk→サーバーの直接通信で、署名検証が認証の代替）
- **冪等性を確保する**: 同じイベントが複数回届く可能性がある。`INSERT ... ON CONFLICT DO UPDATE`（UPSERT）やイベントIDの重複チェックで対処する
- **ローカル開発**: Clerkからのwebhookを受け取るには`ngrok`等でローカルサーバーを公開する

```bash
# ローカル開発時
ngrok http 8000
# 表示されたURLをClerk DashboardのWebhookエンドポイントに設定
```
