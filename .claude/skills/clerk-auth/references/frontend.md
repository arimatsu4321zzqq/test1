# Clerk Auth — フロントエンド実装

## 目次

- [パッケージインストール](#パッケージインストール)
- [ClerkProvider](#clerkprovidermaintsx)
- [Showコンポーネント](#showコンポーネントcore-3)
- [useAuthCheck](#useauthcheckclerk版)
- [useAuthAxios](#useauthaxiosclerk認証トークン付きaxios)
- [AuthGuard](#authguard)
- [ログイン/サインアップページ](#ログインサインアップページ)
- [ルーティング設定例](#ルーティング設定例)
- [主要フック一覧](#主要フック一覧)

---

## パッケージインストール

```bash
npm install @clerk/react
```

> **注意**: `@clerk/clerk-react`は非推奨。Core 3で`@clerk/react`にリネームされた。

## ClerkProvider（main.tsx）

```typescript
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { ClerkProvider } from "@clerk/react";
import { RouterProvider } from "react-router";
import { routes } from "./routes";
import "./styles/index.css";

// Core 3: VITE_CLERK_PUBLISHABLE_KEY から自動検出される
// 明示的に渡す場合は以下:
const PUBLISHABLE_KEY = import.meta.env.VITE_CLERK_PUBLISHABLE_KEY;

if (!PUBLISHABLE_KEY) {
  throw new Error("Missing VITE_CLERK_PUBLISHABLE_KEY");
}

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <ClerkProvider
      publishableKey={PUBLISHABLE_KEY}
      afterSignOutUrl="/"
    >
      <RouterProvider router={routes} />
    </ClerkProvider>
  </StrictMode>
);
```

## Showコンポーネント（Core 3）

Core 3で`<SignedIn>`/`<SignedOut>`/`<Protect>`が`<Show>`に統合された。

`when` propの型: `'signed-in' | 'signed-out' | { role: string } | { permission: string } | { plan: string } | { feature: string } | (has) => boolean`

```typescript
import { Show, SignInButton, SignUpButton, UserButton } from "@clerk/react";

export default function Header() {
  return (
    <header className="flex items-center justify-between px-6 py-4">
      <h1 className="text-xl font-bold">App</h1>
      <nav>
        <Show when="signed-out">
          <div className="flex gap-3">
            <SignInButton />
            <SignUpButton />
          </div>
        </Show>
        <Show when="signed-in">
          <UserButton />
        </Show>
      </nav>
    </header>
  );
}
```

### パーミッションベースの表示制御

```typescript
import { Show } from "@clerk/react";

export function AdminSection() {
  return (
    <Show
      when={{ permission: "org:admin:access" }}
      fallback={<p className="text-gray-500">アクセス権限がありません</p>}
    >
      <AdminPanel />
    </Show>
  );
}
```

## useAuthCheck（Clerk版）

```typescript
// hooks/useAuthCheck.ts
import { useAuth, useUser } from "@clerk/react";

interface AuthCheckResult {
  isAuthenticated: boolean;
  isLoading: boolean;
  userId: string | null;
  orgId: string | null;
  orgRole: string | null;
  isAuthProviderLoaded: boolean;
}

/**
 * Clerk認証状態チェックフック
 * AuthGuardコンポーネントで使用
 */
const useAuthCheck = (): AuthCheckResult => {
  const { isLoaded: isAuthLoaded, isSignedIn, userId, orgId, orgRole } = useAuth();
  const { isLoaded: isUserLoaded } = useUser();

  return {
    isAuthenticated: !!isSignedIn,
    isLoading: !isAuthLoaded || !isUserLoaded,
    userId: userId ?? null,
    orgId: orgId ?? null,
    orgRole: orgRole ?? null,
    isAuthProviderLoaded: isAuthLoaded,
  };
};

export default useAuthCheck;
```

## useAuthAxios（Clerk認証トークン付きAxios）

```typescript
// hooks/useAuthAxios.ts
import { useMemo } from "react";
import { useAuth } from "@clerk/react";
import axios, { type AxiosInstance } from "axios";
import { logger } from "@/utils/logger";

/**
 * Clerk認証トークン付きAxiosインスタンスを提供するフック
 * APIリクエスト時に自動でAuthorizationヘッダーを付与
 */
const useAuthAxios = (): AxiosInstance => {
  const { getToken } = useAuth();

  const authAxios = useMemo(() => {
    const instance = axios.create({
      baseURL: import.meta.env.VITE_API_URL,
      timeout: 10000,
    });

    instance.interceptors.request.use(
      async (config) => {
        try {
          const token = await getToken();
          if (token) {
            config.headers.Authorization = `Bearer ${token}`;
          }
        } catch (error) {
          // Core 3: オフライン時にClerkOfflineErrorがスローされる
          logger.error("トークン取得エラー:", error);
        }
        return config;
      },
      (error) => Promise.reject(error)
    );

    instance.interceptors.response.use(
      (response) => response,
      (error) => {
        logger.error("API Error:", error);
        return Promise.reject(error);
      }
    );

    return instance;
  }, [getToken]);

  return authAxios;
};

export default useAuthAxios;
```

## AuthGuard

```typescript
// components/guards/AuthGuard.tsx
import type { ReactNode } from "react";
import { Navigate } from "react-router";
import useAuthCheck from "@/hooks/useAuthCheck";
import Loading from "@/components/ui/Loading";

interface AuthGuardProps {
  children: ReactNode;
  requiredPermission?: string;
}

export const AuthGuard = ({ children, requiredPermission }: AuthGuardProps) => {
  const { isAuthenticated, isLoading, userId, isAuthProviderLoaded } = useAuthCheck();

  if (!isAuthProviderLoaded || isLoading) {
    return <Loading />;
  }

  if (!userId || !isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  // パーミッションチェック（Organization使用時）
  if (requiredPermission) {
    return (
      <PermissionGuard permission={requiredPermission}>
        {children}
      </PermissionGuard>
    );
  }

  return <>{children}</>;
};
```

### PermissionGuard（RBAC）

```typescript
// components/guards/PermissionGuard.tsx
import type { ReactNode } from "react";
import { useAuth } from "@clerk/react";

interface PermissionGuardProps {
  children: ReactNode;
  permission: string;
  fallback?: ReactNode;
}

export const PermissionGuard = ({
  children,
  permission,
  fallback = <p>アクセス権限がありません</p>,
}: PermissionGuardProps) => {
  const { has } = useAuth();

  if (!has?.({ permission })) {
    return <>{fallback}</>;
  }

  return <>{children}</>;
};
```

## ログイン/サインアップページ

```typescript
// pages/auth/Login.tsx
import { SignIn } from "@clerk/react";

export default function Login() {
  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <SignIn
        routing="path"
        path="/login"
        signUpUrl="/register"
        fallbackRedirectUrl="/dashboard"
      />
    </div>
  );
}
```

```typescript
// pages/auth/Register.tsx
import { SignUp } from "@clerk/react";

export default function Register() {
  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <SignUp
        routing="path"
        path="/register"
        signInUrl="/login"
        fallbackRedirectUrl="/dashboard"
      />
    </div>
  );
}
```

## ルーティング設定例

```typescript
// routes.tsx
import { lazy } from "react";
import { createBrowserRouter } from "react-router";
import { AuthGuard } from "@/components/guards/AuthGuard";
import MainLayout from "@/components/layout/MainLayout";

const Dashboard = lazy(() => import("@/pages/dashboard/Index"));
const Login = lazy(() => import("@/pages/auth/Login"));
const Register = lazy(() => import("@/pages/auth/Register"));

export const routes = createBrowserRouter([
  // 認証不要ルート
  { path: "/login", element: <Login /> },
  { path: "/register", element: <Register /> },

  // 認証必須ルート
  {
    element: (
      <AuthGuard>
        <MainLayout />
      </AuthGuard>
    ),
    children: [
      { path: "/dashboard", element: <Dashboard /> },
    ],
  },
]);
```

## 主要フック一覧

| フック | 用途 |
|--------|------|
| `useAuth()` | 認証状態、getToken()、has()、signOut()、orgId/orgRole |
| `useUser()` | ユーザーオブジェクト、プロフィールデータ |
| `useClerk()` | Clerkインスタンスへのアクセス |
| `useSignIn()` | サインインフロー制御 |
| `useSignUp()` | サインアップフロー制御 |
| `useSession()` | 現在のセッションデータ |
| `useSessionList()` | 複数セッション管理 |
| `useOrganization()` | 組織データ |
| `useOrganizationList()` | 複数組織の管理 |
| `useReverification()` | 再認証フロー |

Core 3で追加されたBilling系フック（`useCheckout`, `usePlans`, `useSubscription`等）は課金機能使用時のみ関連。
