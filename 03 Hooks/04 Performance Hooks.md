# Performance Hooks

Performance work starts with a measurement, not a hook. These four hooks solve specific problems: expensive calculations, unstable references, blocking updates, and lagging UI.

> [!warning] React Compiler changes the default
> With React Compiler 1.0 enabled, most manual `useMemo` and `useCallback` calls are unnecessary. Keep the hooks for semantics (referential stability you depend on) and for code that is not compiled. Measure before and after. See [03 Performance and React Compiler](../05%20Quality/03%20Performance%20and%20React%20Compiler.md).

---

## `useMemo`

### Signature

```ts
function useMemo<T>(factory: () => T, dependencies: DependencyList): T;
```

### Purpose

Caches the result of a calculation between renders while dependencies are unchanged.

```tsx
const visibleTasks = useMemo(
  () =>
    tasks
      .filter((task) => (filter === "open" ? !task.done : true))
      .toSorted((a, b) => a.title.localeCompare(b.title)),
  [tasks, filter],
);
```

### Use it when

- The calculation is measurably expensive (sorting/filtering thousands of rows, parsing, math).
- The result is a dependency of another hook or a `memo` child and must keep its identity.
- You have profiled and confirmed the cost.

### Do not use it when

- The calculation is trivial (`items.length`, string concatenation).
- You are guessing. React DevTools Profiler first.
- The value is a primitive; `Object.is` will handle it anyway.

### Rules and caveats

- `factory` must be pure.
- React may discard the cache (for example, when a component suspends on mount, or in development after a file edit). Treat it as a performance hint, not a guarantee.
- In StrictMode, React calls the factory twice in development to surface impurity.
- Do not use `useMemo` for side effects.

---

## `useCallback`

### Signature

```ts
function useCallback<T extends Function>(callback: T, dependencies: DependencyList): T;
```

### Purpose

Returns the same function reference while dependencies are unchanged. Useful when a child is wrapped in `memo` or when a function is an effect dependency.

```tsx
const handleToggle = useCallback(
  (id: string) => dispatch({ type: "toggled", id }),
  [],
);

return <TaskList tasks={tasks} onToggle={handleToggle} />;
```

### Use it when

- Passing a callback to a `memo`-wrapped child that would otherwise re-render.
- A function is in another hook's dependency array and must be stable.
- A custom hook returns a function consumers rely on.

### Do not use it when

- The child is not memoized. A new function reference does not matter.
- You are wrapping every handler "just in case". It adds noise and memory without a measured win.
- React Compiler handles it.

### TypeScript note

In strict mode, annotate the parameters when inference needs help:

```tsx
const handleChange = useCallback<React.ChangeEventHandler<HTMLInputElement>>(
  (event) => setQuery(event.currentTarget.value),
  [],
);
```

---

## `useTransition`

### Signature

```ts
function useTransition(): [
  isPending: boolean,
  startTransition: (scope: () => void | Promise<void>) => void,
];
```

### Purpose

Marks a state update as **non-blocking**. React can keep the current UI interactive while rendering the next one, and `isPending` tells you it is working.

```tsx
function Tabs({ tabs }: { tabs: Tab[] }) {
  const [active, setActive] = useState(tabs[0]?.id ?? "");
  const [isPending, startTransition] = useTransition();
  const activeTab = tabs.find((tab) => tab.id === active);

  function select(id: string) {
    startTransition(() => setActive(id));
  }

  return (
    <div>
      <TabBar tabs={tabs} active={active} onSelect={select} />
      <div style={{ opacity: isPending ? 0.6 : 1 }}>
        {activeTab ? <TabPanel tab={activeTab} /> : null}
      </div>
    </div>
  );
}
```

### How it behaves

- The state update is scheduled at lower priority.
- Urgent updates (typing, clicking) can interrupt it.
- `startTransition` runs its callback immediately; only state updates inside are marked.
- Updates inside `setTimeout` or after an `await` in a separate task are not automatically transitions.

### Async work

React 19 supports async functions in transitions and Actions:

```tsx
startTransition(async () => {
  await saveDraft();
});
```

For form submissions with result state, prefer `useActionState`, which manages pending and result state together. See [05 Action Hooks](05%20Action%20Hooks.md).

### Use it when

- Switching a heavy tab, route, or filter.
- Rendering a large list after a selection.
- You want to keep an input responsive while a slow subtree updates.

### Do not use it when

- The update must feel instant (typing in a controlled input, toggling a checkbox).
- You just want a loading spinner for a fetch. Use the query library's `isPending`.

---

## `useDeferredValue`

### Signature

```ts
function useDeferredValue<T>(value: T, initialValue?: T): T;
```

### Purpose

Returns a deferred version of a value. React renders once with the old value, then re-renders in the background with the new one. The UI stays responsive without you restructuring the state.

```tsx
function SearchPage() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div>
      <label htmlFor="q">Search</label>
      <input id="q" value={query} onChange={(e) => setQuery(e.currentTarget.value)} />

      <div style={{ opacity: isStale ? 0.5 : 1 }}>
        <Results query={deferredQuery} />
      </div>
    </div>
  );
}
```

### Use it when

- An input drives an expensive subtree.
- You receive a value as a prop and cannot wrap the setter in `startTransition`.
- You want stale-while-revalidate behaviour without a data library.

### Caveats

- There is **no fixed delay**. React starts the background render as soon as it can.
- It does not deduplicate network requests. Caching is a separate concern.
- Pass primitives or objects created outside render; a new object every render defeats it.
- Inside a transition, it returns the new value immediately (the update is already deferred).
- The optional `initialValue` (React 19) lets you render something meaningful on the first paint.

### `useTransition` vs `useDeferredValue`

| Situation | Use |
|---|---|
| You own the state setter | `useTransition` |
| The value arrives as a prop | `useDeferredValue` |
| You want an `isPending` flag around several updates | `useTransition` |
| You want the old value to stay visible while the new one renders | `useDeferredValue` |

---

## The performance workflow

1. **Measure.** React DevTools Profiler, browser Performance panel, Web Vitals.
2. **Find the bottleneck.** Re-render count? Expensive render? Network? Bundle size?
3. **Apply the smallest fix.**
   - Move state down (colocate it).
   - Pass `children` instead of re-rendering a big subtree.
   - Split the component.
   - `useDeferredValue` for lagging UI.
   - `useMemo`/`useCallback` only where measured.
   - Virtualize long lists.
4. **Measure again.** Keep the change only if it wins.

```tsx
// A cheap structural win: children are created by the parent and do not re-render
// when the counter changes.
function ExpensiveLayout({ children }: { children: React.ReactNode }) {
  return <div className="layout">{children}</div>;
}

function Page() {
  const [count, setCount] = useState(0);
  return (
    <ExpensiveLayout>
      <HeavyChart data={data} />
    </ExpensiveLayout>
  );
}
```

## Exercise

Build a list of 5,000 items with a text filter and a sort toggle. Measure typing latency. Apply `useDeferredValue` to the filter and compare. Then add `useMemo` for the sort and check whether it actually helps. Finally, enable React Compiler and remove the manual memoization.

## Sources

- [react.dev · useMemo](https://react.dev/reference/react/useMemo)
- [react.dev · useCallback](https://react.dev/reference/react/useCallback)
- [react.dev · useTransition](https://react.dev/reference/react/useTransition)
- [react.dev · useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [react.dev · Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [react.dev · React Compiler](https://react.dev/learn/react-compiler)
- [web.dev · Core Web Vitals](https://web.dev/vitals/)

Verified 2026-12-09.
