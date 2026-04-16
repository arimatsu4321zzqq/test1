---
name: gwscli
description: >-
  Google Workspace CLI（gws）を使ってGoogle Workspaceの各サービスを操作する。
  Slides（スライド）・Docs（ドキュメント）・Sheets（スプレッドシート）・Drive・Gmail・Calendar・Forms・Tasks等に対応。
  「スライド作って」「Docsにドキュメント作成」「スプレッドシートにデータ書き込んで」
  「Driveのファイル一覧を見せて」「カレンダーに予定を入れて」「メールを送って」
  等のリクエスト時に使用。gws コマンドを直接実行して Google Workspace を操作する場合にも必ず使用すること。
allowed-tools: Bash, Read, Write, Edit
---

# Google Workspace CLI スキル

## 責務

このスキルは以下を担う:

1. **gws コマンドの実行**: Google Workspace の各サービスをコマンドラインから操作する
2. **環境セットアップ**: 未設定環境での gws のインストール・認証設定を案内する
3. **自然言語 → コマンド変換**: ユーザーの指示をgwsコマンドに変換して実行する

## 実行前チェック

スキル起動時、まず以下を確認する。

```bash
# gws が使えるか確認
export NVM_DIR="$HOME/.nvm" && [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
gws --version 2>&1
```

- **動作する場合**: そのまま操作を実行する
- **`command not found` の場合**: [references/setup.md](references/setup.md) のセットアップ手順を案内する
- **認証エラーの場合**: [references/setup.md](references/setup.md) の認証手順（セクション3〜4）を案内する

## コマンド実行の基本

### 環境変数のロード

gws 実行前に必ず以下を先頭に付ける:

```bash
export NVM_DIR="$HOME/.nvm" && \. "$NVM_DIR/nvm.sh" && \
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="$GOOGLE_WORKSPACE_CLI_CLIENT_ID" && \
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="$GOOGLE_WORKSPACE_CLI_CLIENT_SECRET"
```

> 環境変数が未設定の場合は `~/.claude/settings.json` への追加を案内する（[references/setup.md](references/setup.md) セクション5参照）。

### コマンド構造

```
gws <service> <resource> [sub-resource] <method> [flags]
```

### 主なフラグ

| フラグ | 用途 |
|--------|------|
| `--json <JSON>` | リクエストボディ（POST/PATCH） |
| `--params <JSON>` | URLクエリパラメータ |
| `--format table` | テーブル形式で出力（人が読みやすい） |
| `--dry-run` | 実際に送信せずバリデーションのみ |

## サービス別の操作

操作対象に応じて以下を読む。全部読む必要はない。

| やりたいこと | 読むファイル |
|-------------|-------------|
| スライド作成・編集 | [references/slides.md](references/slides.md) |
| ドキュメント作成・編集 | [references/docs.md](references/docs.md) |
| スプレッドシート作成・読み書き | [references/sheets.md](references/sheets.md) |
| ファイル・フォルダ管理（Drive） | [references/drive.md](references/drive.md) |
| メール送受信（Gmail）・カレンダー・その他 | [references/other-services.md](references/other-services.md) |

## 実行後の案内

操作完了後、作成・編集したファイルがある場合はURLを表示する:

| サービス | URL形式 |
|---------|--------|
| Slides | `https://docs.google.com/presentation/d/<ID>/edit` |
| Docs | `https://docs.google.com/document/d/<ID>/edit` |
| Sheets | `https://docs.google.com/spreadsheets/d/<ID>/edit` |
| Drive | `https://drive.google.com/drive/folders/<ID>` |

## エラーハンドリング

| エラー | 対処 |
|--------|------|
| `No OAuth client configured` | 環境変数 `GOOGLE_WORKSPACE_CLI_CLIENT_ID` / `SECRET` が未設定。[references/setup.md](references/setup.md) を参照 |
| `token_valid: false` | `gws auth login` を自分のターミナルで再実行（ブラウザ認証が必要） |
| `GLIBC_2.39 not found` | musl バイナリへの差し替えが必要。[references/setup.md](references/setup.md) セクション2を参照 |
| `403 Forbidden` | 対象APIが GCP プロジェクトで有効化されていない。`gws auth setup` を実行 |
| `400 validationError` | `--json` または `--params` の形式が誤り。`gws schema <service.resource.method>` でスキーマ確認 |

## スキーマ確認

コマンドの引数が不明な場合:

```bash
# 例: スライド作成のスキーマ確認
gws schema slides.presentations.create

# 例: Sheets セル書き込みのスキーマ確認
gws schema sheets.spreadsheets.values.update
```
