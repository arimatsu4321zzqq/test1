# DESIGN.md

<!-- Stitch design.md フォーマットに準拠したデザインシステム定義書。
セクションは不要であれば省略可能だが、記載する場合は以下の順序を維持すること。-->

## Overview

<!-- プロジェクトのデザインの全体的な印象・個性を記述する。
- トーン: プロフェッショナル、カジュアル、ミニマル、豊かなど
- 密度: 情報量が多い / 余白を重視する
- 特徴的な方針（例: アクセシビリティ優先、ダークモード対応など）
特定のトークンが当てはまらない場合に、エージェントが高レベルの判断をするための指針となる。-->

## Colors

<!-- 主要カラーパレットを定義する。各色はHEXと用途ロールを明記すること。
エージェントはこれらのベース値から surface, on-primary, error, outline 等の
Material color role に準拠した派生色を自動生成する。-->

- **Primary** (`#xxxxxx`): CTAs、アクティブ状態、主要なインタラクティブ要素
- **Secondary** (`#xxxxxx`): サポートアクション、チップ、トグル状態
- **Tertiary** (`#xxxxxx`): アクセントハイライト、バッジ、装飾要素
- **Neutral** (`#xxxxxx`): 背景、サーフェス、非彩色UI要素

## Typography

<!-- フォントファミリーとタイポグラフィ階層における各役割を定義する。
同一ファミリーの使用は統一感を、異なるファミリーの組み合わせは視覚的なコントラストを生む。
エージェントはこの関係性をデザイン全体に意図的に反映する。-->

- **Headline Font**: [フォント名]
- **Body Font**: [フォント名]
- **Label Font**: [フォント名]

<!-- ウェイト・サイズ・スタイルの指針を記述する。例:
Headlines use semi-bold weight. Body text uses regular weight at 14–16px.
Labels use medium weight at 12px with uppercase for section headers. -->

## Elevation

<!-- デザインが深さ・階層をどのように表現するかを定義する。
シャドウを使う場合: スプレッド・ブラー・色・適用コンポーネントを指定する。
フラットな場合: 代替手段（ボーダーコントラスト・サーフェスカラーの変化など）を明記する。-->

## Components

<!-- コンポーネントのスタイル指針を記述する。プロジェクトに関係するものに絞って記載する。

| コンポーネント | 指定すべき内容 |
|--------------|--------------|
| Buttons | バリアント（primary/secondary/tertiary）、サイズ、padding、角丸、状態 |
| Chips | 選択・フィルター・アクションバリアント |
| Lists | アイテムスタイル、仕切り、leading/trailing要素 |
| Inputs | テキストフィールド、ラベル、ヘルパーテキスト、エラー状態 |
| Checkboxes | checked/unchecked/indeterminate 状態 |
| Radio buttons | selected/unselected 状態 |
| Tooltips | 配置、色、タイミング |
| Cards | elevation、ボーダー、角丸 |
-->

- **Buttons**: [角丸、プライマリの塗り、セカンダリのスタイル]
- **Inputs**: [ボーダー、背景、padding]
- **Cards**: [elevation、ボーダー、角丸]

## Do's and Don'ts

<!-- デザインの一貫性を保つための実践的なガイドラインと落とし穴。
エージェントが生成時に守るべきガードレールとなる。-->

- Do [推奨事項]
- Don't [禁止事項]
