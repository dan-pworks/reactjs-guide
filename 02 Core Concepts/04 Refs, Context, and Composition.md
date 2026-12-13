# Refs, Context, and Composition

Three tools for three different problems: refs escape the render loop, context avoids prop drilling, and composition keeps components flexible. Reaching for the wrong one is a common source of unnecessary complexity.

## Refs

A ref is a mutable box: `{ current: T }`. Changing it does **not** re-render. Use it for values the UI does not display.

```tsx
const inputRef = useRef<HTMLInputElement>(null);

function focusSearch() {
  inputRef.current?.focus();
}
```

### When to use a ref

| Use case | Ref | State |
|---|---|---|
| DOM node | ✅ | ❌ |
| Timer / interval id | ✅ | ❌ |
| Previous value | ✅ | ❌ |
| "Has mounted" flag | ✅ | ❌ (usually a smell) |
| Anything rendered | ❌ | ✅ |

### Rules

- Do not read or write `ref.current` during render, except to initialize it.
- Do not use a ref to avoid re-rendering something the user must see.
- Clean up timers and listeners in effects, not in render.

```tsx
function useInterval(callback: () => void, delay: number) {
  const saved = useRef(callback);

  useEffect(() => {
    saved.current = callback;
  }, [callback]);

  useEffect(() => {
    const id = window.setInterval(() => saved.current(), delay);
    return () => window.clearInterval(id);
  }, [delay]);
}
```

In React 19 this pattern is usually better expressed with `useEffectEvent`. See [03 Effect Hooks](../03%20Hooks/03%20Effect%20Hooks.md).

### Ref callbacks can return cleanup

```tsx
<div
  ref={(node) => {
    if (!node) return;
    const observer = new ResizeObserver(() => measure(node));
    observer.observe(node);
    return () => observer.disconnect();
  }}
/>
```

### `ref` is a prop in React 19

`forwardRef` is no longer needed for new function components:

```tsx
type InputProps = React.ComponentProps<"input"> & {
  ref?: React.Ref<HTMLInputElement>;
};

export function Input({ ref, ...rest }: InputProps) {
  return <input ref={ref} {...rest} />;
}
```

### `useImperativeHandle`

Use it when a component must expose a small imperative API instead of a DOM node.

```tsx
export type DialogHandle = { open: () => void; close: () => void };

type DialogProps = {
  ref?: React.Ref<DialogHandle>;
  children: React.ReactNode;
};

export function Dialog({ ref, children }: DialogProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);

  useImperativeHandle(ref, () => ({
    open: () => dialogRef.current?.showModal(),
    close: () => dialogRef.current?.close(),
  }), []);

  return <dialog ref={dialogRef}>{children}</dialog>;
}
```

This is rare. Prefer props and state; imperative handles are for focus, media playback, canvas, and third-party widgets. See [02 Ref Hooks](../03%20Hooks/02%20Ref%20Hooks.md).

## Context

Context passes a value to a subtree without threading props through every level. It does not replace state; it transports it.

```tsx
type Theme = "light" | "dark";

const ThemeContext = createContext<Theme | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");

  const value = useMemo(
    () => ({ theme, toggle: () => setTheme((t) => (t === "light" ? "dark" : "light")) }),
    [theme],
  );

  return <ThemeContext value={value}>{children}</ThemeContext>;
}

export function useTheme() {
  const value = useContext(ThemeContext);
  if (!value) throw new Error("useTheme must be used inside ThemeProvider");
  return value;
}
```

React 19 allows `<ThemeContext value={...}>` instead of `<ThemeContext.Provider>`.

### Context rules

- Put the provider **above** the consumer. A component cannot read a provider it renders itself.
- Every consumer re-renders when the value changes. Split contexts by update frequency.
- Memoize the value if it is an object; otherwise every provider render creates a new reference.
- The context object used to provide and read must be the **same module instance**.

### When not to use context

| Situation | Better tool |
|---|---|
| One or two levels of props | Plain props |
| Value changes on every keystroke | Local state or a store |
| Server data | TanStack Query / framework loader |
| A single component's state | `useState` |

Full state decisions: [02 State Management and Data Fetching](../04%20Architecture/02%20State%20Management%20and%20Data%20Fetching.md).

## Composition

React has no inheritance hierarchy. Components compose through `children`, named slots, and specialized wrappers.

### Children as a slot

```tsx
function Layout({ header, sidebar, children }: {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode;
}) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}
```

### Specialization without boolean sprawl

```tsx
// ❌ Grows without bound.
<Button primary danger ghost small loading />

// ✅ Compose variants.
<Button variant="danger" size="small" isLoading />
```

For truly different behaviour, build a specialized component on top of the base one:

```tsx
function DeleteButton(props: Omit<ButtonProps, "variant">) {
  return <Button variant="danger" {...props}>Delete</Button>;
}
```

### Container vs presentational

Split when it buys testability or reuse: a container hook fetches and decides; a presentational component renders props.

```tsx
function useTasks() {
  const { data = [], isPending, error } = useQuery({ queryKey: ["tasks"], queryFn: fetchTasks });
  return { tasks: data, isPending, error };
}

export function TasksPage() {
  const { tasks, isPending, error } = useTasks();
  if (isPending) return <Spinner />;
  if (error) return <ErrorPanel error={error} />;
  return <TaskList tasks={tasks} />;
}
```

Do not split every component into two. Split when the component mixes concerns that change for different reasons. See [01 SOLID in React](../04%20Architecture/01%20SOLID%20in%20React.md).

### Avoid inheritance

```tsx
// ❌ React does not use this.
class FancyButton extends Button {}

// ✅ Wrap and compose.
function FancyButton(props: ButtonProps) {
  return <Button {...props} className="fancy" />;
}
```

## Decision table

| You need… | Use |
|---|---|
| A DOM node or a value that must not render | `useRef` |
| To expose `focus()`/`play()`/`scroll()` to a parent | `useImperativeHandle` |
| Data for a large subtree that changes rarely | Context |
| Data for 1–2 levels | Props |
| Flexible layout or content | `children` / slots |
| A variant of an existing component | Wrapper component + props |

## Exercise

Build a `Tabs` component with `Tabs`, `TabList`, `Tab`, and `TabPanel`. Share the selected id through context, expose a `useTabs()` hook with a null guard, and keep the context value memoized. Add keyboard arrow navigation. Then rewrite one `Button` with five boolean props as a `variant` union and compare the call sites.

## Sources

- [react.dev · Referencing Values with Refs](https://react.dev/learn/referencing-values-with-refs)
- [react.dev · Manipulating the DOM with Refs](https://react.dev/learn/manipulating-the-dom-with-refs)
- [react.dev · useImperativeHandle](https://react.dev/reference/react/useImperativeHandle)
- [react.dev · Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)
- [react.dev · useContext](https://react.dev/reference/react/useContext)
- [react.dev · Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [react.dev · Your UI as a Tree](https://react.dev/learn/understanding-your-ui-as-a-tree)

Verified 2026-12-09.
