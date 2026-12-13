# State and One-Way Data Flow

State is a component's memory. It survives renders, and changing it schedules a new render. Everything else in this note follows from one fact: **state is a snapshot, not a mutable variable**.

## The two values `useState` returns

```tsx
const [count, setCount] = useState(0);
//     ^        ^
//   snapshot   request a new render with a new snapshot
```

- `count` is the value for **this render**.
- `setCount` does not change `count` in the running function. It tells React to render again.

```tsx
function handleClick() {
  setCount(count + 1); // count is 0 -> asks for 1
  setCount(count + 1); // still reads 0 -> asks for 1
  setCount(count + 1); // still reads 0 -> asks for 1
  // Result: one render with count === 1.
}
```

Use the updater form when the next value depends on the previous one:

```tsx
setCount((c) => c + 1);
setCount((c) => c + 1);
setCount((c) => c + 1);
// Result: one render with count === 3.
```

React queues updaters and applies them in order. The updater must be pure.

## Batching

React batches state updates inside event handlers and effects, then renders once. Do not rely on intermediate renders.

```tsx
function handleSave() {
  setName("Ada");       // one render
  setRole("admin");     // with both values
  setDirty(false);
}
```

If you need the next value immediately, compute it before setting:

```tsx
const next = count + 1;
setCount(next);
doSomethingWith(next);
```

## State updates must be immutable

React compares the previous and next state with `Object.is`. Mutating an object keeps the same reference, so React may skip the render.

```tsx
// ❌ Same array reference; React sees no change.
todos.push(newTodo);
setTodos(todos);

// ✅ New array.
setTodos((prev) => [...prev, newTodo]);
```

Objects and nested data:

```tsx
// ❌ Mutates the existing user.
user.address.city = "Paris";
setUser(user);

// ✅ Copies every changed level.
setUser((prev) => ({
  ...prev,
  address: { ...prev.address, city: "Paris" },
}));
```

Deeply nested updates are a signal to flatten the state. See [02 State Structure, Lists, Keys, and Conditional Rendering](02%20State%20Structure%2C%20Lists%2C%20Keys%2C%20and%20Conditional%20Rendering.md).

## Derived values are not state

If a value can be computed from props or state, compute it during render.

```tsx
// ❌ Duplicated state that can drift.
const [total, setTotal] = useState(0);
useEffect(() => setTotal(items.reduce((sum, i) => sum + i.price, 0)), [items]);

// ✅ Derived during render.
const total = items.reduce((sum, i) => sum + i.price, 0);
```

Add `useMemo` only when the computation is measurably expensive. See [04 Performance Hooks](../03%20Hooks/04%20Performance%20Hooks.md).

## One-way data flow

```mermaid
flowchart TD
  P["Parent owns state"] -->|value + onChange| C["Child"]
  C -->|calls onChange(next)| P
  P -->|new value| C
```

The child never writes the parent's state directly. It calls a callback. This makes changes traceable to a single owner.

### Lifting state

When two siblings need the same data, move it to their closest common parent.

```tsx
type Temperature = { celsius: number };

export function Calculator() {
  const [temperature, setTemperature] = useState<Temperature>({ celsius: 20 });

  return (
    <div>
      <CelsiusInput
        value={temperature.celsius}
        onChange={(celsius) => setTemperature({ celsius })}
      />
      <FahrenheitOutput celsius={temperature.celsius} />
    </div>
  );
}
```

### Controlled vs uncontrolled

| | Controlled | Uncontrolled |
|---|---|---|
| Source of truth | React state | The DOM |
| Read value | `value` + `onChange` | `ref` or `FormData` |
| Validation as you type | Easy | Harder |
| Best for | Most forms, dynamic UI | File inputs, simple forms, progressive enhancement |

```tsx
// Controlled
const [email, setEmail] = useState("");
<input value={email} onChange={(e) => setEmail(e.currentTarget.value)} />;

// Uncontrolled
const inputRef = useRef<HTMLInputElement>(null);
<input ref={inputRef} defaultValue="" />;
```

See [03 Events and Forms](03%20Events%20and%20Forms.md).

## Resetting state with `key`

React keeps state for as long as a component stays in the same position. To reset it deliberately, change its `key`.

```tsx
{selectedId ? <Editor key={selectedId} documentId={selectedId} /> : <EmptyState />}
```

Selecting a different document mounts a fresh editor with fresh state. This is usually cleaner than synchronizing state in an effect.

## Async updates

After an `await`, the state variable you captured is stale. Use the updater form, or read the value you just fetched.

```tsx
async function loadNextPage() {
  const nextPage = await fetchPage(page + 1);
  setPage((p) => p + 1); // correct even if page changed meanwhile
  setItems((prev) => [...prev, ...nextPage]);
}
```

Avoid setting state on an unmounted component by cancelling the work:

```tsx
useEffect(() => {
  const controller = new AbortController();
  load(controller.signal).catch((error) => {
    if (error instanceof DOMException && error.name === "AbortError") return;
    setError(error);
  });
  return () => controller.abort();
}, []);
```

## State ownership checklist

- [ ] Every piece of state has exactly one owner.
- [ ] Nothing derivable is stored.
- [ ] Nothing is duplicated across two state variables.
- [ ] Updates create new objects/arrays.
- [ ] The owner is the closest common parent of all consumers.
- [ ] State resets happen through `key`, not effects.

## Exercise

Build a shopping cart with `items`, a quantity stepper, and a total. Keep only `items` in state, derive the total, update quantities immutably, and lift the cart state so a header badge and a cart page both read it.

## Sources

- [react.dev · State: A Component's Memory](https://react.dev/learn/state-a-components-memory)
- [react.dev · Render and Commit](https://react.dev/learn/render-and-commit)
- [react.dev · State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)
- [react.dev · Queueing a Series of State Updates](https://react.dev/learn/queueing-a-series-of-state-updates)
- [react.dev · Updating Objects in State](https://react.dev/learn/updating-objects-in-state)
- [react.dev · Updating Arrays in State](https://react.dev/learn/updating-arrays-in-state)
- [react.dev · Sharing State Between Components](https://react.dev/learn/sharing-state-between-components)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)

Verified 2026-12-09.
