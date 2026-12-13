# Effect Hooks

Effects connect React to the world outside React: network connections, browser APIs, subscriptions, media, and third-party widgets. If nothing outside React is involved, you probably do not need an effect.

```mermaid
flowchart LR
  R["Render<br/>pure"] --> C["Commit<br/>DOM updated"]
  C --> L["useLayoutEffect<br/>before paint"]
  L --> P["Paint"]
  P --> E["useEffect<br/>after paint"]
  C --> I["useInsertionEffect<br/>before layout effects"]
```

---

## `useEffect`

### Signature

```ts
type EffectCallback = () => void | (() => void);

function useEffect(effect: EffectCallback, dependencies?: DependencyList): void;
```

### Purpose

Runs a setup function after the component commits, and a cleanup function before the next setup or on unmount.

```tsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]);
```

### Lifecycle

| Moment | What runs |
|---|---|
| Mount | setup |
| Dependency changed | cleanup (old values), then setup (new values) |
| Unmount | cleanup |
| StrictMode, development | one extra setup → cleanup → setup cycle |

Write cleanup that fully undoes setup. If it does, the double invocation is harmless.

### Data fetching with cancellation

```tsx
function useUser(userId: string) {
  const [state, setState] = useState<RequestState<User>>({ status: "idle" });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading" });

    async function load() {
      try {
        const response = await fetch(`/api/users/${userId}`, {
          signal: controller.signal,
        });
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        setState({ status: "success", data: await response.json() });
      } catch (error) {
        if (error instanceof DOMException && error.name === "AbortError") return;
        setState({ status: "error", error: error instanceof Error ? error : new Error("Unknown") });
      }
    }

    void load();
    return () => controller.abort();
  }, [userId]);

  return state;
}
```

This works for simple cases. For production caching, deduplication, retries, and invalidation, use TanStack Query or a framework loader instead of hand-rolled effects. See [02 State Management and Data Fetching](../04%20Architecture/02%20State%20Management%20and%20Data%20Fetching.md).

### Dependency rules

- Include every reactive value read by the effect.
- Do not lie to the linter.
- Move object/function creation inside the effect when possible.
- If a dependency changes too often, fix the source, do not remove it.

```tsx
// ❌ Re-runs every render: options is a new object.
useEffect(() => {
  fetchData(options);
}, [options]);

// ✅ Depend on the primitive.
useEffect(() => {
  fetchData({ page, filter });
}, [page, filter]);
```

### When you do not need an effect

| Goal | Do this instead |
|---|---|
| Derive a value from props/state | Compute during render |
| Reset state when a prop changes | `key` on the component |
| React to a click/submit | Event handler |
| Sync two state variables | Single source of truth |
| Fetch initial data in a framework app | Loader / query library |
| Subscribe to an external store | `useSyncExternalStore` |
| Log an event | Event handler or analytics service |

### `useEffect` pitfalls

| Pitfall | Fix |
|---|---|
| Infinite loop | Stable deps; do not set state unconditionally |
| Stale closure | Add the dep, use an updater, or `useEffectEvent` |
| Race condition between requests | `AbortController` or ignore flag |
| Runs twice in development | Implement cleanup; do not disable StrictMode |
| Missing cleanup | Return a function that stops/removes what setup started |

---

## `useLayoutEffect`

### Signature

Same shape as `useEffect`.

### Purpose

Runs **after DOM mutation, before the browser paints**. Use it when you must measure layout or change the DOM before the user sees it.

```tsx
function Tooltip({ targetRef, children }: {
  targetRef: React.RefObject<HTMLElement | null>;
  children: React.ReactNode;
}) {
  const tooltipRef = useRef<HTMLDivElement>(null);
  const [offset, setOffset] = useState(0);

  useLayoutEffect(() => {
    const target = targetRef.current;
    const tooltip = tooltipRef.current;
    if (!target || !tooltip) return;

    const targetRect = target.getBoundingClientRect();
    const tooltipRect = tooltip.getBoundingClientRect();
    setOffset(Math.max(0, targetRect.width / 2 - tooltipRect.width / 2));
  }, [targetRef]);

  return (
    <div ref={tooltipRef} style={{ transform: `translateX(${offset}px)` }}>
      {children}
    </div>
  );
}
```

### Rules

- Use only for measurement or visual adjustments that must happen before paint.
- Effects do not run on the server; server rendering warns about `useLayoutEffect`.
- Prefer CSS when it can do the job.

---

## `useInsertionEffect`

### Purpose

Runs **before** layout effects and before refs are attached. It exists for CSS-in-JS libraries that need to insert `<style>` tags before React reads layout.

```tsx
useInsertionEffect(() => {
  const style = document.createElement("style");
  style.textContent = `.dynamic-${id} { color: ${color}; }`;
  document.head.appendChild(style);
  return () => style.remove();
}, [id, color]);
```

### Rules

- Application code almost never needs it.
- You cannot set state inside it.
- Refs are not attached yet.
- It may run before or after the DOM is updated. Do not read layout.
- Cleanup and setup interleave per component.

Use it only if you are writing a styling library.

---

## `useEffectEvent`

### Purpose

Creates an **Effect Event**: a function that always reads the latest props and state but is **not** a reactive dependency. It separates "what the effect does" from "the values it reads".

```tsx
function ChatRoom({ roomId, muted }: { roomId: string; muted: boolean }) {
  const onConnected = useEffectEvent(() => {
    if (!muted) showNotification(`Connected to ${roomId}`);
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on("connected", onConnected);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // muted and onConnected are intentionally absent

  return <h1>Room: {roomId}</h1>;
}
```

Without `useEffectEvent`, adding `muted` to the dependencies would reconnect the chat every time the user toggles notifications.

### Signature

```ts
const onEvent = useEffectEvent(callback);
// Returns a function with the same parameters and return type as callback.
```

### Rules

- Call it at the top level of a component or custom hook.
- Call the returned function **only from effects or other Effect Events**.
- Never include it in a dependency array; its identity intentionally changes every render.
- Do not use it to hide a dependency that should re-run the effect.

```tsx
// ❌ Hiding a real dependency: the log never sees the new page.
const logVisit = useEffectEvent(() => log(pageUrl));
useEffect(() => logVisit(), []);

// ✅ The effect should re-run when pageUrl changes.
useEffect(() => log(pageUrl), [pageUrl]);
```

### Timer example

```tsx
function useInterval(callback: () => void, delay: number | null) {
  const onTick = useEffectEvent(callback);

  useEffect(() => {
    if (delay === null) return;
    const id = window.setInterval(() => onTick(), delay);
    return () => window.clearInterval(id);
  }, [delay]);
}
```

## Decision table

| Need | Hook |
|---|---|
| Sync with an external system after paint | `useEffect` |
| Measure or mutate DOM before paint | `useLayoutEffect` |
| Inject styles before layout (library code) | `useInsertionEffect` |
| Read latest values without re-running an effect | `useEffectEvent` |
| React to a user action | Event handler |
| Derive a value | Compute during render |

## Exercise

Build a `useOnlineStatus` hook using `useEffect` + `navigator.onLine` events, then rewrite it with `useSyncExternalStore` ([06 Advanced Hooks](06%20Advanced%20Hooks.md)) and compare the code. Add an interval that reads the latest `step` value without restarting when `step` changes, using `useEffectEvent`.

## Sources

- [react.dev · useEffect](https://react.dev/reference/react/useEffect)
- [react.dev · useLayoutEffect](https://react.dev/reference/react/useLayoutEffect)
- [react.dev · useInsertionEffect](https://react.dev/reference/react/useInsertionEffect)
- [react.dev · useEffectEvent](https://react.dev/reference/react/useEffectEvent)
- [react.dev · Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [react.dev · Separating Events from Effects](https://react.dev/learn/separating-events-from-effects)
- [react.dev · Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)

Verified 2026-12-09.
