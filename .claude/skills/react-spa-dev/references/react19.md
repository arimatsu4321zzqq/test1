# React SPA — React 19 新機能

## useActionState（フォーム処理）

`useActionState` はフォームアクションの状態管理を簡潔にする。loading状態（`isPending`）が自動管理される。

```typescript
import { useActionState } from "react";

const [state, submitAction, isPending] = useActionState(
  async (prevState, formData: FormData) => {
    const name = formData.get("name") as string;
    const result = await saveResource({ name });
    if (!result.ok) return { error: result.message };
    return { error: null, success: true };
  },
  { error: null, success: false }
);

// JSX
<form action={submitAction}>
  <input name="name" required />
  {state.error && <p className="text-red-600">{state.error}</p>}
  <button type="submit" disabled={isPending}>
    {isPending ? "保存中..." : "保存"}
  </button>
</form>
```

## useOptimistic（楽観的UI更新）

サーバー応答を待たずにUIを即座に更新し、ユーザー体験を向上させる。

```typescript
import { useOptimistic } from "react";

const [optimisticItems, addOptimistic] = useOptimistic(
  items,
  (state, newItem: Item) => [...state, { ...newItem, pending: true }]
);

const handleAdd = async (formData: FormData) => {
  const newItem = { id: crypto.randomUUID(), name: formData.get("name") as string };
  addOptimistic(newItem);  // 即座にUIに反映
  await saveItem(newItem); // サーバーに保存
};

// JSX
<ul>
  {optimisticItems.map((item) => (
    <li key={item.id} className={item.pending ? "opacity-50" : ""}>
      {item.name}
    </li>
  ))}
</ul>
```

## use() フック

Context の読み取りと Promise の解決に使える。`useContext` と異なり、条件分岐やループ内でも使用可能。

```typescript
import { use } from "react";

// Context の読み取り（条件分岐内でも使用可能）
const UserProfile = ({ showDetails }: { showDetails: boolean }) => {
  if (showDetails) {
    const user = use(UserContext);  // useContextでは不可能だった
    return <p>{user.name}</p>;
  }
  return null;
};

// Promise の解決（Suspenseと組み合わせ）
const fetchUser = (id: number) =>
  fetch(`/api/v1/users/${id}`).then((r) => r.json());

const UserDetail = ({ userPromise }: { userPromise: Promise<User> }) => {
  const user = use(userPromise);  // Suspenseが自動でloading表示
  return <p>{user.name}</p>;
};

// 使用側
<Suspense fallback={<Loading />}>
  <UserDetail userPromise={fetchUser(userId)} />
</Suspense>
```

## ネイティブドキュメントメタデータ

React 19 では `<title>`, `<meta>`, `<link>` をコンポーネント内に直接記述できる。`react-helmet-async` は不要。

```typescript
/**
 * ページタイトル・メタデータの設定
 * コンポーネント内のどこにでも記述可能
 */
export default function ResourceList() {
  return (
    <>
      <title>リソース一覧 | MyApp</title>
      <meta name="description" content="利用可能なリソースの一覧です" />
      <div className="p-4">
        <h1 className="text-2xl font-bold">リソース一覧</h1>
        {/* ... */}
      </div>
    </>
  );
}
```
