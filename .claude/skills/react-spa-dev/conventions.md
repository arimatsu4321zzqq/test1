# React/TypeScript Project Conventions

プロジェクト固有の命名規則とフォーマット設定。React/TypeScript一般の規約（camelCase変数、PascalCaseコンポーネント、useState型推論等）はClaudeが既知のため省略。

## ファイル命名

| 対象 | 規則 | 例 |
|------|------|-----|
| コンポーネント | PascalCase | `UserProfile.tsx` |
| ページ | PascalCase | `Index.tsx`, `New.tsx`, `Edit.tsx`, `Detail.tsx` |
| カスタムフック | camelCase + `use` | `useUserData.ts`, `useAuth.ts` |
| ガード | PascalCase + `Guard` | `AuthGuard.tsx` |
| ユーティリティ | camelCase | `customAxios.ts`, `errorRouter.ts` |
| 型定義 | camelCase | `user.ts`, `resource.ts` |
| ディレクトリ | lowercase | `components`, `hooks`, `pages/users` |

## TailwindCSS v4

### クラス順序

```tsx
// レイアウト → サイズ → スペーシング → ビジュアル → 状態
<div className="
  flex items-center justify-between
  w-full h-12
  px-4 py-2 mt-4
  bg-white border rounded-lg shadow-sm
  hover:bg-gray-50 focus:ring-3
">
```

### v3 → v4 変更点

| v3 | v4 | 備考 |
|----|----|----|
| `shadow-sm` | `shadow-xs` | スケール変更 |
| `shadow` | `shadow-sm` | スケール変更 |
| `shadow-md` | `shadow` | スケール変更 |
| `ring` | `ring-3` | デフォルト幅の明示化 |
| `outline-none` | `outline-hidden` | 名称変更 |
| `rounded` | `rounded-sm` | スケール変更 |
| `rounded-sm` | `rounded-xs` | スケール変更 |
| `blur` | `blur-sm` | スケール変更 |
| `!bg-red-500` | `bg-red-500!` | Important末尾に |
| `bg-opacity-50` | `bg-black/50` | opacity modifier形式 |

### Variant Stacking

```tsx
// v4: 左から右に適用（v3は右から左）
<div className="group-hover:*:text-blue-500">
```

### CSSインポート

```css
/* v4 */
@import "tailwindcss";

/* カスタムテーマ（オプション） */
@theme {
  --color-primary: oklch(0.7 0.15 250);
}
```

### 禁止パターン

- インラインスタイル（`style={}`）
- CSS-in-JS（styled-components等）
- v3の非推奨ユーティリティ（`bg-opacity-*`, `flex-shrink-0`, `!prefix`形式）

## React 19 注意事項

### forwardRef の廃止

React 19 では `ref` が通常の props として渡せるため、`forwardRef` は使用しない。

```tsx
// ❌ forwardRef（React 18以前）
const Input = forwardRef<HTMLInputElement, Props>((props, ref) => (
  <input ref={ref} {...props} />
));

// ✅ ref as prop（React 19）
const Input = ({ ref, ...props }: Props & { ref?: React.Ref<HTMLInputElement> }) => (
  <input ref={ref} {...props} />
);
```

### React Compiler による自動メモ化

React Compiler が自動メモ化を行うため、手動の `memo`/`useMemo`/`useCallback` は原則不要。

```tsx
// ❌ 手動メモ化（不要）
const Component = memo(({ data }: Props) => { ... });
const value = useMemo(() => calc(data), [data]);
const handler = useCallback(() => doSomething(id), [id]);

// ✅ そのまま記述（React Compiler が自動最適化）
const Component = ({ data }: Props) => { ... };
const value = calc(data);
const handler = () => doSomething(id);
```

**例外**: React Compiler を導入していないプロジェクトでは、パフォーマンス上の問題が計測で確認された場合のみ手動メモ化を使用する。

## Biome設定

```json
{
  "formatter": {
    "indentStyle": "space",
    "indentWidth": 2,
    "lineWidth": 100
  },
  "linter": {
    "enabled": true,
    "rules": { "recommended": true }
  }
}
```
