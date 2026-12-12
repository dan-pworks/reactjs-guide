# Performance and React Compiler

Performance work has an order: **measure → find the bottleneck → apply the smallest fix → measure again**. React Compiler changes *which* fixes are necessary, but not the order. It also raises the cost of impure code, because the compiler assumes the Rules of React.

## The measure-first workflow

```mermaid
flowchart LR
  M["Measure<br/>Profiler, Performance panel, Web Vitals"] --> F["Find the bottleneck"]
  F --> K{"What kind?"}
  K -->|"Too many renders"| R["Colocate state, split components, pass children"]
  K -->|"Slow render"| S["Memoize, defer, virtualize"]
  K -->|"Slow network"| N["Cache, prefetch, paginate"]
  K -->|"Large bundle"| B["Code split, drop dependencies"]
  R --> V["Measure again"]
  S --> V
  N --> V
  B --> V
```

| Tool | Answers |
|---|---|
| React DevTools **Profiler** | Which components rendered, why, and how long |
| Browser **Performance** panel | Main-thread work, long tasks, layout thrash, paint |
| **Web Vitals** (LCP, INP, CLS) | What users actually feel |
| **Bundle analyzer** | What ships and why |
| React 19.2 **Performance Tracks** | Scheduler and component tracks next to browser tracks |

Start with the user-facing metric. A component that re-renders 40 times but costs 2 ms is not a problem. A 400 ms long task on every keystroke is.

## Fixes that beat memoization

Most wins do not need a hook:

| Fix | Why it works |
|---|---|
| **Move state down** | Only the subtree that needs the value re-renders |
| **Pass `children`** | Elements created by the parent do not re-render when the wrapper's state changes |
| **Split components** | A slow subtree stops depending on unrelated state |
| **Lift content up** | Keep expensive static content out of a stateful component |
| **Use `key` to reset** | Avoids an effect + extra render |
| **Virtualize long lists** | Render 20 rows instead of 5,000 |
| **Defer with `useDeferredValue`** | Keeps typing responsive while a heavy list catches up |
| **Code split routes** | Sends less JavaScript on first load |

```tsx
// ❌ The whole layout re-renders on every keystroke.
function Layout() {
  const [query, setQuery] = useState("");
  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.currentTarget.value)} />
      <ExpensiveSidebar />
    </div>
  );
}

// ✅ The state lives in the small component that needs it.
function Layout() {
  return (
    <div>
      <SearchBox />
      <ExpensiveSidebar />
    </div>
  );
}
```

## React Compiler 1.0

React Compiler is a build-time tool that automatically memoizes components and hook values. It analyzes code that follows the Rules of React and inserts the equivalent of `useMemo`/`useCallback`/`memo` where they help.

| Fact | Detail |
|---|---|
| Status | Stable 1.0 (October 2025) |
| Runtime target | React 19 by default; React 17 and 18 with `target` configured |
| What it optimizes | Components and hooks that follow the Rules of React |
| What it does not fix | Impure renders, mutation of props/state, conditional hooks, missing keys |
| Escape hatches | `"use memo"` to opt in, `"use no memo"` to opt out |

### Install with Vite

```bash
npm install -D babel-plugin-react-compiler @rolldown/plugin-babel
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react, { reactCompilerPreset } from "@vitejs/plugin-react";
import babel from "@rolldown/plugin-babel";

export default defineConfig({
  plugins: [
    react(),
    babel({ presets: [reactCompilerPreset()] }),
  ],
});
```

```ts
// vite.config.ts — React 17/18 projects, or older @vitejs/plugin-react
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [["babel-plugin-react-compiler", { target: "18" }]],
      },
    }),
  ],
});
```

The compiler's Babel plugin must run **first** in the Babel plugin pipeline so it sees original source.

For React 17 or 18, also install the polyfill as a runtime dependency, not a dev dependency:

```bash
npm install react-compiler-runtime@latest
```

### Verify it is working

1. Open React DevTools, Components panel, and look for the **Memo ✨** badge next to component names.
2. Or inspect the build output and confirm `react/compiler-runtime` is imported.
3. Use React 19.2+ Performance Tracks when you need to see scheduling behaviour.

### What changes in your code

| Before compiler | With compiler |
|---|---|
| `useMemo` around every derived array | Delete unless you need identity semantics |
| `useCallback` on every handler | Delete unless a child or effect needs stability |
| `React.memo` on everything | Delete; the compiler memoizes |
| Manual `useMemo` for context values | Often unnecessary, but keep it if consumers depend on identity |

Keep memoization when it is **semantic**, not just an optimization: a stable function passed to an effect dependency, or an object whose identity a third-party library observes.

### The compiler makes purity mandatory

The compiler assumes that a component with the same props and state returns the same result. These break that assumption:

```tsx
// ❌ Mutating a prop: the compiler may cache the first render's output.
function List({ items }: { items: Item[] }) {
  items.sort((a, b) => a.title.localeCompare(b.title));
  return <ul>{items.map((item) => <li key={item.id}>{item.title}</li>)}</ul>;
}

// ✅ Copy, then sort.
function List({ items }: { items: Item[] }) {
  const sorted = items.toSorted((a, b) => a.title.localeCompare(b.title));
  return <ul>{sorted.map((item) => <li key={item.id}>{item.title}</li>)}</ul>;
}
```

Other blockers: reading mutable module variables during render, writing `ref.current` during render, calling `setState` during render, and conditional hooks. Fix these before enabling the compiler, not after.

### Adopting it incrementally

| Step | Action |
|---|---|
| 1 | Enable the hooks lint rules (`react/rules-of-hooks` in oxlint; `eslint-plugin-react-hooks` v6 if you use ESLint) and fix violations |
| 2 | Start in `annotation` mode with `"use memo"` on stable components |
| 3 | Move to `infer` mode and add `"use no memo"` only where the compiler causes a real bug |
| 4 | Remove manual memoization that no longer changes behaviour |
| 5 | Keep a comment and a ticket on every opt-out |

```tsx
function DataGrid() {
  "use no memo"; // TODO(JIRA-123): remove after fixing dynamic row heights
  // ...
}
```

An opt-out without a reason is technical debt.

### Do not enable it blindly on a legacy app

The compiler assumes its inputs are correct. On a codebase with mutation, impure renders, and conditional hooks, it can expose bugs that were previously hidden by re-renders. Fix the rules first; the compiler is not a substitute for correctness.

## Profiling a slow list

```tsx
// 1. Confirm the cost with the Profiler before changing anything.
const visible = useDeferredValue(query);

// 2. Keep the input urgent and the list non-blocking.
<input value={query} onChange={(e) => setQuery(e.currentTarget.value)} />
<List items={visible} />
```

`useDeferredValue` does not make rendering cheaper; it lets React interrupt it. Combine with virtualization when the list is long.

## Bundle and network

| Symptom | Fix |
|---|---|
| Large initial JS | Route-level `lazy`, dynamic `import()`, drop unused dependencies |
| Slow data on navigation | Prefetch on hover, cache with TanStack Query, framework loader |
| Duplicate requests | One query key, `staleTime`, deduplication |
| Layout shift | Reserve space for images and skeletons |
| Slow interaction | Break long tasks, defer non-critical work, move work to a worker |

## Checklist

- [ ] I measured before changing code.
- [ ] I know whether the bottleneck is renders, computation, network, or bundle.
- [ ] I tried colocating state and passing `children` before memoizing.
- [ ] Any `useMemo`/`useCallback` I kept has a reason beyond habit.
- [ ] The compiler is enabled only after the Rules of React are followed.
- [ ] Every `"use no memo"` has an owner and a removal plan.
- [ ] The change improved a measured metric.

## Exercise

Profile a 5,000-row filterable table.

1. Record the baseline typing latency.
2. Move the filter input into its own component and re-measure.
3. Add `useDeferredValue` and re-measure.
4. Enable React Compiler, delete manual memoization, and re-measure.
5. Record which change produced the largest win and why.

## Sources

- [react.dev · React Compiler](https://react.dev/learn/react-compiler)
- [react.dev · React Compiler installation](https://react.dev/learn/react-compiler/installation)
- [react.dev · Compiler directives](https://react.dev/reference/react-compiler/directives)
- [react.dev · Compiler target](https://react.dev/reference/react-compiler/target)
- [react.dev · React Compiler v1.0](https://react.dev/blog/2025/10/07/react-compiler-1)
- [react.dev · React 19.2 · Performance Tracks](https://react.dev/blog/2025/10/01/react-19-2#performance-tracks)
- [react.dev · useDeferredValue](https://react.dev/reference/react/useDeferredValue)
- [react.dev · Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [web.dev · Core Web Vitals](https://web.dev/vitals/)

Verified 2026-12-09.
