# テスト計画書 → テストコード変換パターン（Vitest + Testing Library）

テスト計画書（test-plan.md）のテストケースを Vitest + React Testing Library の実装コードに変換する際のパターン集。

## 単体テスト実装パターン

### 基本構造

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, it, expect, vi } from 'vitest'
import { LoginForm } from '@/components/LoginForm'

describe('F-001: ユーザー認証', () => {
  // F-001:T-006
  it('T-006: 正しい認証情報でログインできる', async () => {
    const user = userEvent.setup()
    const onSubmit = vi.fn()
    render(<LoginForm onSubmit={onSubmit} />)

    // テスト手順
    await user.type(screen.getByLabelText('メールアドレス'), 'user@example.com')
    await user.type(screen.getByLabelText('パスワード'), 'SecurePass1')
    await user.click(screen.getByRole('button', { name: 'ログイン' }))

    // 期待結果
    expect(onSubmit).toHaveBeenCalledWith({
      email: 'user@example.com',
      password: 'SecurePass1',
    })
  })
})
```

### APIモックとの組み合わせ

```tsx
import { http, HttpResponse } from 'msw'
import { server } from '@/tests/mocks/server'

// F-001:T-007
it('T-007: ログイン失敗時にエラーメッセージが表示される', async () => {
  // モック: 401を返す
  server.use(
    http.post('/api/v1/auth/login', () => {
      return HttpResponse.json(
        { error_code: 'INVALID_CREDENTIALS', message: 'メールアドレスまたはパスワードが正しくありません' },
        { status: 401 },
      )
    }),
  )

  const user = userEvent.setup()
  render(<LoginForm />)

  await user.type(screen.getByLabelText('メールアドレス'), 'wrong@example.com')
  await user.type(screen.getByLabelText('パスワード'), 'WrongPass1')
  await user.click(screen.getByRole('button', { name: 'ログイン' }))

  // 期待結果
  expect(await screen.findByText('メールアドレスまたはパスワードが正しくありません')).toBeInTheDocument()
})
```

## 共通セットアップ・フィクスチャ

### ディレクトリ構成

```
{frontend}/
├── src/tests/
│   ├── setup.ts                       # Vitest共通セットアップ
│   ├── mocks/
│   │   ├── handlers.ts                # MSWハンドラ定義
│   │   └── server.ts                  # MSWサーバー設定
│   └── F-001/
│       └── LoginForm.test.tsx
```

### 共通セットアップ

```ts
// src/tests/setup.ts
import '@testing-library/jest-dom'
import { afterAll, afterEach, beforeAll } from 'vitest'
import { server } from './mocks/server'

beforeAll(() => server.listen())
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/tests/setup.ts'],
    globals: true,
  },
})
```

### MSWハンドラ（APIモック）

```ts
// src/tests/mocks/handlers.ts
import { http, HttpResponse } from 'msw'

export const handlers = [
  // 認証API
  http.post('/api/v1/auth/login', async ({ request }) => {
    const body = await request.json() as { email: string; password: string }
    if (body.password === 'SecurePass1') {
      return HttpResponse.json({
        access_token: 'mock-token',
        user: { id: '1', email: body.email, display_name: 'Test User' },
      })
    }
    return HttpResponse.json({ error_code: 'INVALID_CREDENTIALS' }, { status: 401 })
  }),

  // ユーザー情報取得
  http.get('/api/v1/users/me', () => {
    return HttpResponse.json({
      id: '1',
      email: 'user@example.com',
      display_name: 'Test User',
      role: 'employee',
    })
  }),
]
```

```ts
// src/tests/mocks/server.ts
import { setupServer } from 'msw/node'
import { handlers } from './handlers'

export const server = setupServer(...handlers)
```

### テストヘルパー（レンダリング + プロバイダ）

```tsx
// src/tests/helpers/render.tsx
import { render, type RenderOptions } from '@testing-library/react'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { BrowserRouter } from 'react-router-dom'

function createWrapper() {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  })
  return function Wrapper({ children }: { children: React.ReactNode }) {
    return (
      <QueryClientProvider client={queryClient}>
        <BrowserRouter>{children}</BrowserRouter>
      </QueryClientProvider>
    )
  }
}

export function renderWithProviders(ui: React.ReactElement, options?: RenderOptions) {
  return render(ui, { wrapper: createWrapper(), ...options })
}
```

## モック戦略（MSW）

### テスト内での一時的なハンドラ上書き

```tsx
import { server } from '@/tests/mocks/server'
import { http, HttpResponse } from 'msw'

it('サーバーエラー時にエラーメッセージを表示する', async () => {
  server.use(
    http.get('/api/v1/users/me', () => {
      return HttpResponse.json({ message: 'Internal Server Error' }, { status: 500 })
    }),
  )
  // ... テスト実行
})
```

### 時刻の固定（vi.useFakeTimers）

```tsx
import { vi, beforeEach, afterEach } from 'vitest'

beforeEach(() => {
  vi.useFakeTimers()
  vi.setSystemTime(new Date('2026-03-29T09:00:00'))
})

afterEach(() => {
  vi.useRealTimers()
})
```

## テスト関数命名規則

| パターン | 例 |
|---------|-----|
| `it('T-XXX: テスト名', ...)` | `it('T-001: 正常な登録', ...)` |

## テスト実行コマンド

```bash
# 単体テスト（機能単位）
npx vitest run {dir}/src/tests/{F-ID}/

# 特定ID実行
npx vitest run -t "T-001|T-005"

# 全テスト
npx vitest run
```

## テストインフラセットアップチェックリスト

初めてテストを書く際に確認する:

| 確認項目 | 内容 |
|---------|------|
| テストフレームワーク設定 | `vitest.config.ts` |
| 共通セットアップ | `src/tests/setup.ts` |
| テスト用パッケージ | `vitest`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, `msw` |

存在しない場合のみ最小限の設定を生成する。既存の設定がある場合は最優先で尊重する。
