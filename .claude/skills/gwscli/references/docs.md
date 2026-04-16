# Google Docs コマンドリファレンス

## ドキュメント作成

```bash
gws docs documents create --json '{"title": "ドキュメントタイトル"}'
# → documentId を取得
# https://docs.google.com/document/d/<documentId>/edit
```

## テキストの挿入

```bash
gws docs documents batchUpdate \
  --params '{"documentId": "<ID>"}' \
  --json '{
    "requests": [{
      "insertText": {
        "location": {"index": 1},
        "text": "ここに本文テキスト\n"
      }
    }]
  }'
```

> `index: 1` は文書の先頭。末尾に追加する場合は先にドキュメントを取得してエンドインデックスを確認する。

## 見出しの挿入

```bash
gws docs documents batchUpdate \
  --params '{"documentId": "<ID>"}' \
  --json '{
    "requests": [
      {
        "insertText": {
          "location": {"index": 1},
          "text": "見出しテキスト\n"
        }
      },
      {
        "updateParagraphStyle": {
          "range": {"startIndex": 1, "endIndex": 8},
          "paragraphStyle": {"namedStyleType": "HEADING_1"},
          "fields": "namedStyleType"
        }
      }
    ]
  }'
```

`namedStyleType` の種類: `HEADING_1` ～ `HEADING_6`、`NORMAL_TEXT`

## ドキュメントの取得

```bash
gws docs documents get --params '{"documentId": "<ID>"}'
```

## ドキュメント一覧（Drive経由）

```bash
gws drive files list \
  --params '{"q": "mimeType='\''application/vnd.google-apps.document'\''", "pageSize": 10}' \
  --format table
```
