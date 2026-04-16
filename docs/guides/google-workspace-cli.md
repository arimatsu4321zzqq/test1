# Google Workspace CLI セットアップ・利用ガイド

Google Workspace CLI（`gws`）を使って、コマンドラインからGoogle Workspaceの各サービス（Slides、Docs、Sheets、Drive など）を操作するための手順をまとめる。

**Claude Code との統合により、自然言語の指示だけでスライド作成・ドキュメント編集・スプレッドシート操作などが可能になる。**

## 前提条件

- WSL2 / Linux / macOS 環境
- Google Cloud アカウント（GCPプロジェクト）
- `gcloud` CLI インストール済み・ログイン済み

---

## 1. セットアップ手順

### 1-1. Node.js 22 のインストール

`gws` は Node.js 22 以上が必要。`nvm` でインストールする。

```bash
# nvm のインストール
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# シェルに nvm を読み込む
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Node.js 22 をインストール・切り替え
nvm install 22
nvm use 22

# 確認
node --version  # v22.x.x
```

### 1-2. gws のインストール

```bash
npm install -g @googleworkspace/cli
```

> **注意（Ubuntu 22.04 / WSL2 の場合）**
> デフォルトでダウンロードされる glibc バイナリは Ubuntu 22.04（GLIBC 2.35）では動作しない。
> musl バイナリに差し替えが必要。

```bash
# musl バイナリを手動ダウンロード・差し替え
GWS_VERSION=$(cat ~/.nvm/versions/node/$(node -v)/lib/node_modules/@googleworkspace/cli/package.json | grep '"version"' | head -1 | grep -oP '[\d.]+')
INSTALL_DIR="$HOME/.nvm/versions/node/$(node -v)/lib/node_modules/@googleworkspace/cli/bin"
ARTIFACT="google-workspace-cli-x86_64-unknown-linux-musl.tar.gz"

curl -L -o /tmp/gws-musl.tar.gz \
  "https://github.com/googleworkspace/cli/releases/download/v${GWS_VERSION}/${ARTIFACT}"
tar xf /tmp/gws-musl.tar.gz -C /tmp
cp /tmp/gws "$INSTALL_DIR/gws"
chmod +x "$INSTALL_DIR/gws"

# 確認
gws --version
```

### 1-3. Google Cloud の OAuth クライアント設定

gws は GCP の OAuth クライアントID/シークレットが必要。以下の手順でブラウザから作成する。

#### Step 1: OAuth 同意画面の設定

以下の URL を開く：
```
https://console.cloud.google.com/apis/credentials/consent?project=<YOUR_PROJECT_ID>
```

- **User Type**: External
- **App name**: gws CLI（任意）
- **Support email**: 自分のアカウント
- 「保存して次へ」を最後まで進める

#### Step 2: OAuth クライアントID の作成

以下の URL を開く：
```
https://console.cloud.google.com/apis/credentials?project=<YOUR_PROJECT_ID>
```

- 「認証情報を作成」→「OAuthクライアントID」
- **アプリケーションの種類**: デスクトップアプリ
- **名前**: gws CLI（任意）
- 「作成」→ クライアントIDとシークレットをメモ

### 1-4. gws 認証ログイン

以下を**自分のターミナル**で実行する（ブラウザが開くため、Claude経由では実行できない）。

```bash
export NVM_DIR="$HOME/.nvm" && \. "$NVM_DIR/nvm.sh"
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="<YOUR_CLIENT_ID>"
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="<YOUR_CLIENT_SECRET>"
gws auth login
```

表示された URL をブラウザで開いてGoogleアカウントにログインする。ターミナルに `success` が表示されれば完了。

### 1-5. 認証状態の確認

```bash
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="<YOUR_CLIENT_ID>"
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="<YOUR_CLIENT_SECRET>"
gws auth status
```

`"token_valid": true` が表示されれば認証済み。

---

## 2. 基本的な使い方

### コマンド構造

```
gws <service> <resource> [sub-resource] <method> [flags]
```

### 主なフラグ

| フラグ | 説明 |
|--------|------|
| `--json <JSON>` | リクエストボディ（POST/PATCH時） |
| `--params <JSON>` | URLクエリパラメータ |
| `--format <fmt>` | 出力形式: `json`（デフォルト）、`table`、`yaml`、`csv` |
| `--dry-run` | 実際に送信せずバリデーションのみ |

---

## 3. サービス別コマンド例

### Google Slides（プレゼンテーション）

```bash
# 新規プレゼンテーション作成
gws slides presentations create --json '{"title": "プレゼンタイトル"}'

# スライドのページ（スライド）を追加
gws slides presentations pages batchUpdate \
  --params '{"presentationId": "<PRESENTATION_ID>"}' \
  --json '{
    "requests": [{
      "insertText": {
        "objectId": "<SHAPE_ID>",
        "text": "スライド本文テキスト"
      }
    }]
  }'

# プレゼンテーション一覧（Drive経由）
gws drive files list \
  --params '{"q": "mimeType='\''application/vnd.google-apps.presentation'\''", "pageSize": 10}'
```

作成後は以下の URL で開ける：
```
https://docs.google.com/presentation/d/<PRESENTATION_ID>/edit
```

### Google Docs（ドキュメント）

```bash
# 新規ドキュメント作成
gws docs documents create --json '{"title": "ドキュメントタイトル"}'

# テキスト挿入
gws docs documents batchUpdate \
  --params '{"documentId": "<DOCUMENT_ID>"}' \
  --json '{
    "requests": [{
      "insertText": {
        "location": {"index": 1},
        "text": "ここに本文テキスト"
      }
    }]
  }'

# ドキュメント取得
gws docs documents get --params '{"documentId": "<DOCUMENT_ID>"}'
```

作成後は以下の URL で開ける：
```
https://docs.google.com/document/d/<DOCUMENT_ID>/edit
```

### Google Sheets（スプレッドシート）

```bash
# 新規スプレッドシート作成
gws sheets spreadsheets create --json '{"properties": {"title": "シートタイトル"}}'

# セルに値を書き込む
gws sheets spreadsheets values update \
  --params '{"spreadsheetId": "<SPREADSHEET_ID>", "range": "Sheet1!A1:B2", "valueInputOption": "RAW"}' \
  --json '{"values": [["名前", "スコア"], ["Alice", "100"]]}'

# セルの値を取得
gws sheets spreadsheets values get \
  --params '{"spreadsheetId": "<SPREADSHEET_ID>", "range": "Sheet1!A1:Z100"}'
```

### Google Drive

```bash
# ファイル一覧
gws drive files list --params '{"pageSize": 10}'

# フォルダ作成
gws drive files create \
  --json '{"name": "フォルダ名", "mimeType": "application/vnd.google-apps.folder"}'

# ファイルをフォルダに移動
gws drive files update \
  --params '{"fileId": "<FILE_ID>", "addParents": "<FOLDER_ID>", "removeParents": "root"}'

# ファイル削除
gws drive files delete --params '{"fileId": "<FILE_ID>"}'
```

### Gmail

```bash
# メール一覧（受信トレイ）
gws gmail users messages list --params '{"userId": "me", "labelIds": ["INBOX"], "maxResults": 10}'

# メール送信
gws gmail users messages send \
  --params '{"userId": "me"}' \
  --json '{
    "raw": "<Base64エンコードしたRFC 2822形式のメール>"
  }'
```

### Google Calendar

```bash
# カレンダー一覧
gws calendar calendarList list

# 予定を作成
gws calendar events insert \
  --params '{"calendarId": "primary"}' \
  --json '{
    "summary": "ミーティング",
    "start": {"dateTime": "2026-04-17T10:00:00+09:00"},
    "end":   {"dateTime": "2026-04-17T11:00:00+09:00"}
  }'

# 予定一覧
gws calendar events list \
  --params '{"calendarId": "primary", "maxResults": 10, "orderBy": "startTime", "singleEvents": true}'
```

### Google Forms

```bash
# フォーム作成
gws forms forms create --json '{"info": {"title": "アンケート"}}'

# フォーム取得
gws forms forms get --params '{"formId": "<FORM_ID>"}'
```

### Google Tasks

```bash
# タスクリスト一覧
gws tasks tasklists list

# タスク作成
gws tasks tasks insert \
  --params '{"tasklist": "@default"}' \
  --json '{"title": "タスク名", "notes": "メモ"}'
```

---

## 4. 環境変数の永続化

毎回 export するのが面倒な場合、`~/.bashrc` または `~/.zshrc` に追記する。

```bash
# ~/.bashrc に追記
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="<YOUR_CLIENT_ID>"
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="<YOUR_CLIENT_SECRET>"
```

---

## 5. API仕様の確認方法

各コマンドの詳細スキーマは `gws schema` で確認できる。

```bash
# スライド作成のスキーマ確認
gws schema slides.presentations.create

# Sheets セル書き込みのスキーマ確認
gws schema sheets.spreadsheets.values.update
```

---

---

## 6. Claude Code との統合

### 概要

gws のスキル（Agent Skills）を Claude Code に登録することで、自然言語の指示だけで Google Workspace を操作できるようになる。

```
「来週の月曜10時にチームMTGの予定を入れて」
→ Claude が gws calendar events insert を実行
```

### 6-1. スキルの登録

以下のコマンドで gws の全スキル（70以上）を Claude Code に一括登録する。

```bash
npx skills add https://github.com/googleworkspace/cli
```

特定サービスのみ登録する場合：

```bash
# Slides のみ
npx skills add https://github.com/googleworkspace/cli/tree/main/skills/gws-slides

# Drive + Docs のみ
npx skills add https://github.com/googleworkspace/cli/tree/main/skills/gws-drive
npx skills add https://github.com/googleworkspace/cli/tree/main/skills/gws-docs
```

### 6-2. 環境変数の設定

Claude Code から gws を呼び出す際に認証情報が必要。`~/.claude/settings.json` に環境変数を追加する。

```json
{
  "env": {
    "GOOGLE_WORKSPACE_CLI_CLIENT_ID": "<YOUR_CLIENT_ID>",
    "GOOGLE_WORKSPACE_CLI_CLIENT_SECRET": "<YOUR_CLIENT_SECRET>"
  }
}
```

または `.env` ファイルをプロジェクトルートに置く方法でも可。

```bash
# .env
GOOGLE_WORKSPACE_CLI_CLIENT_ID=<YOUR_CLIENT_ID>
GOOGLE_WORKSPACE_CLI_CLIENT_SECRET=<YOUR_CLIENT_SECRET>
```

> **注意**: `.env` はコミットしないこと（`.gitignore` に追加する）。

### 6-3. PATH の設定

Claude Code が `gws` コマンドを見つけられるよう、PATH を通しておく。

```json
// ~/.claude/settings.json
{
  "env": {
    "PATH": "/home/<USER>/.nvm/versions/node/v22.22.2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
    "GOOGLE_WORKSPACE_CLI_CLIENT_ID": "<YOUR_CLIENT_ID>",
    "GOOGLE_WORKSPACE_CLI_CLIENT_SECRET": "<YOUR_CLIENT_SECRET>"
  }
}
```

### 6-4. 動作確認

Claude Code のチャットで以下のように指示する：

```
gws で私のGoogle Driveのファイル一覧を10件表示して
```

```
マイドライブに「テスト」というタイトルのスライドを作って
```

```
今日の予定をCalendarから取得して
```

### 6-5. 利用できる主なスキル一覧

| スキル | 内容 |
|--------|------|
| `gws-slides` | プレゼンテーションの作成・編集 |
| `gws-docs` | ドキュメントの作成・編集 |
| `gws-sheets` | スプレッドシートの作成・読み書き |
| `gws-drive` | ファイル・フォルダ管理 |
| `gws-gmail` | メール送受信・検索 |
| `gws-calendar` | 予定の作成・検索 |
| `gws-forms` | フォームの作成・取得 |
| `gws-tasks` | タスクの作成・管理 |
| `gws-chat` | Google Chat へのメッセージ送信 |
| `recipe-create-presentation` | プレゼンテーション作成＋初期スライド追加（複合） |
| `workflow +standup-report` | 今日の会議＋未完タスクをスタンドアップ形式で出力 |
| `workflow +meeting-prep` | 次の会議のアジェンダ・参加者・関連ドキュメントを準備 |
| `workflow +weekly-digest` | 今週の会議＋未読メール数のサマリー |

---

## 参考リンク

- [Google Workspace CLI GitHub](https://github.com/googleworkspace/cli)
- [Google Slides API リファレンス](https://developers.google.com/slides/api/reference/rest)
- [Google Docs API リファレンス](https://developers.google.com/docs/api/reference/rest)
- [Google Sheets API リファレンス](https://developers.google.com/sheets/api/reference/rest)
