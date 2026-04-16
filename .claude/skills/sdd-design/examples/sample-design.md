# DESIGN.md

<!-- Stitch design.md フォーマットに準拠したデザインシステム定義書。
セクションは不要であれば省略可能だが、記載する場合は以下の順序を維持すること。-->

## Overview

経費管理システムはプロフェッショナルな社内業務ツールとして設計する。

- **トーン**: クリーン・プロフェッショナル・信頼感を重視
- **密度**: 情報量が多い（テーブル・フォームが中心）。余白は機能的に使用し、詰め込みすぎない
- **特徴的な方針**:
  - デスクトップファースト（社内PC利用を主体）
  - データの視認性を最優先。テキスト・数値が読みやすい配色・フォントサイズ
  - アクション（申請・承認・削除）の誤操作を防ぐため、破壊的操作には確認ダイアログを必ず挟む
  - ロールバッジ・ステータスバッジで状態を色で直感的に識別できる

---

## Colors

### ブランドカラー

- **Primary** (`#2563EB`): CTAs（ボタン）、アクティブ状態、主要なインタラクティブ要素。Tailwind `blue-600`
- **Primary Light** (`#DBEAFE`): プライマリの背景バリアント・ホバー状態。Tailwind `blue-100`
- **Secondary** (`#7C3AED`): サポートアクション、チップ、トグル状態。Tailwind `violet-600`
- **Tertiary** (`#0EA5E9`): アクセントハイライト、情報バッジ。Tailwind `sky-500`
- **Neutral** (`#6B7280`): 非アクティブテキスト、補助情報。Tailwind `gray-500`

### セマンティックカラー

- **Success** (`#16A34A`): 承認済み・成功状態。Tailwind `green-600`
- **Warning** (`#D97706`): 保留・注意状態。Tailwind `amber-600`
- **Danger** (`#DC2626`): 削除・差し戻し・エラー状態。Tailwind `red-600`
- **Info** (`#0284C7`): 情報通知。Tailwind `sky-600`

### サーフェスカラー

- **Background** (`#F9FAFB`): ページ背景。Tailwind `gray-50`
- **Surface** (`#FFFFFF`): カード・モーダル・テーブル背景
- **Border** (`#E5E7EB`): ディバイダー・入力枠。Tailwind `gray-200`
- **Text Primary** (`#111827`): 主要テキスト。Tailwind `gray-900`
- **Text Secondary** (`#374151`): 補助テキスト。Tailwind `gray-700`
- **Text Muted** (`#6B7280`): プレースホルダー・注釈。Tailwind `gray-500`

---

## Typography

- **Headline Font**: Inter（`font-sans`、システムフォールバック: `ui-sans-serif, system-ui, -apple-system`）
- **Body Font**: Inter（同上）
- **Label Font**: Inter（同上）

### スタイル指針

- Headlines（ページタイトル・モーダルタイトル）: `font-semibold`、24px（`text-2xl`）または20px（`text-xl`）
- Section Headers: `font-semibold`、18px（`text-lg`）
- Body text: `font-normal`、14px（`text-sm`）。テーブルのセルは`text-sm`で統一
- Labels（フォームラベル・バッジ）: `font-medium`、12〜14px（`text-xs`〜`text-sm`）
- Caption・注釈: `font-normal`、12px（`text-xs`）、`text-gray-500`

---

## Elevation

フラットデザインを基本とし、コンテキストに応じて薄いシャドウとボーダーで階層を表現する。

| レベル | 用途 | 実装 |
|--------|------|------|
| 0 | ページ背景 | `bg-gray-50`（色のみ） |
| 1 | カード・テーブルコンテナ | `bg-white border border-gray-200 rounded-lg` |
| 2 | ドロップダウン・ポップオーバー | `bg-white border border-gray-200 rounded-lg shadow-md` |
| 3 | モーダル・ダイアログ | `bg-white rounded-xl shadow-xl` + オーバーレイ `bg-black/50` |

---

## Components

### Buttons

| バリアント | 用途 | クラス |
|-----------|------|--------|
| Primary | 主要アクション（追加・送信・保存） | `bg-blue-600 hover:bg-blue-700 text-white font-medium px-4 py-2 rounded-lg` |
| Secondary | サブアクション（キャンセル・戻る） | `bg-white border border-gray-300 hover:bg-gray-50 text-gray-700 font-medium px-4 py-2 rounded-lg` |
| Danger | 破壊的操作（削除・差し戻し確認） | `bg-red-600 hover:bg-red-700 text-white font-medium px-4 py-2 rounded-lg` |
| Ghost | インラインアクション（編集） | `text-blue-600 hover:underline font-medium` |

- サイズ: デフォルトは `px-4 py-2`（高さ約36px）
- 処理中: スピナー表示 + `disabled opacity-50 cursor-not-allowed`

### Inputs（テキスト入力・セレクト）

```
border border-gray-300 rounded-lg px-3 py-2 text-sm
focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent
```

- エラー状態: `border-red-500 focus:ring-red-500`
- ラベル: フィールド上部に配置、`text-sm font-medium text-gray-700`
- 必須マーク: ラベル横に `*`（`text-red-500`）
- エラーメッセージ: フィールド直下、`text-xs text-red-600 mt-1`

### Cards（コンテンツコンテナ）

```
bg-white border border-gray-200 rounded-lg
```

- パディング: `p-6`（コンテンツカード）、`p-4`（コンパクト）
- ヘッダーとコンテンツの区切り: `border-b border-gray-200 pb-4 mb-4`

### Tables

- コンテナ: `bg-white border border-gray-200 rounded-lg overflow-hidden`
- ヘッダー行: `bg-gray-50 text-xs font-medium text-gray-500 uppercase tracking-wider`
- データ行: `text-sm text-gray-900 border-b border-gray-100 last:border-0`
- ホバー: `hover:bg-gray-50`

### Badges（ロール・ステータス）

| ラベル | クラス |
|-------|--------|
| 一般ユーザー | `bg-blue-100 text-blue-700 text-xs font-medium px-2.5 py-0.5 rounded-full` |
| 承認者 | `bg-violet-100 text-violet-700 text-xs font-medium px-2.5 py-0.5 rounded-full` |
| 管理者 | `bg-amber-100 text-amber-700 text-xs font-medium px-2.5 py-0.5 rounded-full` |
| 承認済み | `bg-green-100 text-green-700 text-xs font-medium px-2.5 py-0.5 rounded-full` |
| 差し戻し | `bg-red-100 text-red-700 text-xs font-medium px-2.5 py-0.5 rounded-full` |
| 申請済み | `bg-blue-100 text-blue-700 text-xs font-medium px-2.5 py-0.5 rounded-full` |
| 下書き | `bg-gray-100 text-gray-600 text-xs font-medium px-2.5 py-0.5 rounded-full` |

### Toast（通知）

- 成功: `bg-green-50 border border-green-200 text-green-800`
- エラー: `bg-red-50 border border-red-200 text-red-800`
- 情報: `bg-blue-50 border border-blue-200 text-blue-800`
- 配置: 右上固定（`fixed top-4 right-4 z-50`）
- 成功トーストは3秒後に自動消去

---

## Do's and Don'ts

- Do: ロールやステータスは必ずバッジで色を使って識別できるようにする
- Do: 破壊的操作（削除・差し戻し）の前には必ず確認ダイアログを表示する
- Do: フォームの送信中はボタンをdisabledにしてスピナーを表示する
- Do: 一覧テーブルは `text-sm` で統一し、情報密度を保つ
- Do: 金額は右揃えで表示し、通貨記号（&yen;）を付ける
- Don't: モーダル内でさらにモーダルを開かない（ネストは禁止）
- Don't: エラーメッセージを console.error のみで処理しない。必ずUIでユーザーに伝える
- Don't: プライマリカラー（blue-600）を装飾目的で多用しない。アクションの強調に限定する
- Don't: テーブルのセル幅を固定しすぎず、コンテンツに応じて柔軟に伸縮させる
