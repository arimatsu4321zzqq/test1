---
name: fastapi-dev
description: >-
  FastAPIによるバックエンドAPI開発。Raw SQL（SQLAlchemy text()）、
  Pydantic v2バリデーション、JWT認証を使用。
  REST APIエンドポイント実装、CRUD操作、認証処理、
  FastAPI実装、API開発、Pythonバックエンド開発時に使用。
  「API作って」「エンドポイント追加して」「バックエンド実装」
  「CRUDを作って」「Python APIサーバー」「FastAPI実装」「API開発」等のリクエストや、
  既存FastAPIプロジェクトへの機能追加・修正時にも必ず使用すること。
---

# FastAPI Development

## 技術スタック

| カテゴリ | バージョン |
|---------|-----------|
| Python | 3.13+（3.10以上必須） |
| FastAPI | 0.135+ |
| Pydantic / pydantic-settings | 2.0+ |
| SQLAlchemy | 2.0+（Raw SQL用） |
| Linter | ruff |

## 制約

### 厳守（変更不可）

- **Raw SQLのみ**: `sqlalchemy.text()`で全クエリを記述。ORMモデル定義（`DeclarativeBase`, `mapped_column`）は禁止
  - **Why:** クエリの透明性とパフォーマンス制御を確保するため。ORMの暗黙的なクエリ生成はデバッグを困難にし、N+1問題等の性能劣化を招きやすい
- **パラメータバインディング必須**: `:param`形式 + dict。f-stringやformat()でのSQL構築は禁止
  - **Why:** SQLインジェクション防止。動的なSQL構築はセキュリティホールの温床になる
- **Pydantic Settings必須**: 環境変数は`pydantic-settings`で管理。`os.getenv()`は禁止
  - **Why:** 型安全性とバリデーションを確保するため。`os.getenv()`は常にstr|Noneを返し、型変換やデフォルト値管理が煩雑になる
- **設定はDIで注入**: `Depends(get_settings)`を使用。設定のグローバル変数化は禁止
  - **Why:** テスト時に`dependency_overrides`でオーバーライドできるようにするため。グローバル変数化するとテスト分離が困難になる
- **Content-Type厳密チェック**: FastAPI 0.132+でデフォルト有効。JSONリクエストに`Content-Type: application/json`が必須。レガシークライアント対応時は`FastAPI(strict_content_type=False)`で無効化可

### 推奨（標準パターン）

- **3層アーキテクチャ**: schemas / cruds / routers（+ core, db）
  - **Why:** 各層の責務を分離し、テスタビリティと可読性を確保する
- **実装順序**: `core/config.py → db/session.py → schemas → cruds → routers → main.py`
  - **Why:** 依存の方向に沿って実装することで、各ステップでインポートエラーなく動作確認できる
- **Annotated型エイリアス**: `DbSession = Annotated[Session, Depends(get_db)]`
  - **Why:** 型ヒントと依存性注入を一箇所で定義し、全ルーターで再利用する。エディタの型推論も向上する
- **同期/非同期の統一**: 1サービス内で`def`と`async def`を混在させない
  - **Why:** 混在させるとスレッドプール枯渇やイベントループブロッキングのリスクがある

### 自由（状況に応じて判断）

- エラーレスポンス形式
- ミドルウェア構成
- テスト構成
- ページネーション戦略

## ディレクトリ構造

```
<project_root>/
├── main.py                  # エントリーポイント
├── core/
│   ├── config.py            # Pydantic Settings（他に依存しない）
│   └── dependencies.py      # get_settings(), SettingsDep
├── db/
│   └── session.py           # engine, SessionLocal, get_db(), DbSession
├── schemas/                 # Pydanticモデル（単数形: user.py）
├── cruds/                   # ビジネスロジック + Raw SQL（単数形: user.py）
├── routers/                 # エンドポイント（単数形: user.py）
├── utils/                   # 認証等（auth.py）
└── tests/
```

**依存の方向**:
- `core/config.py` → 他に依存しない（循環インポート回避）
- `db/session.py` → `core/config.py`のみに依存
- `cruds/` → `db/`, `schemas/`に依存
- `routers/` → `cruds/`, `schemas/`に依存
- `main.py` → `routers/`に依存

## リファレンスガイド

作業内容に応じて必要なリファレンスだけを読む。全部読む必要はない。

| やりたいこと | 読むファイル |
|-------------|-------------|
| プロジェクト新規作成・初期セットアップ | [references/setup.md](references/setup.md) |
| エンドポイント追加（schemas/cruds/routers） | [references/endpoint-patterns.md](references/endpoint-patterns.md) |
| 認証の実装 | [references/auth.md](references/auth.md)（Clerk認証の場合は clerk-auth スキル参照） |
| 非同期処理・外部API呼び出し | [references/async.md](references/async.md) |
| テスト作成 | [references/testing.md](references/testing.md) |
| テスト計画書 → テストコード変換 | [references/testing-patterns.md](references/testing-patterns.md) |
| 命名規則・ruff設定の確認 | [conventions.md](conventions.md) |

**複数の作業を同時に行う場合**（例: 新規プロジェクト作成 + エンドポイント実装）は、該当する複数のリファレンスを読む。
