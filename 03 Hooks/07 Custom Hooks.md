# Custom Hooks

A custom hook is a function whose name starts with `use` and that calls other hooks. It extracts **stateful logic**, not UI. Components stay about rendering; hooks stay about behaviour.

## Rules

1. Name it `useSomething`. The lint plugin depends on it.
2. Call hooks only at its top level: no conditions, loops, or early returns around hooks.
3. Call it only from components or other custom hooks.
4. Keep one responsibility per hook.
5. Return a stable, documented API.

```tsx
// ✅ A hook: uses state/effects.
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return { value, toggle } as const;
}

// ❌ Not a hook: no hooks inside, and the name lies.
function useFormatDate(date: Date) {
  return date.toISOString();
}
```

## What to extract

| Signal | Extract |
|---|---|
| The same `useState` + handler appears in three components | A hook |
| A component mixes fetching, caching, and rendering | A data hook |
| An effect has non-trivial lifecycle logic | A hook that owns it |
| Two components share browser-API wiring | A hook |
| The logic is a pure calculation | A plain function, not a hook |

Do not extract a hook per line. A hook should hide a decision, not a variable.

## Pattern: return an object or a tuple

| Shape | Use when | Example |
|---|---|---|
| Tuple `[value, setValue]` | Two values, caller renames them | `useLocalStorage` |
| Object `{ data, isPending, error }` | Three or more values | `useTasks` |
| Discriminated union | The states are mutually exclusive | `useRequest` |

Objects are easier to extend but create a new reference each render. Memoize if consumers put the object in a dependency array.

```tsx
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return useMemo(() => ({ value, toggle }), [value, toggle]);
}
```

## Example: `useDebouncedValue`

```tsx
export function useDebouncedValue<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = window.setTimeout(() => setDebounced(value), delay);
    return () => window.clearTimeout(id);
  }, [value, delay]);

  return debounced;
}
```

```tsx
function Search() {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebouncedValue(query, 300);

  const { data = [] } = useQuery({
    queryKey: ["search", debouncedQuery],
    queryFn: () => search(debouncedQuery),
    enabled: debouncedQuery.length > 1,
  });

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.currentTarget.value)} />
      <Results items={data} />
    </>
  );
}
```

`useDeferredValue` solves the rendering half of this problem; debouncing solves the network half. Use both deliberately.

## Example: `useLocalStorage`

```tsx
export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    try {
      const raw = window.localStorage.getItem(key);
      return raw === null ? initialValue : (JSON.parse(raw) as T);
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // Storage can be full or blocked; the in-memory value still works.
    }
  }, [key, value]);

  return [value, setValue] as const;
}
```

Limitations:

- No SSR: `window` does not exist on the server. Guard or use `useSyncExternalStore`.
- Same-tab changes are not synchronized across components. A store is the correct tool for that.
- `JSON.parse` returns `unknown`; validate if the stored data is untrusted.

## Example: `useRequest`

```tsx
type RequestState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };

export function useRequest<T>(url: string): RequestState<T> {
  const [state, setState] = useState<RequestState<T>>({ status: "idle" });

  useEffect(() => {
    const controller = new AbortController();
    setState({ status: "loading" });

    fetch(url, { signal: controller.signal })
      .then((response) => {
        if (!response.ok) throw new Error(`HTTP ${response.status}`);
        return response.json() as Promise<T>;
      })
      .then((data) => setState({ status: "success", data }))
      .catch((error: unknown) => {
        if (error instanceof DOMException && error.name === "AbortError") return;
        setState({
          status: "error",
          error: error instanceof Error ? error : new Error("Unknown error"),
        });
      });

    return () => controller.abort();
  }, [url]);

  return state;
}
```

This is a teaching hook, not a production data layer. It has no cache, deduplication, retries, or invalidation. Use TanStack Query for real apps. See [02 State Management and Data Fetching](../04%20Architecture/02%20State%20Management%20and%20Data%20Fetching.md).

## Composing hooks

Hooks compose like functions:

```tsx
function useTaskFilters() {
  const [params, setParams] = useSearchParams();
  const status = params.get("status") ?? "all";
  const query = params.get("q") ?? "";

  const setStatus = (next: string) => {
    const copy = new URLSearchParams(params);
    copy.set("status", next);
    setParams(copy);
  };

  return { status, query, setStatus };
}

function useTasks() {
  const { status, query } = useTaskFilters();
  return useQuery({
    queryKey: ["tasks", { status, query }],
    queryFn: () => fetchTasks({ status, query }),
  });
}
```

Each hook owns one concern: URL state, then server state.

## Testing custom hooks

Use `renderHook` from Testing Library when the hook has behaviour worth testing in isolation.

```tsx
import { act, renderHook } from "@testing-library/react";
import { expect, test, vi } from "vitest";
import { useDebouncedValue } from "./useDebouncedValue";

test("debounces value changes", () => {
  vi.useFakeTimers();
  const { result, rerender } = renderHook(
    ({ value }) => useDebouncedValue(value, 300),
    { initialProps: { value: "a" } },
  );

  rerender({ value: "ab" });
  expect(result.current).toBe("a");

  act(() => vi.advanceTimersByTime(300));
  expect(result.current).toBe("ab");

  vi.useRealTimers();
});
```

Prefer testing the component that uses the hook when the behaviour is visible. Test the hook directly when it is a reusable contract.

## Pitfalls

| Pitfall | Consequence | Fix |
|---|---|---|
| Returning a new object every render | Consumers re-render / effects loop | Memoize the return value |
| Hiding a required dependency | Stale values | Accept it as an argument |
| One hook per line of state | Abstraction noise | Extract only decisions |
| Calling a hook conditionally | Broken hook order | Restructure or extract a component |
| Naming it without `use` | Lint and Fast Refresh miss it | Rename |
| Side effects in the hook body | Runs on every render | Put them in effects/handlers |

## Exercise

Extract a `useTaskBoard` hook that owns filters, selection, and optimistic toggling, but **not** rendering. Return a discriminated union for loading/error/success and stable callbacks. Then write two tests: one for the filter transition and one for the optimistic toggle reverting on failure.

## Sources

- [react.dev · Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [react.dev · Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [react.dev · useEffect](https://react.dev/reference/react/useEffect)
- [Testing Library · renderHook](https://testing-library.com/docs/react-testing-library/api#renderhook)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

Verified 2026-12-09.
