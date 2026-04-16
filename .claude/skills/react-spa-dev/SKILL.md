---
name: react-spa-dev
description: >-
  React/TypeScript SPA開発。Vite、Axios/fetch、React Router（ルーティング専用）、
  TailwindCSS v4を使用。
  Reactコンポーネント作成、ページ実装、フック実装、
  ルーティング設定、React実装、SPA開発、フロントエンド開発時に使用。
  「コンポーネント作って」「ページ実装して」「フック作って」
  「ルーティング設定」「React実装」「SPA開発」「フロントエンド実装」等のリクエストや、
  既存Reactプロジェクトへの機能追加・修正時にも必ず使用すること。
---

# React SPA Development

React/TypeScriptを使用したSPA（Single Page Application）開発ガイド。

## 技術スタック

| カテゴリ | 技術 |
|---------|------|
| React | ^19.x |
| TypeScript | ~5.x |
| ビルド | Vite ^6.x |
| ルーティング | React Router ^7.x |
| HTTP | Axios / fetch API |
| CSS | TailwindCSS ^4 |
| Linter | Biome |
| エラーバウンダリ | react-error-boundary |
| トースト | react-hot-toast |
| 日付 | date-fns |

## 制約

### 厳守（変更不可）

- **Vite必須**: ビルドツールはViteを使用
  - **Why:** 高速なHMRとESモジュールベースの開発体験を確保するため
- **HTTP通信**: API通信はAxiosまたはfetch APIを使用。他のHTTPライブラリは使用しない
  - **Why:** プロジェクト全体で統一された通信方式を維持し、インターセプターやエラーハンドリングを一元管理するため
- **React Router = ルーティング専用**: ページ遷移・URLマッチングのみに使用。`loader`/`action`等のデータ取得機能は使用しない
  - **Why:** データ取得をカスタムフック（Axios）に統一することで、ルーティングとデータ層の責務を分離し、テスタビリティを確保する
- **サーバーコンポーネント禁止**: Client-side SPAのみ。React Server Components・SSR・SSGは使用しない
  - **Why:** Client-side SPA構成を前提としており、SSR/SSGの複雑性を排除してシンプルなアーキテクチャを維持する
- **TailwindCSS統一**: インラインスタイル・CSS-in-JSは禁止
  - **Why:** スタイリング手法を統一し一貫性と保守性を確保する。CSS-in-JSはランタイムコストがあり、インラインスタイルは再利用性が低い
- **関数コンポーネント**: クラスコンポーネントは使用しない
  - **Why:** React HooksとReact Compilerの恩恵を最大限に受けるため。クラスコンポーネントはReact Compilerの最適化対象外
- **forwardRef禁止**: React 19では`ref`は通常のpropsとして渡す。`forwardRef`は使用しない
  - **Why:** React 19でrefは通常のpropsとして渡せるようになり、forwardRefは不要な抽象化レイヤーとなる
- **SEOはReact 19ネイティブ**: `<title>`, `<meta>`, `<link>`をコンポーネント内に直接記述。`react-helmet-async`は使用しない
  - **Why:** React 19の組み込みメタデータ機能で十分であり、外部依存を不要にする

### 推奨（標準パターン）

- **実装順序**: `types → utils/hooks → components → pages`
  - **Why:** 依存の方向に沿って実装することで、各ステップでインポートエラーなく動作確認できる
- **カスタムフック分離**: API呼び出しはカスタムフックに分離し、loading/error状態を内部管理
  - **Why:** コンポーネントからデータ取得ロジックを分離し、再利用性とテスタビリティを向上させる
- **統一エラーハンドリング**: `useErrorHandler` + `errorRouter` + `useToast`
  - **Why:** エラー処理を一元化することで、ユーザーへのフィードバックとエラー時のリダイレクトが一貫する
- **コード分割**: `React.lazy` + `Suspense`でページ単位の遅延読み込み
  - **Why:** 初期バンドルサイズを抑え、ページ遷移時に必要なコードのみを読み込む
- **React Compiler**: 自動メモ化により手動の`memo`/`useMemo`/`useCallback`は原則不要
  - **Why:** 自動メモ化により手動最適化の負担を削減し、パフォーマンス問題を構造的に防ぐ
- **Biome**: リンター・フォーマッターとして推奨
  - **Why:** ESLint + Prettierの2ツール構成より高速で設定がシンプル

### 自由（状況に応じて判断）

- 状態管理（Context API / Zustand / Jotai等）
- フォームライブラリ（React Hook Form等）
- 認証プロバイダー（Clerk / Auth0等）
- テストフレームワーク（Vitest / Testing Library等）

## ディレクトリ構造

```
frontend/src/
├── assets/              # 静的アセット
├── components/
│   ├── guards/          # AuthGuard等
│   ├── layout/          # MainLayout, DashboardLayout
│   ├── ui/              # 共通UIコンポーネント
│   ├── modal/           # モーダル系
│   └── form/            # フォーム系
├── consts/              # 定数
├── contexts/            # React Context
├── hooks/               # useAuthAxios, useErrorHandler等
├── lib/                 # 外部ライブラリラッパー
├── pages/               # ルート単位のページ（リソース別サブディレクトリ）
├── styles/              # グローバルスタイル
├── types/               # 型定義
└── utils/               # customAxios, errorRouter, logger
```

## 統一エラーハンドリングフロー

```
カスタムフック → ページコンポーネント → useErrorHandler → errorRouter
(loading/error管理)  (handleError呼出)    (判定・処理)     (リダイレクト/トースト)
```

## リファレンスガイド

作業内容に応じて必要なリファレンスだけを読む。全部読む必要はない。

| やりたいこと | 読むファイル |
|-------------|-------------|
| プロジェクト新規作成・Vite + TailwindCSS v4セットアップ | [references/setup.md](references/setup.md) |
| カスタムフック・ページ実装・エラーハンドリング・ルーティング | [references/core-patterns.md](references/core-patterns.md) |
| React 19新機能（useActionState、useOptimistic、use()、メタデータ） | [references/react19.md](references/react19.md) |
| ユーティリティ・型定義（useNumericParam、useToast、logger、customAxios等） | [references/utilities.md](references/utilities.md) |
| レイアウト・ガード・main.tsx（AuthGuard、MainLayout、Loading） | [references/components.md](references/components.md) |
| パフォーマンス・セキュリティ・アンチパターン | [references/best-practices.md](references/best-practices.md) |
| テスト計画書 → テストコード変換 | [references/testing.md](references/testing.md) |
| TailwindCSS v4規約・Biome設定・命名規則 | [conventions.md](conventions.md) |

**複数の作業を同時に行う場合**（例: セットアップ + ページ実装）は、該当する複数のリファレンスを読む。
