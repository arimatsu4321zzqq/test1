# gws セットアップ手順

## 1. Node.js 22 のインストール

```bash
# nvm のインストール
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# シェルに nvm を読み込む
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Node.js 22 をインストール・使用
nvm install 22 && nvm use 22
node --version  # v22.x.x であること
```

## 2. gws のインストール

```bash
npm install -g @googleworkspace/cli
gws --version
```

### Ubuntu 22.04 / WSL2 での注意事項

デフォルトのバイナリは GLIBC 2.39 を要求するため Ubuntu 22.04（GLIBC 2.35）では動かない。
以下の手順で musl バイナリに差し替える。

```bash
GWS_VERSION=$(cat ~/.nvm/versions/node/$(node -v)/lib/node_modules/@googleworkspace/cli/package.json \
  | grep '"version"' | head -1 | grep -oP '[\d.]+')
INSTALL_DIR="$HOME/.nvm/versions/node/$(node -v)/lib/node_modules/@googleworkspace/cli/bin"

curl -L -o /tmp/gws-musl.tar.gz \
  "https://github.com/googleworkspace/cli/releases/download/v${GWS_VERSION}/google-workspace-cli-x86_64-unknown-linux-musl.tar.gz"
tar xf /tmp/gws-musl.tar.gz -C /tmp
cp /tmp/gws "$INSTALL_DIR/gws" && chmod +x "$INSTALL_DIR/gws"

gws --version  # 正常に表示されれば完了
```

## 3. GCP OAuth クライアントの作成（ブラウザ操作）

以下は**ブラウザで手動操作**が必要。

### Step 1: OAuth 同意画面

```
https://console.cloud.google.com/apis/credentials/consent?project=<YOUR_PROJECT_ID>
```

- User Type: External
- App name: gws CLI（任意）
- Support email: 自分のアカウント
- 「保存して次へ」を最後まで進める

### Step 2: OAuth クライアントID の作成

```
https://console.cloud.google.com/apis/credentials?project=<YOUR_PROJECT_ID>
```

- 「認証情報を作成」→「OAuthクライアントID」
- アプリケーションの種類: **デスクトップアプリ**
- 作成後に表示される **クライアントID** と **クライアントシークレット** をメモ

## 4. gws 認証ログイン（ブラウザ操作）

以下は**自分のターミナルで実行**（gws auth login はブラウザ認証を必要とするため Claude 経由では実行できない）。

```bash
export NVM_DIR="$HOME/.nvm" && \. "$NVM_DIR/nvm.sh"
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="<YOUR_CLIENT_ID>"
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="<YOUR_CLIENT_SECRET>"
gws auth login
```

表示された URL をブラウザで開いてGoogleアカウントにログイン。`success` が表示されれば完了。

### 認証状態の確認

```bash
export GOOGLE_WORKSPACE_CLI_CLIENT_ID="<YOUR_CLIENT_ID>"
export GOOGLE_WORKSPACE_CLI_CLIENT_SECRET="<YOUR_CLIENT_SECRET>"
gws auth status
# "token_valid": true であれば認証済み
```

## 5. Claude Code への環境変数設定

`~/.claude/settings.json` に追記することで、Claude Code から gws を呼び出せるようになる。

```json
{
  "env": {
    "PATH": "/home/<USER>/.nvm/versions/node/v22.22.2/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
    "GOOGLE_WORKSPACE_CLI_CLIENT_ID": "<YOUR_CLIENT_ID>",
    "GOOGLE_WORKSPACE_CLI_CLIENT_SECRET": "<YOUR_CLIENT_SECRET>"
  }
}
```

> `<USER>` は実際のユーザー名、`v22.22.2` は `node -v` の出力に合わせて変更する。
