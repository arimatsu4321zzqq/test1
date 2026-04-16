---
description: コミットメッセージを作成
---

# コミットメッセージを作成

## 実行手順
1. `git status` で変更ファイルを確認
2. `git diff` と `git diff --cached` で変更内容を確認
3. 必要に応じて `git add <対象ファイル>` でステージング（特定ファイルを指定）
4. [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) に従ってコミット実行

## コミットメッセージ形式
```
type(scope): 簡潔な説明（日本語）

詳細説明（日本語・任意）

Co-Authored-By: Claude Code <noreply@anthropic.com>
```

### type（必須）

type の定義は .claude/rules/git-workflow.md の「type の定義」テーブルに従う。主要なもの:
- `feat`: 新機能追加
- `fix`: バグ修正
- `docs`: ドキュメント更新
- `refactor`: リファクタリング
- `test`: テスト追加・修正
- `style`: コードフォーマット
- `chore`: ビルド・設定変更

### scope（推奨）

スコープの記載ルールは .claude/rules/git-workflow.md の「スコープ（括弧内）の記載ルール」テーブルに従う。

### subject（必須）
- **重要**: 必ず日本語で記述すること
- 50文字以内
- 変更内容を簡潔に記述

### body（任意）
- **重要**: 必ず日本語で記述すること
- 72文字程度で改行
- 変更理由や詳細を記述

## 実行例
```bash
# ステージング確認
git status

# 変更確認
git diff
git diff --cached

# ステージング（対象ファイルを指定）
git add api/app/auth.py api/middleware/jwt.py

# コミット実行
git commit -m "$(cat <<'EOF'
feat(F-001): ユーザー認証エンドポイントを追加

- JWTトークン生成機能を実装
- ログイン/ログアウトエンドポイントを追加
- トークン検証用ミドルウェアを追加

Co-Authored-By: Claude Code <noreply@anthropic.com>
EOF
)"
```

## よくあるパターン
```bash
# 新機能追加（機能IDをscopeに使用）
git add web/src/pages/Profile.tsx web/src/components/ProfileForm.tsx
git commit -m "feat(F-001): ユーザープロフィールページを追加"

# バグ修正
git add api/app/auth.py
git commit -m "fix(F-001): ログイン検証エラーを解決"

# DB設計
git add specs/database/tables/DB-001-users.md
git commit -m "docs(DB-001): usersテーブル定義を追加"

# 複数機能にまたがる変更
git add api/middleware/auth.py
git commit -m "feat(F-001,F-002): 共通認証ミドルウェアを追加"

# リファクタリング
git add api/app/errors.py api/app/handlers.py
git commit -m "refactor(F-002): エラーハンドリングを改善"

# 横断ドキュメント更新
git add specs/architecture.md
git commit -m "docs: アーキテクチャ設計を更新"

# 横断ドキュメント（特定方針）
git add specs/api-overview.md
git commit -m "docs(api): レート制限方針を追加"

# scopeなし
git add package.json
git commit -m "chore: 依存関係を更新"
```

## 重要なルール
- **実装+テスト**: 両方含む場合、typeは `feat` または `fix` を優先（`test` は使わない）
- **原子性**: 1コミット = 1つの論理的な変更単位
- **意味のあるメッセージ**: "fix bug" や "update" など曖昧な表現は避ける
