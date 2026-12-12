# TypeScript Cheatsheet and Glossary

Two references in one place: the TypeScript patterns React code needs every day, and the vocabulary React documentation assumes you know.

## Part 1 — TypeScript patterns

### Props

```tsx
type ButtonProps = {
  variant: "primary" | "secondary";
  onClick: () => void;
  children: React.ReactNode;
  disabled?: boolean;
};
```

| Pattern | Use for |
|---|---|
| `type` | Props, unions, function types (default choice) |
| `interface` | Public object shapes you expect others to extend |
| `React.ComponentProps<"button">` | Wrapping a native element |
| `React.PropsWithChildren<P>` | `P & { children?: ReactNode }` |
| `Pick<T, K>` / `Omit<T, K>` | Narrowing or removing fields |
| `Partial<T>` | Drafts, patch objects |
| `Readonly<T>` | Data that must not be mutated |
| `Record<K, V>` | Lookup tables |

### Union vs boolean flags

```tsx
// ❌ 8 combinations, most invalid.
type State = { isLoading: boolean; isError: boolean; isEmpty: boolean };

// ✅ 4 valid states.
type State =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "error"; error: Error }
  | { status: "success"; data: Task[] };
```

Exhaustiveness check:

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}

switch (state.status) {
  case "idle": /* ... */ break;
  case "loading": /* ... */ break;
  case "error": /* ... */ break;
  case "success": /* ... */ break;
  default: assertNever(state);
}
```

### Discriminated unions for variants

```tsx
type LinkButtonProps =
  | { href: string; onClick?: never; children: React.ReactNode }
  | { href?: never; onClick: () => void; children: React.ReactNode };
```

Illegal combinations become compile errors.

### Generics

```tsx
type Option<T> = { value: T; label: string };

type SelectProps<T> = {
  options: ReadonlyArray<Option<T>>;
  value: T;
  onChange: (value: T) => void;
};

export function Select<T>({ options, value, onChange }: SelectProps<T>) {
  return (
    <select
      value={options.findIndex((option) => option.value === value)}
      onChange={(event) => {
        const next = options[Number(event.currentTarget.value)];
        if (next) onChange(next.value);
      }}
    >
      {options.map((option, index) => (
        <option key={option.label} value={index}>
          {option.label}
        </option>
      ))}
    </select>
  );
}
```

Inference flows from `options`, so call sites rarely need explicit type arguments.

### `satisfies`

Checks the shape without widening the literal types.

```ts
const routes = {
  home: "/",
  tasks: "/tasks",
  task: "/tasks/:taskId",
} satisfies Record<string, `/${string}`>;

type RouteName = keyof typeof routes; // "home" | "tasks" | "task"
```

### Deriving types

```ts
// From a function
type Task = Awaited<ReturnType<typeof fetchTasks>>[number];

// From a schema
const taskSchema = z.object({ id: z.string(), title: z.string() });
type Task = z.infer<typeof taskSchema>;

// From a component
type ButtonProps = React.ComponentProps<typeof Button>;

// From a const array
const priorities = ["low", "medium", "high"] as const;
type Priority = (typeof priorities)[number];
```

One source of truth beats duplicated interfaces.

### Event types

| Handler | Type |
|---|---|
| Input change | `React.ChangeEvent<HTMLInputElement>` |
| Textarea change | `React.ChangeEvent<HTMLTextAreaElement>` |
| Select change | `React.ChangeEvent<HTMLSelectElement>` |
| Form submit | `React.FormEvent<HTMLFormElement>` |
| Button click | `React.MouseEvent<HTMLButtonElement>` |
| Keyboard | `React.KeyboardEvent<HTMLInputElement>` |
| Focus/blur | `React.FocusEvent<HTMLInputElement>` |
| Drag | `React.DragEvent<HTMLDivElement>` |
| Inline style | `React.CSSProperties` |

Annotate extracted handlers; inline handlers infer automatically.

### Hooks

```tsx
const [user, setUser] = useState<User | null>(null);
const inputRef = useRef<HTMLInputElement>(null);
const [state, dispatch] = useReducer(reducer, initialState); // inferred from reducer
const value = useContext(ThemeContext); // T | null if created that way
const deferred = useDeferredValue(query); // inferred
const [result, action, isPending] = useActionState(actionFn, initialState);
```

### `unknown` at boundaries

```ts
const json: unknown = await response.json();
const tasks = taskListSchema.parse(json); // typed, or throws
```

Never `any`. `unknown` forces validation; `any` disables it.

### Strict-mode extras

| Option | Effect |
|---|---|
| `strict` | Enables the full family of checks |
| `noUncheckedIndexedAccess` | `array[0]` is `T \| undefined` |
| `noImplicitOverride` | Requires `override` on class members |
| `verbatimModuleSyntax` | Requires `import type` for types |
| `exactOptionalPropertyTypes` | `foo?: string` is not `string \| undefined` |

### Common compiler errors

| Error | Meaning | Fix |
|---|---|---|
| `Type 'X' is not assignable to type 'Y'` | Shape mismatch | Read both types; narrow with a union |
| `Object is possibly 'undefined'` | `noUncheckedIndexedAccess` or optional field | Guard, default, or early return |
| `Property does not exist on type 'never'` | Exhaustive switch plus a stray case | Check the discriminant |
| `Type 'Promise<T>' is not assignable to 'T'` | Forgot `await` | Await in an async function |
| `JSX element type has no construct signatures` | Lowercase component or wrong import | `PascalCase`, correct import |
| `Cannot find module './X'` | Wrong path or missing extension config | Check casing and `moduleResolution` |
| `'React' refers to a UMD global` | Missing import in a module | `import type { ... } from "react"` |

## Part 2 — Glossary

| Term | Meaning |
|---|---|
| **Component** | A function that returns JSX. React calls it; you do not. |
| **Props** | Read-only inputs passed from parent to child. |
| **State** | Memory owned by a component; changing it schedules a render. |
| **JSX** | Syntax that compiles to `createElement`/`jsx` calls. |
| **Element** | An immutable description of UI (`{ type, props, key }`). |
| **Render** | React calling components to compute the next tree. Must be pure. |
| **Commit** | React applying DOM changes after rendering. |
| **Reconciliation** | Diffing the new tree against the previous one. |
| **Key** | Identity hint for siblings during reconciliation. |
| **Lifting state** | Moving state to the closest common parent. |
| **Controlled input** | Input whose value comes from React state. |
| **Uncontrolled input** | Input whose value lives in the DOM. |
| **Ref** | Mutable box (`{ current }`) that does not trigger renders. |
| **Effect** | Code that synchronizes with an external system after commit. |
| **Cleanup** | Function returned by an effect, run before re-setup and on unmount. |
| **Dependency array** | Reactive values that decide when an effect/memo re-runs. |
| **Stale closure** | A function capturing an old render's values. |
| **Context** | A value provided to a subtree without prop drilling. |
| **Provider** | The component that supplies a context value. |
| **Memoization** | Reusing a previous result while inputs are unchanged. |
| **Transition** | A non-blocking state update. |
| **Action** | An async function used with forms/transitions. |
| **Optimistic update** | Showing the expected result before the server confirms. |
| **Suspense** | Rendering a fallback while a subtree is not ready. |
| **Error boundary** | Component that catches render errors in its subtree. |
| **Portal** | Rendering children into a different DOM node. |
| **Hydration** | Attaching React to server-rendered HTML. |
| **SSR** | Server-side rendering per request. |
| **SSG** | Static generation at build time. |
| **CSR** | Client-side rendering in the browser. |
| **RSC** | React Server Components; components that never ship to the client. |
| **Server Function** | A server-side function callable from the client (framework feature). |
| **Fast Refresh** | Dev-time hot reload that preserves state. |
| **StrictMode** | Dev-only checks that double-invoke renders and effects. |
| **React Compiler** | Build-time automatic memoization that assumes the Rules of React. |
| **Rules of Hooks** | Hooks only at the top level of components/custom hooks. |
| **Rules of React** | Components and hooks must be pure; no mutation during render. |
| **Tearing** | Different components reading different values from one store in a render. |
| **View Transition** | Animated transition between UI states, stable in React 19.3. |
| **Activity** | React 19.2 component that hides a subtree while preserving its state. |

## Quick lookup

| I want to… | Type or tool |
|---|---|
| Type a native wrapper | `React.ComponentProps<"button">` |
| Type children | `React.ReactNode` |
| Type a setter | `React.Dispatch<React.SetStateAction<T>>` |
| Type a ref | `React.RefObject<HTMLInputElement>` |
| Type a CSS object | `React.CSSProperties` |
| Type a reducer action | Discriminated union + `assertNever` |
| Type API data | Zod schema + `z.infer` |
| Avoid widening literals | `as const` or `satisfies` |
| Narrow a union | `switch` on the discriminant |
| Validate unknown JSON | `schema.parse(json)` |

## Sources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript · Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript · Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript · Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript · Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [TypeScript · `satisfies`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html)
- [react.dev · Using TypeScript](https://react.dev/learn/typescript)
- [react.dev · Quick Start](https://react.dev/learn)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

Verified 2026-12-09.
