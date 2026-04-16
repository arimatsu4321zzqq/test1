# React SPA — パフォーマンス・セキュリティ・ベストプラクティス

## 目次

- [メモ化（React Compiler 時代）](#メモ化react-compiler-時代)
- [デバウンス/スロットリング](#デバウンススロットリング)
- [useEffectクリーンアップ（AbortController）](#useeffectクリーンアップabortcontroller)
- [セキュリティベストプラクティス](#セキュリティベストプラクティス)
- [アンチパターンとコードスメル](#アンチパターンとコードスメル)
- [実装時チェックリスト](#実装時チェックリスト)

---

## メモ化（React Compiler 時代）

React Compiler が自動メモ化を行うため、手動の `memo`/`useMemo`/`useCallback` は原則不要。

```typescript
// ✅ React Compiler 導入済み: そのまま記述
const ExpensiveComponent = ({ data }: { data: Data }) => {
  const processedData = expensiveCalculation(data);
  const handleClick = () => doSomething(data.id);

  return <div onClick={handleClick}>{processedData}</div>;
};
```

**React Compiler 未導入の場合のみ**、パフォーマンス問題が計測で確認された箇所に手動メモ化を適用する:

```typescript
import { memo, useMemo, useCallback } from "react";

// 計測でボトルネックが確認された場合のみ使用
const ExpensiveComponent = memo(({ data }: { data: Data }) => {
  const processedData = useMemo(() => expensiveCalculation(data), [data]);
  const handleClick = useCallback(() => doSomething(data.id), [data.id]);

  return <div onClick={handleClick}>{processedData}</div>;
});
```

## デバウンス/スロットリング

```typescript
import { useState, useEffect } from "react";

/**
 * デバウンスフック
 */
export const useDebounce = <T>(value: T, delay: number): T => {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(handler);
  }, [value, delay]);

  return debouncedValue;
};

// 使用例
const SearchComponent = () => {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      performSearch(debouncedQuery);
    }
  }, [debouncedQuery]);
};
```

## useEffectクリーンアップ（AbortController）

コンポーネントアンマウント時のリクエストキャンセルは**メモリリーク防止の必須パターン**。

### Axiosの場合

```typescript
import { useState, useEffect } from "react";
import axios from "axios";
import useAuthAxios from "@/hooks/useAuthAxios";

export const useFetchResource = (resourceId: number) => {
  const axiosInstance = useAuthAxios();
  const [resource, setResource] = useState<Resource | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
      setLoading(true);
      setError(null);
      try {
        const response = await axiosInstance.get<Resource>(
          `/api/v1/resources/${resourceId}`,
          { signal: controller.signal }
        );
        setResource(response.data);
      } catch (err) {
        if (axios.isCancel(err)) return;  // キャンセルは正常動作
        setError(err instanceof Error ? err : new Error(String(err)));
      } finally {
        setLoading(false);
      }
    };

    fetchData();
    return () => controller.abort();
  }, [resourceId]);

  return { resource, loading, error };
};
```

### fetch APIの場合

```typescript
import { useState, useEffect } from "react";

export const useFetchResource = (resourceId: number) => {
  const [resource, setResource] = useState<Resource | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    const fetchData = async () => {
      setLoading(true);
      setError(null);
      try {
        const response = await fetch(`/api/v1/resources/${resourceId}`, {
          signal: controller.signal,
        });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        setResource(await response.json());
      } catch (err) {
        if (err instanceof Error && err.name === "AbortError") return;  // キャンセルは正常動作
        setError(err instanceof Error ? err : new Error(String(err)));
      } finally {
        setLoading(false);
      }
    };

    fetchData();
    return () => controller.abort();
  }, [resourceId]);

  return { resource, loading, error };
};
```

### AbortControllerが必要なケース

- コンポーネントアンマウント時の状態更新を防止
- 不要なネットワークリクエストをキャンセル
- React Strict Modeでの二重実行に対応

**必ず実装すべきケース:**
1. コンポーネントマウント時のデータ取得
2. 依存値変更時の再フェッチ
3. 検索入力のデバウンス処理
4. ポーリング処理

---

## セキュリティベストプラクティス

### XSS対策

```typescript
// ❌ 危険：直接HTMLを挿入
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ✅ 安全：テキストとして扱う
<div>{userInput}</div>

// 必要な場合はサニタイズ
import DOMPurify from "dompurify";
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

### 入力検証

```typescript
// フォームのバリデーション
const validateForm = () => {
  const errors: string[] = [];

  if (!title.trim()) {
    errors.push("タイトルを入力してください");
  }

  if (title.length > 100) {
    errors.push("タイトルは100文字以内で入力してください");
  }

  if (errors.length > 0) {
    throw new ValidationError(errors);
  }
};
```

### 安全なAPI通信

```typescript
// CORSとCSRF対策
const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  withCredentials: true, // Cookieを送信
  headers: {
    "Content-Type": "application/json",
  },
});

// トークンの安全な管理（httpOnly Cookieを推奨）
// LocalStorageにトークンを保存しない
```

---

## アンチパターンとコードスメル

```typescript
// ❌ 直接的なDOM操作
document.getElementById("myElement").style.display = "none";

// ✅ Reactの状態で制御
const [isVisible, setIsVisible] = useState(true);
{isVisible && <div>...</div>}

// ❌ 状態の直接変更
state.items.push(newItem);

// ✅ 不変更新
setItems([...items, newItem]);

// ❌ プロップドリリング（深い階層へのprops伝達）
<GrandParent>
  <Parent user={user}>
    <Child user={user}>
      <GrandChild user={user} />
    </Child>
  </Parent>
</GrandParent>

// ✅ Context APIを使用
const UserContext = createContext<User | null>(null);
<UserContext.Provider value={user}>
  <GrandChild /> // use(UserContext)でアクセス
</UserContext.Provider>

// ❌ forwardRef（React 19では廃止）
const Input = forwardRef<HTMLInputElement, Props>((props, ref) => (
  <input ref={ref} {...props} />
));

// ✅ ref as prop
const Input = ({ ref, ...props }: Props & { ref?: React.Ref<HTMLInputElement> }) => (
  <input ref={ref} {...props} />
);

// ❌ react-helmet-async
import { Helmet } from "react-helmet-async";
<Helmet><title>ページタイトル</title></Helmet>

// ✅ React 19 ネイティブメタデータ
<title>ページタイトル</title>
```

---

## 実装時チェックリスト

追加確認項目:

- カスタムフック内でloading/error状態を管理しているか
- errorRouterがリダイレクト先URLを返すようになっているか
- useEffectでAPIを呼ぶ場合はAbortControllerでクリーンアップしているか
- `forwardRef`を使用していないか（React 19では`ref`を通常のpropsとして渡す）
- `react-helmet-async`ではなくReact 19ネイティブメタデータ（`<title>`, `<meta>`）を使用しているか
- 手動メモ化（`memo`/`useMemo`/`useCallback`）を不必要に使用していないか（React Compiler対応）
- 自動品質チェック（Biome lint, format）を並列実行し、全て通過したか
