# State and Context Hooks

State hooks make a component remember values. Context hooks make a value available to a subtree. Together they cover most "where does this data live?" questions.

---

## `useState`

### Signature

```ts
function useState<S>(initialState: S | (() => S)): [S, Dispatch<SetStateAction<S>>];
function useState<S = undefined>(): [S | undefined, Dispatch<SetStateAction<S | undefined>>];

type SetStateAction<S> = S | ((previous: S) => S);
```

### Purpose

Declares a state variable that survives renders and triggers a re-render when changed.

```tsx
type Status = "idle" | "loading" | "success" | "error";

export function SaveButton() {
  const [status, setStatus] = useState<Status>("idle");

  async function save() {
    setStatus("loading");
    try {
      await api.save();
      setStatus("success");
    } catch {
      setStatus("error");
    }
  }

  return (
    <button onClick={save} disabled={status === "loading"}>
      {status === "loading" ? "Saving…" : "Save"}
    </button>
  );
}
```

### Lazy initialization

Pass a function when the initial value is expensive. React calls it once.

```tsx
const [rows, setRows] = useState<Task[]>(() => readTasksFromStorage());
```

Do not call it: `useState(readTasksFromStorage())` runs the function on every render.

### Updater functions

Use them when the next state depends on the previous value.

```tsx
setCount((c) => c + 1);
setItems((prev) => [...prev, item]);
setUser((prev) => (prev ? { ...prev, name } : prev));
```

### Resetting state

State persists while the component stays in the same position. Change `key` to force a fresh instance.

```tsx
<Editor key={documentId} documentId={documentId} />
```

### `useState` pitfalls

| Pitfall | Fix |
|---|---|
| Mutating objects/arrays | Copy every changed level |
| Three `setCount(count + 1)` calls | Use the updater form |
| Storing derived data | Compute during render |
| Mirroring a prop in state | Render the prop; or reset with `key` |
| Reading state right after setting it | Use the value you computed |
| Initializer called on every render | Pass a function |

---

## `useReducer`

### Signature

```ts
function useReducer<S, A>(
  reducer: (state: S, action: A) => S,
  initialState: S,
): [S, Dispatch<A>];

function useReducer<S, A, I>(
  reducer: (state: S, action: A) => S,
  initialArg: I,
  init: (arg: I) => S,
): [S, Dispatch<A>];
```

### Purpose

Moves state transitions into a pure function. Prefer it when the next state depends on many fields, when actions describe *what happened*, or when you want to test transitions without rendering.

```tsx
type Task = { id: string; title: string; done: boolean };

type State = { tasks: Task[]; filter: "all" | "open" | "done" };
type Action =
  | { type: "added"; task: Task }
  | { type: "toggled"; id: string }
  | { type: "filtered"; filter: State["filter"] };

const initialState: State = { tasks: [], filter: "all" };

function assertNever(value: never): never {
  throw new Error(`Unhandled action: ${JSON.stringify(value)}`);
}

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "added":
      return { ...state, tasks: [...state.tasks, action.task] };
    case "toggled":
      return {
        ...state,
        tasks: state.tasks.map((task) =>
          task.id === action.id ? { ...task, done: !task.done } : task,
        ),
      };
    case "filtered":
      return { ...state, filter: action.filter };
    default:
      return assertNever(action);
  }
}

export function useTasks() {
  const [state, dispatch] = useReducer(reducer, initialState);
  return { state, dispatch };
}
```

### Reducer rules

- It must be **pure**: no mutation, no network, no side effects.
- Return the previous state object if nothing changes (React bails out).
- Use a discriminated union for actions, not `{ type: string; payload?: any }`.
- End with `assertNever(action)` so adding an action type is a compile error, not a silent no-op.

### `useReducer` vs `useState`

| Use `useState` when… | Use `useReducer` when… |
|---|---|
| One or two independent values | Many related values |
| Simple, local updates | Transitions depend on previous state |
| The setter is enough | You want named events (`added`, `toggled`) |
| No need to test transitions alone | The reducer deserves unit tests |

`dispatch` has a stable identity, so it is safe to omit from effect dependencies.

---

## `useContext`

### Signature

```ts
function useContext<T>(context: Context<T>): T;
```

### Purpose

Reads the value from the nearest provider above the component. React re-renders consumers when the value changes.

```tsx
type Session = { user: { id: string; name: string }; signOut: () => void };

const SessionContext = createContext<Session | null>(null);

export function SessionProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<Session["user"] | null>(null);

  const value = useMemo<Session | null>(
    () => (user ? { user, signOut: () => setUser(null) } : null),
    [user],
  );

  return <SessionContext value={value}>{children}</SessionContext>;
}

export function useSession(): Session {
  const session = useContext(SessionContext);
  if (!session) throw new Error("useSession must be used inside SessionProvider");
  return session;
}
```

Usage:

```tsx
function UserMenu() {
  const { user, signOut } = useSession();
  return (
    <nav>
      <span>{user.name}</span>
      <button onClick={signOut}>Sign out</button>
    </nav>
  );
}
```

### Context rules

- The provider must be **above** the consumer in the tree.
- A component cannot read a provider it returns itself.
- All consumers re-render when the value changes; memoize object values.
- `memo` does not block context updates.
- Split contexts by update frequency (session vs theme vs toast queue).
- The `createContext` object must be the same module instance; duplicated packages break it.

### The null-guard pattern

`createContext<T | null>(null)` forces every consumer to handle the missing-provider case. Wrap `useContext` in a custom hook that throws a useful error, and the rest of the app gets a non-null `T`.

### When context is the wrong tool

| Smell | Better option |
|---|---|
| Value changes on every keystroke | Local state / external store |
| Server data | TanStack Query |
| One or two levels of props | Plain props |
| A single subtree's UI state | `useState` in that subtree |

See [02 State Management and Data Fetching](../04%20Architecture/02%20State%20Management%20and%20Data%20Fetching.md).

---

## Choosing between them

| Data | Tool |
|---|---|
| Input draft, toggle, selected tab | `useState` |
| Multi-field wizard with transitions | `useReducer` |
| Theme, locale, current session | Context + `useState` |
| Server list/detail | TanStack Query |
| URL filters | Router search params |

## Testing

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, test } from "vitest";

test("increments the counter", async () => {
  render(<Counter />);
  await userEvent.click(screen.getByRole("button", { name: /increment/i }));
  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

Test the rendered behaviour, not the hook internals. Reducers are the exception: test them directly as pure functions.

## Exercise

1. Rewrite a component with four related `useState` calls as one `useReducer` with a typed action union.
2. Add a `SessionProvider` with a null-guarded `useSession`.
3. Write a unit test for the reducer and a component test for the provider.

## Sources

- [react.dev · useState](https://react.dev/reference/react/useState)
- [react.dev · useReducer](https://react.dev/reference/react/useReducer)
- [react.dev · useContext](https://react.dev/reference/react/useContext)
- [react.dev · Managing State](https://react.dev/learn/managing-state)
- [react.dev · Extracting State Logic into a Reducer](https://react.dev/learn/extracting-state-logic-into-a-reducer)
- [react.dev · Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [react.dev · Using TypeScript](https://react.dev/learn/typescript)

Verified 2026-12-09.
