# Debugging Playbook

Debugging React is mostly deciding **which category** a bug belongs to: render logic, state, effects, data, or environment. This note is a lookup table plus the workflows that find the cause faster than reading code.

## First: reproduce it small

| Step | Question |
|---|---|
| 1 | Can I reproduce it in one route/component? |
| 2 | Does it happen in production build or only dev? |
| 3 | Does it happen with StrictMode off? (Diagnostic only — turn it back on.) |
| 4 | Does it happen with the React Compiler off? |
| 5 | What changed since it last worked? |

Bisect by deleting: comment out half the tree, then half of that. A minimal reproduction is 80% of the fix.

## The triage flow

```mermaid
flowchart TD
  B["Bug"] --> Q{"Is the UI wrong<br/>or is it crashing?"}
  Q -->|Crashing| E["Read the stack trace<br/>→ Error boundary/log"]
  Q -->|Wrong UI| S{"Does state have<br/>the expected value?"}
  S -->|No| ST["State/event bug"]
  S -->|Yes| R["Render/props bug"]
  E --> X{"Error in render,<br/>event, or async?"}
  X -->|Render| EB["Error boundary + component stack"]
  X -->|Event| H["try/catch + local error state"]
  X -->|Async| P["catch/rejected promise + query state"]
  ST --> SC{"Set in handler<br/>or effect?"}
  SC -->|Handler| H2["Log event value, check closure"]
  SC -->|Effect| EF["Deps, cleanup, StrictMode"]
```

## Read the error before the code

React's dev errors are specific. Match the message:

| Message | Cause | Fix |
|---|---|---|
| `Too many re-renders` | `setState` called during render, or update loop | Move the update to a handler/effect; guard the condition |
| `Maximum update depth exceeded` | Effect sets state it depends on | Remove the dep, compare before setting, or restructure |
| `Rendered more hooks than during the previous render` | Conditional/early-return hook | Move hooks above the return |
| `Cannot update a component while rendering a different component` | Calling a setter during another component's render | Move it to an event or effect |
| `Objects are not valid as a React child` | Rendering an object/array of objects | Render a field, or map to elements |
| `Each child in a list should have a unique "key"` | Missing/duplicate key | Use a stable data id |
| `Hydration failed` / `Text content does not match` | Server and client rendered different output | Move browser-only values into effects; use `useId` |
| `not wrapped in act(...)` (test) | State updated outside React's awareness | `await` the user event; use `findBy*` |
| `Invalid hook call` | Two React copies, or hook outside a component | Deduplicate React; check imports |
| `Cannot read properties of undefined` | Data not loaded yet | Handle loading/empty; optional chaining; narrow types |

## State bugs

### The value is stale

```tsx
// ❌ Logs the previous value: state is a snapshot.
function handleClick() {
  setCount(count + 1);
  console.log(count); // old value
}

// ✅ Compute the next value once.
function handleClick() {
  const next = count + 1;
  setCount(next);
  console.log(next);
}
```

### The update is lost

```tsx
// ❌ Three reads of the same snapshot → one increment.
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);

// ✅ Updaters queue and apply in order.
setCount((c) => c + 1);
setCount((c) => c + 1);
setCount((c) => c + 1);
```

### The object update does nothing

React compares with `Object.is`. A mutation keeps the reference.

```tsx
// ❌
todos.push(todo);
setTodos(todos);

// ✅
setTodos((prev) => [...prev, todo]);
```

If the UI updates only sometimes, check whether you are mutating. `Object.freeze` in development makes mutations throw:

```ts
// Debug only: freeze state to catch accidental mutation.
const [todos, setTodos] = useState(() => Object.freeze([...]));
```

## Effect bugs

### It runs twice in development

That is `StrictMode` verifying your cleanup. It is not a production bug. Either:

- write cleanup that fully undoes setup (correct), or
- find the effect that should not exist (better).

Do not remove `StrictMode` to hide it. See [03 Effect Hooks](../03%20Hooks/03%20Effect%20Hooks.md).

### It runs forever

An effect that sets state it depends on loops. Common causes:

| Cause | Fix |
|---|---|
| Object/array dependency recreated every render | Depend on primitives, or memoize the source |
| `setState` unconditionally in the effect | Compare first: `if (value !== prev) setValue(value)` |
| Function dependency recreated every render | Move it inside, `useCallback`, or `useEffectEvent` |
| Fetch effect without cancellation | `AbortController` + cleanup |

### It has a stale closure

```tsx
// ❌ The interval always logs the first `step`.
useEffect(() => {
  const id = setInterval(() => console.log(step), 1000);
  return () => clearInterval(id);
}, []);

// ✅ Read the latest value without restarting the interval.
const onTick = useEffectEvent(() => console.log(step));
useEffect(() => {
  const id = setInterval(onTick, 1000);
  return () => clearInterval(id);
}, []);
```

### A dependency "fix" broke it

Removing a dependency silences the warning and creates a stale closure. Fix the source of instability instead: define the function inside the effect, or move the object creation out.

## Render bugs

| Symptom | Check |
|---|---|
| Child does not update | Is the prop actually changing? Is the parent re-rendering? |
| State resets unexpectedly | Is the component's position or `key` changing? |
| State sticks to the wrong row | Are you using array index as `key`? |
| Layout jumps | Images without dimensions, skeletons with different height |
| Click handler runs on mount | `onClick={save()}` instead of `onClick={save}` |
| Whole page re-renders on every keystroke | State is too high in the tree |

### Inspecting props and state

React DevTools → Components:

- Select a component and read its props, hooks, and source location.
- Use the **highlight updates** option to see what re-renders.
- Use the Profiler to record why a component rendered.

Add temporary logs at the top of a component, but label them so you can delete them:

```tsx
console.log("[TaskItem]", { id: task.id, done: task.done });
```

Log the **values**, not just a string. Objects collapse in the console; pass them as a second argument.

## Data bugs

| Symptom | Likely cause | Fix |
|---|---|---|
| Flicker between loading and data | Query key changes on every render | Stable key, primitives only |
| Duplicate requests | Multiple components, no cache | One query key; shared hook |
| Old data after mutation | No invalidation | `invalidateQueries` in `onSettled` |
| Optimistic row never disappears | Source list not updated | Invalidate or return the saved item |
| Infinite refetch | Query key includes a new object/array | Serialize the key |
| 401 loop | No refresh handling | Interceptor + retry limit |

Open React Query DevTools to see every query, its key, state, and refetch count. If the key changes on every render, the network tab shows a request storm.

## Crashes

Add an Error Boundary around regions that can fail. It shows the component stack in development and the fallback in production.

```tsx
<ErrorBoundary fallback={<p role="alert">This panel failed to load.</p>}>
  <Chart />
</ErrorBoundary>
```

Error boundaries do **not** catch event handlers, async errors, or server errors. Those need `try`/`catch` and a visible error state.

See [03 Routing, Error Boundaries, Suspense, and Folder Structure](../04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md).

## React Compiler issues

| Symptom | Check |
|---|---|
| Output changes after enabling the compiler | An impure render: mutation, `ref.current` write, module variable, `setState` during render |
| A component stops updating | Is it reading a mutable value the compiler cannot track? |
| A hook misbehaves | Is the hook called conditionally? |
| Need to confirm | Add `"use no memo"` to one component and compare |

An opt-out is a temporary diagnostic, not a fix. File it with a reason.

## Environment issues

| Symptom | Cause | Fix |
|---|---|---|
| Works locally, breaks in prod | Env vars, base path, case-sensitive imports | Check build output and `VITE_` values |
| Blank page after deploy | SPA deep link 404 | Rewrite to `index.html` |
| Styles missing in prod | CSS import removed by tree-shaking or wrong path | Check the built CSS bundle |
| `process is not defined` | Node globals in browser code | Use `import.meta.env` |
| Slow first load only | Bundle size, no code splitting | Analyze bundle, lazy routes |

## A five-minute method

1. **Reproduce** in the smallest route.
2. **Read** the console and the full stack trace.
3. **Inspect** props/state in React DevTools.
4. **Log** the inputs at the boundary where behaviour diverges.
5. **Bisect** by disabling half the tree or half the effects.
6. **Fix the cause**, not the warning.
7. **Add a test** that fails without the fix.

## Exercise

Take a component that fetches a user, shows a form, and toggles a setting. Introduce these bugs one at a time, then find each with the method above:

1. A missing dependency causing a stale name.
2. An effect that sets state unconditionally.
3. An index key on a reorderable list.
4. A query key that includes a new object each render.
5. An event handler called during render.

## Sources

- [react.dev · Error messages](https://react.dev/errors)
- [react.dev · React Compiler debugging](https://react.dev/learn/react-compiler/debugging)
- [react.dev · React Developer Tools](https://react.dev/learn/react-developer-tools)
- [react.dev · StrictMode](https://react.dev/reference/react/StrictMode)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [react.dev · useEffectEvent](https://react.dev/reference/react/useEffectEvent)
- [TanStack Query · Devtools](https://tanstack.com/query/latest/docs/framework/react/devtools)
- [React Router · Error handling](https://reactrouter.com/start/framework/route-module#errorboundary)

Verified 2026-12-09.
