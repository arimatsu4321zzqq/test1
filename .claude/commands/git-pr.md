---
description: プルリクエストを作成
---

# プルリクエストを作成

## 実行手順
1. **テンプレート確認**: `.github/pull_request_template.md` を必ず読み込み、フォーマットを確認
2. `git status` でコミット状態を確認
3. `git log master..HEAD` でコミット履歴を確認
4. 必要に応じて `git push -u origin <branch_name>` でプッシュ
5. テンプレートのフォーマットに従ってPR本文を作成
6. `gh pr create --draft` でPR作成

## PRタイトル形式
```
type(scope): 簡潔な説明（日本語）
```

- **重要**: タイトルは必ず日本語で記述すること
- git-commit.md と同じtype/scope規則を使用
- 50文字以内で簡潔に


## 重要なルール
- **テンプレート必須**: `.github/pull_request_template.md` を必ず読み込み、フォーマットに従う
- **日本語必須**: タイトル・本文ともに必ず日本語で記述すること
- **upstream設定**: 初回プッシュ時は `-u origin <branch_name>` を使用
- **base branch**: デフォルトは `master` ブランチへマージ
- **全セクション記載**: テンプレートの全セクション（概要、関連タスク、やったこと、やらないこと、影響範囲、テスト、備考）を必ず埋める
