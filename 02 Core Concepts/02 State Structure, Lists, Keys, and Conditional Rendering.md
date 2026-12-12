# State Structure, Lists, Keys, and Conditional Rendering

Most state bugs are structural, not syntactic. This note covers how to shape state so impossible states cannot happen, and how React renders collections and branches.

## Five principles for state structure

| Principle | Smell | Fix |
|---|---|---|
| **Group related state** | `x` and `y` always change together | One object `{ x, y }` |
| **Avoid contradictions** | `isLoading` and `isError` both true | One `status` union |
| **Avoid redundancy** | `fullName` duplicates `firstName` + `lastName` | Derive it |
| **Avoid duplication** | Same item in two arrays | Store ids, derive lookups |
| **Avoid deep nesting** | Five spread levels per update | Flatten or normalize |

### Group related state

```tsx
// ❌ Can drift: one updated without the other.
const [x, setX] = useState(0);
const [y, setY] = useState(0);

// ✅ Always consistent.
const [position, setPosition] = useState({ x: 0, y: 0 });
```

### Make impossible states impossible

```tsx
// ❌ Four booleans = 16 combinations, most invalid.
const [isLoading, setIsLoading] = useState(false);
const [isError, setIsError] = useState(false);
const [data, setData] = useState<Task[] | null>(null);
const [error, setError] = useState<Error | null>(null);

// ✅ Four valid states, no contradictions.
type RequestState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };

const [state, setState] = useState<RequestState<Task[]>>({ status: "idle" });
```

Render with an exhaustive switch:

```tsx
function TaskList({ state }: { state: RequestState<Task[]> }) {
  switch (state.status) {
    case "idle":
      return <p>No search yet.</p>;
    case "loading":
      return <Spinner />;
    case "error":
      return <ErrorPanel error={state.error} />;
    case "success":
      return <ul>{state.data.map((task) => <TaskItem key={task.id} task={task} />)}</ul>;
  }
}
```

### Do not mirror props in state

```tsx
// ❌ Stale when the prop changes; needs an effect to sync.
function Message({ text }: { text: string }) {
  const [message, setMessage] = useState(text);
  useEffect(() => setMessage(text), [text]);
  return <p>{message}</p>;
}

// ✅ Render the prop.
function Message({ text }: { text: string }) {
  return <p>{text}</p>;
}
```

If you truly need to reset state when a prop changes, remount with `key`.

## Rendering lists

```tsx
type Task = { id: string; title: string; done: boolean };

export function TaskList({ tasks }: { tasks: Task[] }) {
  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>{task.title}</li>
      ))}
    </ul>
  );
}
```

`map` returns an array of elements; React renders arrays without a wrapper.

### Keys

A key tells React which element is which across renders. It must be:

- **unique among siblings**;
- **stable** across renders;
- **derived from data** (database id, UUID, slug).

| Key choice | Safe? | Why |
|---|---|---|
| `task.id` | ✅ | Stable and unique |
| `crypto.randomUUID()` during render | ❌ | New key every render; remounts everything |
| Array index | ⚠️ | Breaks on insert, delete, reorder, or sort |
| Index for a static, never-changing list | ✅ | Acceptable only if the list is truly static |
| `useId()` | ❌ | It identifies a component instance, not a data item |

Index keys cause real bugs: input state sticking to the wrong row, animations jumping, and rows losing focus.

### Filtering and sorting

Do it before mapping; do not mutate the source array.

```tsx
const visible = tasks
  .filter((task) => (filter === "open" ? !task.done : true))
  .toSorted((a, b) => a.title.localeCompare(b.title));
```

`toSorted` returns a new array (ES2023). If your target lacks it, use `[...tasks].sort(...)`.

## Conditional rendering

| Pattern | Use for | Example |
|---|---|---|
| `cond ? <A /> : <B />` | Two alternatives | Loading vs content |
| `cond && <A />` | Show or nothing | Optional badge |
| Early return | Whole-component state | `if (isLoading) return <Spinner />` |
| Variable + render | Complex branches | `let content; if (...) ...` |
| `null` | Explicitly render nothing | `return null` |

### The `0` trap

```tsx
// ❌ Renders 0 when count is 0.
{count && <Badge>{count}</Badge>}

// ✅ Explicit boolean.
{count > 0 && <Badge>{count}</Badge>}

// ✅ Or a ternary with null.
{count ? <Badge>{count}</Badge> : null}
```

`&&` returns the left operand when it is falsy, and React renders numbers. `false`, `null`, `undefined`, and `""` render nothing; `0` and `NaN` render.

### Keep branches declarative

```tsx
function Status({ state }: { state: RequestState<Task[]> }) {
  if (state.status === "loading") return <Spinner />;
  if (state.status === "error") return <ErrorPanel error={state.error} />;
  if (state.status === "idle") return <EmptyState />;
  return <TaskList tasks={state.data} />;
}
```

Early returns read top-to-bottom and keep each branch small. Extract a component when the JSX grows.

## Normalizing collections

When the same entity appears in multiple places, store it once by id.

```tsx
type Store = {
  tasksById: Record<string, Task>;
  order: string[];
};

const byId = Object.fromEntries(tasks.map((task) => [task.id, task]));
```

This avoids "update two arrays" bugs and makes lookups O(1).

## Exercise

Refactor a dashboard that uses `isLoading`, `isError`, `data`, and `error` into a single `RequestState`. Render it with an exhaustive switch, add an empty state, and replace every index key with a stable id. Then add a filter that never mutates the original array.

## Sources

- [react.dev · Choosing the State Structure](https://react.dev/learn/choosing-the-state-structure)
- [react.dev · Rendering Lists](https://react.dev/learn/rendering-lists)
- [react.dev · Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [react.dev · Preserving and Resetting State](https://react.dev/learn/preserving-and-resetting-state)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [MDN · Array.prototype.toSorted](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)

Verified 2026-12-09.
