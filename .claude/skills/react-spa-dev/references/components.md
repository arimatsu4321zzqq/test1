# React SPA — コンポーネント・レイアウト

## 目次

- [AuthGuard](#authguard認証ガード)
- [MainLayout](#mainlayouterror-boundary付き)
- [Loading](#loadingローディング画面)
- [main.tsx 完全実装例](#maintsx-完全実装例)

---

## AuthGuard（認証ガード）

認証プロバイダー（Clerk等）に依存しない汎用インターフェース。`useAuthCheck`フックの実装は認証プロバイダーごとに異なる。Clerk使用時は **clerk-auth** スキルの [references/frontend.md](../../clerk-auth/references/frontend.md) を参照。

```typescript
// components/guards/AuthGuard.tsx
import type { ReactNode } from "react";
import { Navigate } from "react-router";
import useAuthCheck from "@/hooks/useAuthCheck";
import Loading from "@/components/ui/Loading";

interface AuthGuardProps {
  children: ReactNode;
}

/**
 * 認証ガードコンポーネント
 * 認証されていないユーザーをログインページへリダイレクト
 *
 * useAuthCheckの戻り値インターフェース:
 *   isAuthenticated: boolean
 *   isLoading: boolean
 *   userId: string | null
 *   isAuthProviderLoaded: boolean
 */
export const AuthGuard = ({ children }: AuthGuardProps) => {
  const { isAuthenticated, isLoading, userId, isAuthProviderLoaded } = useAuthCheck();

  if (!isAuthProviderLoaded || isLoading) {
    return <Loading />;
  }

  if (!userId || !isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return <>{children}</>;
};
```

## MainLayout（Error Boundary付き）

```typescript
import { Outlet } from "react-router";
import { ErrorBoundary, type FallbackProps } from "react-error-boundary";
import { Toaster } from "react-hot-toast";
import { logger } from "@/utils/logger";

/**
 * エラー発生時のフォールバックUI
 */
const ErrorFallback = ({ error, resetErrorBoundary }: FallbackProps) => {
  const isDevelopment = import.meta.env.DEV;

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50 p-4">
      <div className="max-w-md w-full bg-white rounded-lg shadow-lg p-6">
        <h1 className="text-xl font-bold text-gray-900 text-center mb-2">
          エラーが発生しました
        </h1>
        {isDevelopment && (
          <pre className="text-xs text-red-700 whitespace-pre-wrap mb-4">
            {error.message}
          </pre>
        )}
        <button
          onClick={resetErrorBoundary}
          className="w-full px-4 py-2 bg-blue-600 text-white rounded-sm hover:bg-blue-700"
        >
          再試行
        </button>
      </div>
    </div>
  );
};

/**
 * メインレイアウトコンポーネント
 * ErrorBoundary、Toaster、認証プロバイダーを含む
 */
const MainLayout = () => {
  const handleError = (error: Error, info: { componentStack?: string | null }) => {
    logger.error("ErrorBoundaryがエラーをキャッチしました:", {
      error,
      componentStack: info.componentStack,
    });
  };

  return (
    <ErrorBoundary FallbackComponent={ErrorFallback} onError={handleError}>
      <Toaster position="top-right" />
      <Outlet />
    </ErrorBoundary>
  );
};

export default MainLayout;
```

## Loading（ローディング画面）

```typescript
interface LoadingProps {
  isShow?: boolean;
}

/**
 * ローディング画面コンポーネント
 */
const Loading = ({ isShow = true }: LoadingProps) => {
  if (!isShow) return null;

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600" />
    </div>
  );
};

export default Loading;
```

## main.tsx 完全実装例

```typescript
import { StrictMode, lazy, Suspense } from "react";
import { createRoot } from "react-dom/client";
import { createBrowserRouter, RouterProvider } from "react-router";

import MainLayout from "./components/layout/MainLayout";
import DashboardLayout from "./components/layout/DashboardLayout";
import Loading from "./components/layout/Loading";
import { AuthGuard } from "./components/guards/AuthGuard";

// エラーページは即座にロード
import NotFound from "./pages/NotFound";
import InternalError from "./pages/InternalError";
import Forbidden from "./pages/Forbidden";

// 通常ページは遅延ロード
const Index = lazy(() => import("./pages/Index"));
const Login = lazy(() => import("./pages/Login"));
const Register = lazy(() => import("./pages/Register"));
const ResourcesList = lazy(() => import("./pages/resources/List"));
const ResourcesNew = lazy(() => import("./pages/resources/New"));
const ResourcesDetail = lazy(() => import("./pages/resources/Detail"));
const ResourcesEdit = lazy(() => import("./pages/resources/Edit"));

import "./styles/index.css";

const routes = createBrowserRouter([
  {
    element: <MainLayout />,
    errorElement: <InternalError />,
    children: [
      // 公開ページ
      {
        index: true,
        element: (
          <Suspense fallback={<Loading />}>
            <Index />
          </Suspense>
        ),
      },
      {
        path: "login",
        element: (
          <Suspense fallback={<Loading />}>
            <Login />
          </Suspense>
        ),
      },
      {
        path: "register",
        element: (
          <Suspense fallback={<Loading />}>
            <Register />
          </Suspense>
        ),
      },

      // 認証必須ページ
      {
        element: (
          <AuthGuard>
            <DashboardLayout />
          </AuthGuard>
        ),
        children: [
          {
            path: "resources",
            children: [
              {
                index: true,
                element: (
                  <Suspense fallback={<Loading />}>
                    <ResourcesList />
                  </Suspense>
                ),
              },
              {
                path: "new",
                element: (
                  <Suspense fallback={<Loading />}>
                    <ResourcesNew />
                  </Suspense>
                ),
              },
              {
                path: ":id",
                element: (
                  <Suspense fallback={<Loading />}>
                    <ResourcesDetail />
                  </Suspense>
                ),
              },
              {
                path: ":id/edit",
                element: (
                  <Suspense fallback={<Loading />}>
                    <ResourcesEdit />
                  </Suspense>
                ),
              },
            ],
          },
        ],
      },
    ],
  },

  // エラーページ
  { path: "/forbidden", element: <Forbidden /> },
  { path: "/internalerror", element: <InternalError /> },
  { path: "*", element: <NotFound /> },
]);

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <RouterProvider router={routes} />
  </StrictMode>
);
```
