# Advanced Hooks

These hooks solve narrower problems: accessible ids, external stores, DevTools labels, and reading resources during render. `use` is included because it is often grouped with hooks, even though it is not one.

---

## `useId`

### Signature

```ts
function useId(): string;
```

### Purpose

Generates a unique, hydration-safe id for accessibility attributes such as `htmlFor`, `aria-describedby`, and `aria-labelledby`.

```tsx
export function EmailField({ label, hint }: { label: string; hint?: string }) {
  const id = useId();

  return (
    <div>
      <label htmlFor={`${id}-email`}>{label}</label>
      <input
        id={`${id}-email`}
        type="email"
        aria-describedby={hint ? `${id}-hint` : undefined}
      />
      {hint ? <p id={`${id}-hint`}>{hint}</p> : null}
    </div>
  );
}
```

### Rules

- Use it for accessibility attributes, not for list keys.
- Do not use it for cache keys; it may change during rendering.
- It is stable across server and client renders, which is why it exists.
- It cannot be used in async Server Components.
- If you need multiple ids in one component, derive suffixes: `${id}-title`, `${id}-body`.

### Why not a random id?

`crypto.randomUUID()` or `Math.random()` produce a different value on the server and the client, causing hydration mismatches. `useId` is designed to match.

---

## `useSyncExternalStore`

### Signature

```ts
function useSyncExternalStore<T>(
  subscribe: (onStoreChange: () => void) => () => void,
  getSnapshot: () => T,
  getServerSnapshot?: () => T,
): T;
```

### Purpose

Subscribes a component to an external store so that React never tears during concurrent rendering. It is the correct way to read browser APIs or third-party state.

```tsx
function subscribeToOnlineStatus(onChange: () => void) {
  window.addEventListener("online", onChange);
  window.addEventListener("offline", onChange);
  return () => {
    window.removeEventListener("online", onChange);
    window.removeEventListener("offline", onChange);
  };
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(
    subscribeToOnlineStatus,
    () => navigator.onLine,
    () => true, // server snapshot: assume online
  );
}
```

```tsx
export function StatusBar() {
  const isOnline = useOnlineStatus();
  return <p role="status">{isOnline ? "Online" : "Offline"}</p>;
}
```

### Rules

- `getSnapshot` must return an **immutable** value. Return a cached object rather than a new one on every call.
- If the snapshot changes, React re-renders.
- Pass a stable `subscribe` function (define it outside the component).
- Provide `getServerSnapshot` for SSR; it must match between server and client.
- Do not suspend based on a store value.

### A small external store

```tsx
type Listener = () => void;

function createStore<T>(initial: T) {
  let value = initial;
  const listeners = new Set<Listener>();

  return {
    get: () => value,
    set(next: T) {
      value = next;
      listeners.forEach((listener) => listener());
    },
    subscribe(listener: Listener) {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
  };
}

const themeStore = createStore<"light" | "dark">("light");

export function useTheme() {
  return useSyncExternalStore(
    themeStore.subscribe,
    themeStore.get,
    () => "light" as const,
  );
}
```

Most applications should use Zustand, Redux, or Jotai instead of hand-rolling a store. This hook is the primitive those libraries build on.

### `useSyncExternalStore` vs `useEffect` + `useState`

| | `useEffect` + `useState` | `useSyncExternalStore` |
|---|---|---|
| Tearing under concurrent rendering | Possible | Prevented |
| SSR snapshot | Manual | Explicit `getServerSnapshot` |
| Boilerplate | Lower for one-off cases | Higher, but correct |
| Recommended for external stores | ❌ | ✅ |

---

## `useDebugValue`

### Signature

```ts
function useDebugValue<T>(value: T, format?: (value: T) => unknown): void;
```

### Purpose

Adds a readable label to a custom hook in React DevTools. It has no effect on the app.

```tsx
export function useOnlineStatus() {
  const isOnline = useSyncExternalStore(subscribeToOnlineStatus, () => navigator.onLine);
  useDebugValue(isOnline ? "Online" : "Offline");
  return isOnline;
}
```

Format lazily when the value is expensive to render:

```tsx
useDebugValue(user, (u) => `${u.name} <${u.email}>`);
```

### Rules

- Only call it inside a custom hook.
- Use it for values that are hard to infer from the hook name.
- Do not add it to every hook; it is a debugging aid, not documentation.
- It does not trigger renders.

---

## `use`

### Signature

```ts
function use<T>(usable: Promise<T> | Context<T>): T;
```

### Purpose

Reads a promise or a context during render. Unlike hooks, it can be called conditionally, after early returns, and inside loops.

### Reading a promise

```tsx
import { use, Suspense } from "react";

function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  const comments = use(commentsPromise);
  return (
    <ul>
      {comments.map((comment) => (
        <li key={comment.id}>{comment.text}</li>
      ))}
    </ul>
  );
}

export function Page({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  return (
    <Suspense fallback={<p>Loading comments…</p>}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}
```

The component suspends until the promise resolves. If it rejects, the nearest Error Boundary handles it.

> [!warning] Do not create the promise during render
> `use(fetch(...))` inside a component creates a new promise on every render and React will warn. The promise must come from a cache, a framework loader, or a Suspense-compatible library.

### Reading context conditionally

```tsx
function Heading({ children }: { children?: React.ReactNode }) {
  if (children == null) return null;

  const theme = use(ThemeContext); // legal after an early return
  return <h1 style={{ color: theme.color }}>{children}</h1>;
}
```

With `useContext`, the early return would make the hook call conditional and break the Rules of Hooks.

### `use` vs `useContext`

| | `useContext` | `use(Context)` |
|---|---|---|
| Conditional calls | ❌ | ✅ |
| Promise support | ❌ | ✅ |
| Hook rules | Applies | Does not apply (but must be in a component/hook) |
| Server Components | ✅ | Context read is not supported in Server Components |

### When not to use it

- For ordinary data fetching in an app: use TanStack Query or a framework loader.
- To read context at the top level with no conditionals: `useContext` is clearer.
- To avoid Suspense: `use` is built around it.

---

## Decision table

| Need | Tool |
|---|---|
| Accessible unique id | `useId` |
| Subscribe to a browser API or external store | `useSyncExternalStore` |
| Label a custom hook in DevTools | `useDebugValue` |
| Read a cached promise during render | `use` + `<Suspense>` |
| Read context conditionally | `use(Context)` |
| Read context normally | `useContext` |

## Exercise

1. Build a `useMediaQuery(query)` hook with `useSyncExternalStore` and a server snapshot of `false`.
2. Add `useDebugValue` so DevTools shows the query and its current match.
3. Build a `Comments` component that reads a promise passed from a parent and wraps it in `Suspense` and an Error Boundary.
4. Replace one `useContext` with `use(Context)` after an early return and explain the trade-off.

## Sources

- [react.dev · useId](https://react.dev/reference/react/useId)
- [react.dev · useSyncExternalStore](https://react.dev/reference/react/useSyncExternalStore)
- [react.dev · useDebugValue](https://react.dev/reference/react/useDebugValue)
- [react.dev · use](https://react.dev/reference/react/use)
- [react.dev · Suspense](https://react.dev/reference/react/Suspense)
- [react.dev · useContext](https://react.dev/reference/react/useContext)

Verified 2026-12-09.
