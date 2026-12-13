# Hooks Overview and Rules

Hooks are functions that let a component use React features: state, context, refs, effects, transitions. They are called **inside** components and custom hooks, and React identifies them by call order. That single implementation detail explains every rule on this page.

## The Rules of Hooks

1. **Call hooks only at the top level.** Not in loops, conditions, nested functions, `try`/`catch`, or after an early return.
2. **Call hooks only from React function components or custom hooks.** Not from plain utility functions.
3. **Custom hooks must start with `use`.** The lint plugin relies on the name.

```tsx
// ❌ Conditional hook: call order changes between renders.
if (isLoggedIn) {
  const [user, setUser] = useState(null);
}

// ✅ Always call; branch on the value.
const [user, setUser] = useState<User | null>(null);
if (isLoggedIn) {
  // use user
}
```

```tsx
// ❌ Hook inside a loop.
items.forEach((item) => {
  const [selected, setSelected] = useState(false);
});

// ✅ Extract a component per item.
function Item({ item }: { item: Item }) {
  const [selected, setSelected] = useState(false);
  return <li>{item.name}</li>;
}
```

The hooks lint rule (`react-hooks/rules-of-hooks` in ESLint, `react/rules-of-hooks` in oxlint) catches both. Enable it; do not rely on memory.

> [!note] `use()` is the exception
> React's `use` API is **not a hook**. It can be called conditionally, after early returns, and inside loops. The Rules of Hooks do not apply to it. See [06 Advanced Hooks](06%20Advanced%20Hooks.md).

## Why call order matters

React stores a component's hooks in a list and matches each call to a slot by position.

```text
render 1: [useState, useRef, useEffect]
render 2: [useState, useRef, useEffect]   ✅ same slots
render 2: [useRef, useState]              ❌ values belong to the wrong hooks
```

That is why a conditional hook is a bug even when it seems to work.

## Dependency arrays

Effects and memo hooks take a list of **reactive values** they read: props, state, and values/functions declared in the component body.

```tsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]); // roomId is the only reactive value read
```

| Array | Meaning |
|---|---|
| `[a, b]` | Re-run when `a` or `b` changes (`Object.is`) |
| `[]` | Run once on mount; cleanup on unmount |
| omitted | Run after **every** render (rare; usually a bug) |

Rules:

- List every reactive value you read. The linter is right; do not silence it.
- Do not put objects/functions in the array if you can move them inside the effect or stabilize them.
- Dependency arrays must have a constant length.
- In development, `StrictMode` runs one extra setup+cleanup cycle. Write cleanups that mirror setups. See [03 Debugging Playbook](../06%20Guides/03%20Debugging%20Playbook.md).

## Purity

Hooks do not suspend the purity rules:

- Do not mutate props, state, or module-level variables during render.
- Do not call `setState` during render (except the documented "adjust state while rendering" pattern, which is rare).
- Do not read or write `ref.current` during render except for lazy initialization.

## The hooks at a glance

| Hook | Category | One-line purpose | Note |
|---|---|---|---|
| `useState` | State | Component memory | [01 State and Context Hooks](01%20State%20and%20Context%20Hooks.md) |
| `useReducer` | State | State transitions in a pure function | [01 State and Context Hooks](01%20State%20and%20Context%20Hooks.md) |
| `useContext` | Context | Read a value from the nearest provider | [01 State and Context Hooks](01%20State%20and%20Context%20Hooks.md) |
| `useRef` | Ref | Mutable value that does not render | [02 Ref Hooks](02%20Ref%20Hooks.md) |
| `useImperativeHandle` | Ref | Expose a custom imperative API to a parent | [02 Ref Hooks](02%20Ref%20Hooks.md) |
| `useEffect` | Effect | Synchronize with an external system after paint | [03 Effect Hooks](03%20Effect%20Hooks.md) |
| `useLayoutEffect` | Effect | Measure/mutate layout before paint | [03 Effect Hooks](03%20Effect%20Hooks.md) |
| `useInsertionEffect` | Effect | Inject styles before layout effects (CSS-in-JS) | [03 Effect Hooks](03%20Effect%20Hooks.md) |
| `useEffectEvent` | Effect | Read latest values without re-running an effect | [03 Effect Hooks](03%20Effect%20Hooks.md) |
| `useMemo` | Performance | Cache an expensive calculation | [04 Performance Hooks](04%20Performance%20Hooks.md) |
| `useCallback` | Performance | Cache a function reference | [04 Performance Hooks](04%20Performance%20Hooks.md) |
| `useTransition` | Performance | Mark updates as non-blocking | [04 Performance Hooks](04%20Performance%20Hooks.md) |
| `useDeferredValue` | Performance | Defer a non-critical value | [04 Performance Hooks](04%20Performance%20Hooks.md) |
| `useActionState` | Action | State for an async form action | [05 Action Hooks](05%20Action%20Hooks.md) |
| `useOptimistic` | Action | Instant feedback while a mutation runs | [05 Action Hooks](05%20Action%20Hooks.md) |
| `useFormStatus` | Action | Pending status of the parent form | [05 Action Hooks](05%20Action%20Hooks.md) |
| `useId` | Other | Unique id for accessibility attributes | [06 Advanced Hooks](06%20Advanced%20Hooks.md) |
| `useSyncExternalStore` | Other | Subscribe to an external store | [06 Advanced Hooks](06%20Advanced%20Hooks.md) |
| `useDebugValue` | Other | Label a custom hook in DevTools | [06 Advanced Hooks](06%20Advanced%20Hooks.md) |
| `use` | API | Read a promise or context | [06 Advanced Hooks](06%20Advanced%20Hooks.md) |
| `use*` (yours) | Custom | Reuse stateful logic | [07 Custom Hooks](07%20Custom%20Hooks.md) |

Signatures and pitfalls in one table: [01 Hooks Cheatsheet](../07%20Reference/01%20Hooks%20Cheatsheet.md).

## Decision tree

```mermaid
flowchart TD
  Q["What do you need?"] --> M["Remember something between renders"]
  M --> M1{"Is it shown in the UI?"}
  M1 -->|Yes| M2["useState / useReducer"]
  M1 -->|No| M3["useRef"]

  Q --> E["Talk to an external system"]
  E --> E1{"Must it run before paint?"}
  E1 -->|Yes| E2["useLayoutEffect"]
  E1 -->|No| E3["useEffect"]
  E --> E4["Read latest values without re-running → useEffectEvent"]

  Q --> P["Improve performance"]
  P --> P1["Measure first"]
  P1 --> P2["Expensive calc → useMemo"]
  P1 --> P3["Stable callback → useCallback"]
  P1 --> P4["Non-blocking update → useTransition / useDeferredValue"]
  P1 --> P5["Compiler enabled → usually nothing"]

  Q --> A["Mutate data asynchronously"]
  A --> A1["Form result → useActionState"]
  A --> A2["Instant UI → useOptimistic"]
  A --> A3["Submit button → useFormStatus"]

  Q --> C["Share data deep in the tree"]
  C --> C1["Rare changes → Context"]
```

## Effects are the most misused hook

Before writing `useEffect`, ask:

| Question | If yes |
|---|---|
| Am I synchronizing with something outside React? | Effect is appropriate |
| Am I computing a value from props/state? | Compute during render |
| Am I reacting to a user action? | Event handler |
| Am I resetting state when a prop changes? | Use `key` |
| Am I fetching data that a library/framework could cache? | TanStack Query or a loader |
| Am I subscribing to an external store? | `useSyncExternalStore` |

The full list of anti-patterns: [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect).

## React Compiler and hooks

React Compiler (1.0) memoizes components and values automatically, but it **assumes the Rules of React**. Impure components, conditional hooks, and mutation of props make the compiler's output wrong. Enable the compiler after the code is clean, not instead of cleaning it. See [03 Performance and React Compiler](../05%20Quality/03%20Performance%20and%20React%20Compiler.md).

## Exercise

Take a component with ten hooks and map each one to the table above. For every `useEffect`, write one sentence answering "which external system does this synchronize with?". Delete or move any effect that cannot answer the question.

## Sources

- [react.dev · Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [react.dev · Components and Hooks must be pure](https://react.dev/reference/rules/components-and-hooks-must-be-pure)
- [react.dev · React calls Components and Hooks](https://react.dev/reference/rules/react-calls-components-and-hooks)
- [react.dev · Built-in React Hooks](https://react.dev/reference/react/hooks)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [eslint-plugin-react-hooks](https://react.dev/reference/eslint-plugin-react-hooks)

Verified 2026-12-09.
