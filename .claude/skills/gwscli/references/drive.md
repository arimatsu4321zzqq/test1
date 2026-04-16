# Google Drive コマンドリファレンス

## ファイル一覧

```bash
# 最近のファイル10件
gws drive files list --params '{"pageSize": 10}' --format table

# 種類で絞り込み
gws drive files list \
  --params '{"q": "mimeType='\''application/vnd.google-apps.folder'\''", "pageSize": 10}' \
  --format table
```

主な mimeType:

| mimeType | 説明 |
|----------|------|
| `application/vnd.google-apps.folder` | フォルダ |
| `application/vnd.google-apps.document` | Google Docs |
| `application/vnd.google-apps.spreadsheet` | Google Sheets |
| `application/vnd.google-apps.presentation` | Google Slides |
| `application/vnd.google-apps.form` | Google Forms |

## フォルダ作成

```bash
gws drive files create \
  --json '{"name": "フォルダ名", "mimeType": "application/vnd.google-apps.folder"}'
```

## ファイルをフォルダに移動

```bash
gws drive files update \
  --params '{
    "fileId": "<FILE_ID>",
    "addParents": "<FOLDER_ID>",
    "removeParents": "root"
  }'
```

## ファイルの名前変更

```bash
gws drive files update \
  --params '{"fileId": "<FILE_ID>"}' \
  --json '{"name": "新しいファイル名"}'
```

## ファイルの削除

```bash
gws drive files delete --params '{"fileId": "<FILE_ID>"}'
```

## ファイル情報の取得

```bash
gws drive files get \
  --params '{"fileId": "<FILE_ID>", "fields": "id,name,mimeType,createdTime,modifiedTime"}'
```
