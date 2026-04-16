---
description: 新しいブランチを作成
---

# ブランチを作成

## 実行手順
1. 現在のブランチを確認
2. masterブランチに切り替え、最新化
3. ブランチ種別と名前を決定（命名規則に従う）
4. ブランチを作成・切り替え

## ブランチ命名規則

| 種別 | 形式 | 用途 |
|------|------|------|
| 機能開発 | `feature/F-XXX-short-description` | 新機能の開発 |
| バグ修正 | `fix/F-XXX-short-description` | バグ修正 |
| ドキュメント | `specs/short-description` | 仕様書・ドキュメントの更新 |
| リファクタリング | `refactor/F-XXX-short-description` | リファクタリング |

### 命名ルール
- F-XXXは対応する機能ID（PRD.mdの機能一覧を参照）
- short-descriptionはケバブケース（小文字とハイフン）で英語記述
- specsブランチはF-XXX不要（横断ドキュメント向け）

## 実行例
```bash
# 機能開発
git switch master && git pull origin master
git switch -c feature/F-001-user-auth

# バグ修正
git switch master && git pull origin master
git switch -c fix/F-003-cart-total-calculation

# ドキュメント更新
git switch master && git pull origin master
git switch -c specs/prd-update

# リファクタリング
git switch master && git pull origin master
git switch -c refactor/F-002-search-query
```

## 重要なルール
- **GitHub Flow**: masterブランチから必ず分岐
- **master最新化**: ブランチ作成前に `git pull origin master` を実行
- **直接コミット禁止**: masterブランチへの直接コミットは行わない
