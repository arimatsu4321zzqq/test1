---
paths:
  # サービスディレクトリ追加時にここにパスを追加する
  # - "<service>/**/*"
  # - "<service>/tests/**/*"
  - "lib/**/*"
  - "app/**/*"
  - "**/*.test.*"
  - "**/*.spec.*"
  - "**/test_*.py"
  - "**/tests/**/*"
  - "**/e2e/**/*"
---

# テスト基本方針

## テストピラミッドと担当

| テストレベル | ID形式 | 仕様書 | 実装担当 |
|-------------|--------|--------|---------|
| 単体テスト | T-XXX（機能内） | `features/F-XXX/test-plan.md` | メインエージェントが直接実装 |
| 結合テスト | INT-XXX（グローバル） | `specs/integration-test.md` | メインエージェントが直接実装 |
| E2Eテスト | E2E-XXX（グローバル） | `specs/e2e-test.md` | `@e2e-playwright` に委譲 |

- 単体・結合テストは実装コードと同じセッションで直接書く。サブエージェントへの委譲は不要
- E2Eテストのみ `@e2e-playwright` に委譲する（Playwright MCPのコンテキストコスト隔離のため）
- テスト設計（テスト計画書の作成）は `/sdd-testing` スキルを使用する

## テストを書くタイミング

- 機能実装の直後に、対応する単体テストを書く
- （任意）複数機能の連携が実装できた段階で、結合テストを書く
- （任意）UI実装が完了し画面操作フローが確認できる段階で、E2Eテスト設計を行い `@e2e-playwright` に委譲する
- テスト計画書（test-plan.md）が存在する場合は、そのテストケースに対応するコードを実装する
- テスト計画書が存在しない場合は、実装コードから直接テストを書いてよい（後から `/sdd-reverse` で計画書を補完可能）

## トレーサビリティ

テスト関数の先頭行にIDコメントを付与する。コメント形式・コード例は `.claude/rules/coding-standards.md` の「仕様トレーサビリティ」セクションを参照。

## テスト実行

### テスト実行コマンド

テスト実行コマンドはプロジェクトの技術スタックに依存する。以下のファイルから使用フレームワークを検出し、該当する技術スタック skill の testing reference に記載されたコマンドを使用する:

| 検出ファイル | 技術スタック例 |
|------------|--------------|
| `pyproject.toml` / `requirements.txt` | Python（pytest 等） |
| `package.json` / `vitest.config.*` / `jest.config.*` | TypeScript/JavaScript（Vitest, Jest 等） |
| `go.mod` | Go（go test） |
| `composer.json` | PHP（PHPUnit 等） |

### 特定IDの実行

テストIDを指定して実行する構文は、フレームワークごとに異なる。各技術スタック skill の testing reference を参照すること。

### 結合テストの分離

結合テストには、テストフレームワークのマーカー/タグ機能を使用して単体テストと分離実行可能にする。具体的な設定方法は技術スタック skill の testing reference を参照。

## テスト結果 → 計画書ステータス更新

テスト実行後、対応するテスト計画書のステータス列を更新する:

| テスト結果 | 更新後ステータス |
|-----------|---------------|
| PASSED | `合格` |
| FAILED / ERROR | `不合格` |
| 未実行（詳細未生成等） | `未実施` のまま |

### 更新対象

| テストレベル | 更新ファイル | 更新セクション |
|------------|------------|--------------|
| 単体テスト | `specs/features/{F-ID}-*/test-plan.md` | Section 2 テストケース一覧 |
| 結合テスト | `specs/integration-test.md` | Section 3 テストケース一覧 |
| E2Eテスト | `specs/e2e-test.md` | Section 3 テストケース一覧 |

## テストコード配置

| テストレベル | 配置先 |
|------------|--------|
| 単体テスト（BE） | `{backend}/tests/{F-ID}/` |
| 単体テスト（FE） | `{frontend}/src/tests/{F-ID}/` |
| 結合テスト | `{backend}/tests/integration/` |
| E2Eテスト | `{frontend}/e2e/` または `{backend}/tests/e2e/` |

ファイル命名パターン（`test_*.py`, `*.spec.ts`, `*_test.go` 等）はプロジェクトの技術スタックに従う。

## 実装パターンの参照

テストコードの実装パターン（モック戦略・フィクスチャ設計・フレームワーク別の書き方）は2段階で参照する:

1. **設計パターン**（言語非依存）: `.claude/skills/sdd-testing/references/patterns/` 配下
   - 単体テスト: `patterns/unit.md`
   - 結合テスト: `patterns/integration.md`
   - E2Eテスト設計: `patterns/e2e-design.md`
   - モック戦略: `patterns/mocking.md`
   - フィクスチャ設計: `patterns/fixtures.md`

2. **実装パターン**（フレームワーク固有）: 技術スタック skill の testing reference
   - 各パターンファイル末尾の「実装パターンの参照先」セクションを参照
