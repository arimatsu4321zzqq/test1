# その他サービスのコマンドリファレンス

## Gmail

```bash
# 受信トレイ一覧（最新10件）
gws gmail users messages list \
  --params '{"userId": "me", "labelIds": ["INBOX"], "maxResults": 10}' \
  --format table

# メール詳細取得
gws gmail users messages get \
  --params '{"userId": "me", "id": "<MESSAGE_ID>", "format": "full"}'
```

## Google Calendar

```bash
# カレンダー一覧
gws calendar calendarList list --format table

# 今後の予定一覧
gws calendar events list \
  --params '{
    "calendarId": "primary",
    "maxResults": 10,
    "orderBy": "startTime",
    "singleEvents": true,
    "timeMin": "2026-04-16T00:00:00+09:00"
  }' \
  --format table

# 予定の作成
gws calendar events insert \
  --params '{"calendarId": "primary"}' \
  --json '{
    "summary": "ミーティング",
    "description": "週次定例",
    "start": {"dateTime": "2026-04-17T10:00:00+09:00", "timeZone": "Asia/Tokyo"},
    "end":   {"dateTime": "2026-04-17T11:00:00+09:00", "timeZone": "Asia/Tokyo"}
  }'

# 予定の削除
gws calendar events delete \
  --params '{"calendarId": "primary", "eventId": "<EVENT_ID>"}'
```

## Google Tasks

```bash
# タスクリスト一覧
gws tasks tasklists list --format table

# タスク一覧
gws tasks tasks list --params '{"tasklist": "@default"}' --format table

# タスク作成
gws tasks tasks insert \
  --params '{"tasklist": "@default"}' \
  --json '{"title": "タスク名", "notes": "メモ", "due": "2026-04-20T00:00:00.000Z"}'

# タスクを完了にする
gws tasks tasks update \
  --params '{"tasklist": "@default", "task": "<TASK_ID>"}' \
  --json '{"status": "completed"}'
```

## Google Forms

```bash
# フォーム作成
gws forms forms create --json '{"info": {"title": "アンケートタイトル"}}'

# フォーム取得
gws forms forms get --params '{"formId": "<FORM_ID>"}'
```

## Google Keep

```bash
# メモ一覧
gws keep notes list --format table

# メモ作成
gws keep notes create \
  --json '{"body": {"text": {"text": "メモの内容"}}}'
```

## クロスサービス ワークフロー（workflow / wf）

複数サービスを組み合わせた便利なコマンド群。

```bash
# 今日のスタンドアップ（会議＋タスク）
gws workflow +standup-report

# 次の会議の準備（アジェンダ・参加者・関連ドキュメント）
gws workflow +meeting-prep

# 今週のサマリー（会議＋未読メール数）
gws workflow +weekly-digest

# GmailメッセージをTaskに変換
gws workflow +email-to-task
```
