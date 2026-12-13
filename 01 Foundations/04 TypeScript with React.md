# TypeScript with React

TypeScript is the default language in this vault. React ships types through `@types/react` and `@types/react-dom`; every Vite `react-ts` template includes them. The goal is not "types everywhere" but **types at the boundaries**: props, state, events, API data, and context.

## Compiler settings

React needs:

1. `dom` in `lib` (default when `lib` is omitted).
2. `jsx` set to `react-jsx` (the Vite template does this).
3. `strict: true`.

Every file with JSX must use `.tsx`.

> [!note] The `React` namespace
> Examples use `React.ReactNode`, `React.ComponentProps`, `React.Ref`, and similar types. Add `import type * as React from "react";` at the top of the file, or import the named types (`import type { ReactNode } from "react"`). Imports are omitted in examples when they are not the point.

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "noEmit": true
  }
}
```

## Typing props

Use a `type` or `interface` for anything with more than one field. Document tricky props with JSDoc; editors surface it.

```tsx
type UserCardProps = {
  /** Display name, already localized. */
  name: string;
  email?: string;
  role: "admin" | "member";
  onInvite: (email: string) => void;
};

export function UserCard({ name, email, role, onInvite }: UserCardProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      {email ? <button onClick={() => onInvite(email)}>Invite</button> : null}
    </article>
  );
}
```

Prefer plain function components. `React.FC` adds an implicit `children` and weakens generic inference; React's own docs use plain functions.

### Children

```tsx
type PanelProps = {
  title: string;
  children: React.ReactNode; // anything renderable: string, number, element, array, null
};

type StrictPanelProps = {
  title: string;
  children: React.ReactElement; // only a JSX element
};
```

Use `ReactNode` by default. You cannot express "only `<li>` children" in the type system.

### Native element props

Extend the built-in props instead of re-declaring them:

```tsx
type IconButtonProps = React.ComponentProps<"button"> & {
  icon: React.ReactNode;
  label: string; // accessible name
};

export function IconButton({ icon, label, ...rest }: IconButtonProps) {
  return (
    <button aria-label={label} {...rest}>
      {icon}
    </button>
  );
}
```

### Polymorphic `as` props

Use sparingly. A discriminated union is easier to read than a generic component that can be anything.

```tsx
type TextProps = {
  as?: "p" | "span" | "strong";
  children: React.ReactNode;
};

export function Text({ as: Tag = "p", children }: TextProps) {
  return <Tag>{children}</Tag>;
}
```

## Typing hooks

### `useState`

The initial value usually infers the type. Annotate unions and nullable values.

```tsx
const [enabled, setEnabled] = useState(false); // boolean
const [query, setQuery] = useState(""); // string
const [user, setUser] = useState<User | null>(null); // explicit
type Status = "idle" | "loading" | "success" | "error";
const [status, setStatus] = useState<Status>("idle");
```

Group related state into a discriminated union when impossible states must not be representable:

```tsx
type RequestState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: Error };

const [state, setState] = useState<RequestState<Task[]>>({ status: "idle" });
```

See [01 State and One-Way Data Flow](../02%20Core%20Concepts/01%20State%20and%20One-Way%20Data%20Flow.md).

### `useReducer`

Type the state and the action union; inference does the rest.

```tsx
type State = { count: number };
type Action = { type: "increment" } | { type: "reset" } | { type: "set"; value: number };

function assertNever(value: never): never {
  throw new Error(`Unhandled action: ${JSON.stringify(value)}`);
}

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    case "reset":
      return { count: 0 };
    case "set":
      return { count: action.value };
    default:
      return assertNever(action);
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```

The `assertNever` branch makes TypeScript fail the build when you add a new action type without handling it. See [02 TypeScript Cheatsheet and Glossary](../07%20Reference/02%20TypeScript%20Cheatsheet%20and%20Glossary.md) for the helper.

### `useRef`

```tsx
const inputRef = useRef<HTMLInputElement>(null); // RefObject<HTMLInputElement | null>
const timerRef = useRef<number | null>(null);
```

React 19 types make `current` mutable, and function components receive `ref` as a normal prop. `forwardRef` is no longer required for new code.

```tsx
type InputProps = React.ComponentProps<"input"> & {
  ref?: React.Ref<HTMLInputElement>;
};

export function Input({ ref, ...rest }: InputProps) {
  return <input ref={ref} {...rest} />;
}
```

See [02 Ref Hooks](../03%20Hooks/02%20Ref%20Hooks.md).

### `useContext`

```tsx
type Theme = "light" | "dark";
const ThemeContext = createContext<Theme | null>(null);

export function useTheme(): Theme {
  const theme = useContext(ThemeContext);
  if (theme === null) throw new Error("useTheme must be used inside ThemeProvider");
  return theme;
}
```

The runtime guard removes `null` from the type and fails loudly when a provider is missing. See [04 Refs, Context, and Composition](../02%20Core%20Concepts/04%20Refs%2C%20Context%2C%20and%20Composition.md).

### `useMemo` / `useCallback`

Types are inferred. `useCallback` sometimes needs explicit parameter types in strict mode:

```tsx
const handleChange = useCallback<React.ChangeEventHandler<HTMLInputElement>>(
  (event) => setValue(event.currentTarget.value),
  [],
);
```

## Events

| Type | Use for |
|---|---|
| `React.ChangeEvent<HTMLInputElement>` | `onChange` on inputs, textareas, selects |
| `React.FormEvent<HTMLFormElement>` | `onSubmit` |
| `React.MouseEvent<HTMLButtonElement>` | `onClick` when you need the event |
| `React.KeyboardEvent<HTMLInputElement>` | Keyboard handling |
| `React.FocusEvent<HTMLInputElement>` | Focus/blur |
| `React.CSSProperties` | The `style` prop object |

Most handlers infer their event type inline. Annotate when you extract the handler:

```tsx
function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
  event.preventDefault();
  const data = new FormData(event.currentTarget);
  // ...
}
```

## Useful types

| Type | Meaning |
|---|---|
| `React.ReactNode` | Anything renderable |
| `React.ReactElement` | A JSX element |
| `React.ComponentProps<"button">` | All props of a native element |
| `React.PropsWithChildren<P>` | `P & { children?: ReactNode }` |
| `React.Dispatch<React.SetStateAction<T>>` | A `useState` setter |
| `React.Ref<T>` | A ref prop value |
| `React.RefObject<T>` | The object returned by `useRef<T>()` |
| `React.CSSProperties` | Inline style object |

## Rules of thumb

- **No `any`.** Use `unknown` at trust boundaries, then validate (for example with Zod) and narrow.
- **Prefer unions to booleans.** `status: "idle" | "loading" | "success" | "error"` beats three booleans.
- **Derive types, don't duplicate them.** `type Task = Awaited<ReturnType<typeof fetchTasks>>[number]` when the API is the source of truth.
- **Use `satisfies` for config objects** to keep literal inference while checking the shape.
- **Export types with `export type`** when `verbatimModuleSyntax` is on.
- **Do not type React internals.** You almost never need `ReactElement` generics or `JSX.Element`.

```tsx
const routes = {
  home: "/",
  tasks: "/tasks",
} satisfies Record<string, `/${string}`>;
```

## Exercise

Type a `Select<T>` component that accepts `options: ReadonlyArray<{ value: T; label: string }>`, `value: T`, and `onChange: (value: T) => void`, and renders a native `<select>`. Make the generic flow through without casts. Then type a `RequestState<T>` and render all four states with exhaustive checks.

## Sources

- [react.dev · Using TypeScript](https://react.dev/learn/typescript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript · Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript · Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [DefinitelyTyped · React types](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/react)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)

Verified 2026-12-09.
