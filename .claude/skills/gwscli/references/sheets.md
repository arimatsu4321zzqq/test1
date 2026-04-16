# Google Sheets コマンドリファレンス

## スプレッドシート作成

```bash
gws sheets spreadsheets create --json '{"properties": {"title": "シートタイトル"}}'
# → spreadsheetId を取得
# https://docs.google.com/spreadsheets/d/<spreadsheetId>/edit
```

## セルへの値の書き込み

```bash
gws sheets spreadsheets values update \
  --params '{
    "spreadsheetId": "<ID>",
    "range": "Sheet1!A1:C3",
    "valueInputOption": "RAW"
  }' \
  --json '{
    "values": [
      ["名前", "スコア", "日付"],
      ["Alice", "100", "2026-04-16"],
      ["Bob", "85", "2026-04-16"]
    ]
  }'
```

`valueInputOption`:
- `RAW`: 入力値をそのまま保存
- `USER_ENTERED`: Googleスプレッドシートのユーザー入力として解釈（数式・日付形式等が有効）

## セルの値の取得

```bash
gws sheets spreadsheets values get \
  --params '{"spreadsheetId": "<ID>", "range": "Sheet1!A1:Z100"}'
```

## シートの追加

```bash
gws sheets spreadsheets batchUpdate \
  --params '{"spreadsheetId": "<ID>"}' \
  --json '{
    "requests": [{
      "addSheet": {
        "properties": {"title": "新しいシート名"}
      }
    }]
  }'
```

## スプレッドシート一覧（Drive経由）

```bash
gws drive files list \
  --params '{"q": "mimeType='\''application/vnd.google-apps.spreadsheet'\''", "pageSize": 10}' \
  --format table
```
