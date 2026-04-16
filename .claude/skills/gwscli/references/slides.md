# Google Slides コマンドリファレンス

## プレゼンテーション作成

```bash
# 新規作成（タイトルのみ）
gws slides presentations create --json '{"title": "タイトル名"}'
# → presentationId を取得して URL を表示する
# https://docs.google.com/presentation/d/<presentationId>/edit
```

## スライドの追加

```bash
# 末尾にスライドを追加
gws slides presentations batchUpdate \
  --params '{"presentationId": "<ID>"}' \
  --json '{
    "requests": [{
      "insertSlide": {
        "insertionIndex": 1,
        "slideLayoutReference": {"predefinedLayout": "TITLE_AND_BODY"}
      }
    }]
  }'
```

主な `predefinedLayout` の種類:

| 値 | レイアウト |
|----|-----------|
| `TITLE` | タイトルスライド |
| `TITLE_AND_BODY` | タイトル＋本文 |
| `TITLE_ONLY` | タイトルのみ |
| `BLANK` | 白紙 |
| `ONE_COLUMN_TEXT` | 1カラムテキスト |
| `MAIN_POINT` | メインポイント |

## テキストの挿入

スライドのオブジェクトID（テキストボックス等）を指定してテキストを挿入する。

```bash
gws slides presentations batchUpdate \
  --params '{"presentationId": "<ID>"}' \
  --json '{
    "requests": [{
      "insertText": {
        "objectId": "<SHAPE_OBJECT_ID>",
        "insertionIndex": 0,
        "text": "ここにテキスト"
      }
    }]
  }'
```

## プレゼンテーション情報の取得

```bash
# プレゼンテーション全体（スライド・要素一覧）を取得
gws slides presentations get --params '{"presentationId": "<ID>"}'

# スライドのobjectIdはここから確認する
```

## プレゼンテーション一覧（Drive経由）

```bash
gws drive files list \
  --params '{"q": "mimeType='\''application/vnd.google-apps.presentation'\''", "pageSize": 10}' \
  --format table
```

## 自然言語からのコマンド生成パターン

ユーザーから「〇〇なスライドを作って」と言われた場合の標準フロー:

1. `presentations create` でプレゼンテーションを作成 → `presentationId` を取得
2. `presentations get` で初期スライドの `objectId` を確認
3. `batchUpdate` でタイトル・本文テキストを挿入
4. 必要なスライド枚数分 `insertSlide` + `insertText` を繰り返す
5. 完成後に URL を表示
