# React SPA — プロジェクトセットアップ

## Vite + TailwindCSS v4 設定

### インストール

```bash
# TailwindCSS v4 + Viteプラグイン
npm install tailwindcss @tailwindcss/vite
```

### vite.config.ts

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";
import path from "path";

export default defineConfig({
  plugins: [
    tailwindcss(),  // TailwindCSS v4 Viteプラグイン
    react(),
  ],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
});
```

### src/styles/index.css

```css
/* TailwindCSS v4: 単一のimportで完結 */
@import "tailwindcss";

/* カスタムテーマ設定（オプション） */
@theme {
  --color-primary: oklch(0.7 0.15 250);
  --color-secondary: oklch(0.6 0.1 200);
}

/* カスタムユーティリティ（オプション） */
@utility container-center {
  margin-inline: auto;
  padding-inline: 1rem;
  max-width: 80rem;
}
```

### v4での変更点まとめ

| 項目 | v3 | v4 |
|------|----|----|
| インストール | `tailwindcss postcss autoprefixer` | `tailwindcss @tailwindcss/vite` |
| 設定ファイル | `tailwind.config.js` | CSS内の`@theme`ディレクティブ |
| CSSインポート | `@tailwind base/components/utilities` | `@import "tailwindcss"` |
| PostCSS | 必須（`postcss-import`, `autoprefixer`） | 不要（Viteプラグインに統合） |

詳細なユーティリティ名の変更は[conventions.md](../conventions.md#v3--v4-変更点)を参照。
