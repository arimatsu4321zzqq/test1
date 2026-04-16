# React SPA — コアパターン

## 目次

- [カスタムフック実装パターン](#カスタムフック実装パターン)
- [ページコンポーネント実装パターン](#ページコンポーネント実装パターン)
- [useErrorHandler](#useerrorhandler)
- [errorRouter](#errorrouter)
- [ルーティング設定](#ルーティング設定react-router-v7)

---

## カスタムフック実装パターン

```typescript
import { useState } from "react";
import useAuthAxios from "@/hooks/useAuthAxios";
import { logger } from "@/utils/logger";

/**
 * リソース管理用カスタムフック
 * loading/error状態を内部で管理
 */
export const useResource = () => {
  const axios = useAuthAxios();
  const [resource, setResource] = useState<Resource | null>(null);
  const [resources, setResources] = useState<Resource[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<Error | null>(null);

  /**
   * リソース一覧を取得
   * @returns 成功時は true、失敗時は false
   */
  const fetchResources = async (): Promise<boolean> => {
    setLoading(true);
    setError(null);
    try {
      const response = await axios.get<Resource[]>("/api/v1/resources");
      setResources(response.data);
      return true;
    } catch (err) {
      const error = err instanceof Error ? err : new Error(String(err));
      logger.error("取得エラー:", error);
      setError(error);
      return false;
    } finally {
      setLoading(false);
    }
  };

  /**
   * リソースを作成
   * @returns 成功時は作成されたリソース、失敗時は null
   */
  const createResource = async (data: CreateResourceData): Promise<Resource | null> => {
    setLoading(true);
    setError(null);
    try {
      const response = await axios.post<{ inserted_id: number }>("/api/v1/resources", data);
      return { id: response.data.inserted_id, ...data } as Resource;
    } catch (err) {
      const error = err instanceof Error ? err : new Error(String(err));
      logger.error("作成エラー:", error);
      setError(error);
      return null;
    } finally {
      setLoading(false);
    }
  };

  return { resource, resources, loading, error, fetchResources, createResource };
};
```

## ページコンポーネント実装パターン

### useActionState パターン（推奨）

React 19 の `useActionState` + Form Actions を使用。loading状態の手動管理が不要。

```typescript
import { useActionState } from "react";
import { useNavigate } from "react-router";
import { useResource } from "@/hooks/useResource";
import { useErrorHandler } from "@/hooks/useErrorHandler";
import { useToast } from "@/hooks/useToast";

/**
 * リソース作成ページ（useActionStateパターン）
 */
export default function ResourceNew() {
  const navigate = useNavigate();
  const { showSuccess } = useToast();
  const { handleError } = useErrorHandler();
  const { createResource } = useResource();

  const [state, submitAction, isPending] = useActionState(
    async (_prev: { error: string | null }, formData: FormData) => {
      const data = {
        name: formData.get("name") as string,
        description: formData.get("description") as string,
      };
      const created = await createResource(data);
      if (created) {
        showSuccess("作成しました");
        navigate(`/resources/${created.id}`);
        return { error: null };
      }
      handleError(new Error("作成に失敗しました"));
      return { error: "リソースの作成に失敗しました" };
    },
    { error: null }
  );

  return (
    <div className="p-4">
      <h1 className="text-2xl font-bold mb-4">リソース作成</h1>
      <form action={submitAction}>
        <input name="name" required className="block mb-2 px-3 py-2 border rounded-sm" />
        <input name="description" className="block mb-4 px-3 py-2 border rounded-sm" />
        {state.error && <p className="text-red-600 mb-2">{state.error}</p>}
        <button
          type="submit"
          disabled={isPending}
          className="px-4 py-2 bg-blue-600 text-white rounded-sm hover:bg-blue-700 disabled:opacity-50"
        >
          {isPending ? "作成中..." : "作成"}
        </button>
      </form>
    </div>
  );
}
```

### 従来パターン（useActionStateを使わない場合）

```typescript
import { useState } from "react";
import { useNavigate } from "react-router";
import { useResource } from "@/hooks/useResource";
import { useErrorHandler } from "@/hooks/useErrorHandler";
import { useToast } from "@/hooks/useToast";

/**
 * リソース作成ページ
 */
export default function ResourceNew() {
  const navigate = useNavigate();
  const { showSuccess } = useToast();
  const { handleError } = useErrorHandler();
  const { createResource, loading, error } = useResource();
  const [form, setForm] = useState({ name: "", description: "" });

  const handleSubmit = async () => {
    const created = await createResource(form);
    if (created) {
      showSuccess("作成しました");
      navigate(`/resources/${created.id}`);
    } else if (error) {
      handleError(error, { customMessage: "リソースの作成に失敗しました" });
    }
  };

  return (
    <div className="p-4">
      <h1 className="text-2xl font-bold mb-4">リソース作成</h1>
      <button
        onClick={handleSubmit}
        disabled={loading}
        className="px-4 py-2 bg-blue-600 text-white rounded-sm hover:bg-blue-700 disabled:opacity-50"
      >
        {loading ? "作成中..." : "作成"}
      </button>
    </div>
  );
}
```

## useErrorHandler

```typescript
import { useNavigate } from "react-router";
import { useToast } from "@/hooks/useToast";
import { errorRouter } from "@/utils/errorRouter";

interface HandleErrorOptions {
  disableRedirect?: boolean;
  customMessage?: string | string[];
}

/**
 * 統一エラーハンドリングフック
 */
export const useErrorHandler = () => {
  const navigate = useNavigate();
  const { showError } = useToast();

  const handleError = (error: Error | null | unknown, options?: HandleErrorOptions) => {
    if (!error) return;
    const result = errorRouter(error);

    if (!options?.disableRedirect && result.redirect) {
      navigate(result.redirect);
      return;
    }

    const messagesToShow = options?.customMessage ?? result.messages;
    if (Array.isArray(messagesToShow) && messagesToShow.length > 0) {
      showError(messagesToShow);
    } else if (typeof messagesToShow === "string") {
      showError(messagesToShow);
    }
  };

  return { handleError };
};
```

## errorRouter

```typescript
import axios from "axios";
import { isValidationError } from "@/types/errors";

export interface ErrorRoutingResult {
  messages: string[];
  redirect?: string;
}

/**
 * エラー種別に応じたルーティング判定
 */
export const errorRouter = (err: unknown): ErrorRoutingResult => {
  // ValidationError（カスタムエラー）
  if (isValidationError(err)) {
    return { messages: err.errors };
  }

  // Axiosエラー
  if (axios.isAxiosError(err) && err.response) {
    const status = err.response.status;
    switch (status) {
      case 403:
        return { messages: [], redirect: "/forbidden" };
      case 500:
      case 502:
      case 503:
      case 504:
        return { messages: [], redirect: "/internalerror" };
      default:
        return { messages: err.response.data?.errors || ["不明なエラーが発生しました"] };
    }
  }

  return { messages: [], redirect: "/internalerror" };
};
```

## ルーティング設定（React Router v7）

`createBrowserRouter` + `RouterProvider`でSPAルーティングを構成。
**ページ遷移・URLマッチングのみに使用し、`loader`/`action`等のデータ取得機能は使用しない。**
データ取得はカスタムフック（Axios）で行う。

### v7での主な変更点

| 項目 | v6 | v7 |
|------|----|----|
| パッケージ | `react-router-dom` | `react-router` |
| 最小要件 | React 16.8+ | React 18+, Node 20+ |
| API | 変更なし | v6互換（将来フラグ有効時） |

```typescript
import { lazy, Suspense } from "react";
import { createBrowserRouter } from "react-router";
import { AuthGuard } from "@/components/guards/AuthGuard";
import MainLayout from "@/components/layout/MainLayout";
import DashboardLayout from "@/components/layout/DashboardLayout";
import Loading from "@/components/layout/Loading";
import InternalError from "@/pages/InternalError";
import NotFound from "@/pages/NotFound";
import Forbidden from "@/pages/Forbidden";

const Index = lazy(() => import("@/pages/Index"));
const ResourceNew = lazy(() => import("@/pages/resources/New"));

export const routes = createBrowserRouter([
  {
    element: <MainLayout />,
    errorElement: <InternalError />,
    children: [
      {
        index: true,
        element: (
          <Suspense fallback={<Loading />}>
            <Index />
          </Suspense>
        ),
      },
      {
        element: (
          <AuthGuard>
            <DashboardLayout />
          </AuthGuard>
        ),
        path: "resources",
        children: [
          {
            path: "new",
            element: (
              <Suspense fallback={<Loading />}>
                <ResourceNew />
              </Suspense>
            ),
          },
        ],
      },
    ],
  },
  { path: "/forbidden", element: <Forbidden /> },
  { path: "/internalerror", element: <InternalError /> },
  { path: "*", element: <NotFound /> },
]);
```
