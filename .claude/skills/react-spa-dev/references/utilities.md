# React SPA — ユーティリティ・型定義

## 目次

- [useNumericParam](#usenumericparam型安全なurlパラメータ取得)
- [useToast](#usetoastトースト通知)
- [HeadBlock](#headblockseo対策)
- [logger](#logger環境別ログ出力)
- [customAxios](#customaxios認証付きhttpクライアント)
- [カスタムエラー型](#カスタムエラー型)

---

## useNumericParam（型安全なURLパラメータ取得）

```typescript
import { useParams } from "react-router";

/**
 * URL数値パラメータの型安全な取得フック
 * 無効な値（NaN、負の数、小数など）は null を返す
 *
 * @param paramName - URLパラメータ名
 * @returns 有効な正の整数、または null
 *
 * @example
 * const ResourceEdit = () => {
 *   const resourceId = useNumericParam('id');
 *
 *   useEffect(() => {
 *     if (resourceId === null) {
 *       showError("無効なIDです");
 *       navigate('/resources', { replace: true });
 *       return;
 *     }
 *     fetchResource(resourceId);
 *   }, [resourceId]);
 * };
 */
export const useNumericParam = (paramName: string): number | null => {
  const params = useParams();
  const value = params[paramName];

  if (!value) return null;

  const num = Number(value);
  if (Number.isNaN(num) || !Number.isInteger(num) || num <= 0) {
    return null;
  }

  return num;
};
```

## useToast（トースト通知）

```typescript
import toast from "react-hot-toast";

/**
 * トースト通知用カスタムフック
 */
export const useToast = () => {
  const showSuccess = (message: string) => {
    toast.success(message);
  };

  const showError = (message: string | string[]) => {
    if (Array.isArray(message)) {
      message.forEach((msg) => toast.error(msg));
    } else {
      toast.error(message);
    }
  };

  const showInfo = (message: string) => {
    toast(message, { icon: "ℹ️" });
  };

  const showWarning = (message: string) => {
    toast(message, { icon: "⚠️" });
  };

  return { showSuccess, showError, showInfo, showWarning };
};
```

## HeadBlock（SEO対策）

React 19のネイティブメタデータ機能を使用。`react-helmet-async`は不要。

```typescript
type Props = {
  title?: string;
  description?: string;
};

/**
 * SEO対策用のメタタグ管理コンポーネント
 * React 19のネイティブドキュメントメタデータを使用
 *
 * @example
 * <HeadBlock
 *   title="リソース一覧"
 *   description="利用可能なリソースの一覧です"
 * />
 */
export const HeadBlock = ({ title, description }: Props) => {
  return (
    <>
      <title>{title ?? "無題"}</title>
      <meta
        name="description"
        content={description ?? "説明が記載されていません。"}
      />
    </>
  );
};
```

## logger（環境別ログ出力）

```typescript
const isDevelopment = import.meta.env.DEV;

export const logger = {
  debug: (...args: unknown[]) => {
    if (isDevelopment) console.debug(...args);
  },
  info: (...args: unknown[]) => {
    if (isDevelopment) console.info(...args);
  },
  warn: (...args: unknown[]) => {
    console.warn(...args);
  },
  error: (...args: unknown[]) => {
    console.error(...args);
  },
};
```

## customAxios（認証付きHTTPクライアント）

```typescript
import axios from "axios";

const customAxios = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
  withCredentials: true,
});

// リクエストインターセプター
customAxios.interceptors.request.use(
  (config) => {
    // CSRFトークン等の設定
    return config;
  },
  (error) => Promise.reject(error)
);

// レスポンスインターセプター
customAxios.interceptors.response.use(
  (response) => response,
  (error) => {
    logger.error("API Error:", error);
    return Promise.reject(error);
  }
);

export default customAxios;
```

## カスタムエラー型

型定義の命名規則・基本パターンは[conventions.md](../conventions.md)を参照。

```typescript
// types/errors.ts

/** API通信エラー */
export class ApiError extends Error {
  constructor(message: string, public statusCode: number, public errors: string[] = []) {
    super(message);
    this.name = "ApiError";
  }
}

/** バリデーションエラー */
export class ValidationError extends Error {
  constructor(public errors: string[]) {
    super(errors.join(", "));
    this.name = "ValidationError";
  }
}

/** ネットワークエラー */
export class NetworkError extends Error {
  constructor(message = "ネットワークエラーが発生しました") {
    super(message);
    this.name = "NetworkError";
  }
}

// 型ガード
export const isValidationError = (err: unknown): err is ValidationError =>
  err instanceof ValidationError;
export const isApiError = (err: unknown): err is ApiError =>
  err instanceof ApiError;
```
