# JSX, Components, and Props

JSX is a syntax extension that lets you describe UI with HTML-like markup inside TypeScript. It compiles to function calls that create React elements. It is **not** HTML, and the differences matter.

## JSX rules that bite

| HTML | JSX | Why |
|---|---|---|
| `class="card"` | `className="card"` | `class` is reserved in JavaScript |
| `for="email"` | `htmlFor="email"` | `for` is a keyword |
| `onclick="..."` | `onClick={fn}` | JSX takes functions, not strings |
| `<img>` | `<img />` | All tags must be closed |
| Multiple roots | Wrap in `<>...</>` | A component returns one value |
| `style="color: red"` | `style={{ color: "red" }}` | The value is a JS object |
| `<!-- comment -->` | `{/* comment */}` | Markup comments are not expressions |

Expressions go in braces. Statements do not:

```tsx
const name = "Ada";
const isAdmin = true;

return (
  <section className="profile" aria-label={`Profile of ${name}`}>
    <h1>{name}</h1>
    {isAdmin ? <Badge>Admin</Badge> : null}
    {/* This is a JSX comment. */}
  </section>
);
```

## Components

A component is a function that returns JSX. Name it in `PascalCase`, keep it pure, and type its props.

```tsx
type BadgeProps = {
  children: React.ReactNode;
  tone?: "neutral" | "success" | "warning";
};

const toneClass: Record<NonNullable<BadgeProps["tone"]>, string> = {
  neutral: "badge badge--neutral",
  success: "badge badge--success",
  warning: "badge badge--warning",
};

export function Badge({ children, tone = "neutral" }: BadgeProps) {
  return <span className={toneClass[tone]}>{children}</span>;
}
```

`PascalCase` is not cosmetic: lowercase names are treated as HTML tags.

```tsx
<badge />   // renders the unknown HTML element <badge>
<Badge />   // renders your component
```

## Props are read-only

React treats props as immutable inputs. Never assign to them. If a child needs to change data, the parent passes a callback.

```tsx
type CounterProps = {
  value: number;
  onChange: (next: number) => void;
};

export function Counter({ value, onChange }: CounterProps) {
  return (
    <div>
      <output aria-live="polite">{value}</output>
      <button onClick={() => onChange(value - 1)}>−</button>
      <button onClick={() => onChange(value + 1)}>+</button>
    </div>
  );
}
```

Usage:

```tsx
function App() {
  const [count, setCount] = useState(0);
  return <Counter value={count} onChange={setCount} />;
}
```

## Children and composition

`children` is a normal prop. Composition beats configuration: instead of adding a `showHeader` boolean, accept a `header` slot.

```tsx
type CardProps = {
  header?: React.ReactNode;
  children: React.ReactNode;
};

export function Card({ header, children }: CardProps) {
  return (
    <article className="card">
      {header ? <header className="card__header">{header}</header> : null}
      <div className="card__body">{children}</div>
    </article>
  );
}
```

```tsx
<Card header={<h2>Invoices</h2>}>
  <InvoiceTable rows={rows} />
</Card>
```

Slots keep components open for extension without growing a wall of booleans. See [01 SOLID in React](../04%20Architecture/01%20SOLID%20in%20React.md).

## Conditional rendering

```tsx
// ✅ Renders nothing when there are no items.
{items.length > 0 && <ItemList items={items} />}

// ❌ Renders "0" when the array is empty, because 0 is falsy but renderable.
{items.length && <ItemList items={items} />}

// ✅ Early return for a whole-screen state.
if (isLoading) return <Spinner />;
```

Details and pitfalls: [02 State Structure, Lists, Keys, and Conditional Rendering](../02%20Core%20Concepts/02%20State%20Structure%2C%20Lists%2C%20Keys%2C%20and%20Conditional%20Rendering.md).

## Lists and keys

```tsx
<ul>
  {tasks.map((task) => (
    <li key={task.id}>{task.title}</li>
  ))}
</ul>
```

Use a stable, data-derived `key`. Do not use the array index when items can reorder, insert, or delete. Keys are how React matches elements between renders.

## Purity and Strict Mode

During render, a component must:

- return the same JSX for the same props and state;
- not mutate props, state, or module-level variables;
- not start network requests, timers, or subscriptions;
- not read or write `ref.current` (except initialization).

Side effects belong in event handlers or effects. In development, `StrictMode` calls components twice to expose impurity. See [03 Effect Hooks](../03%20Hooks/03%20Effect%20Hooks.md).

## Props spreading

Spread is convenient for wrapper components, but it can leak unknown DOM props and hide the contract.

```tsx
type ButtonProps = React.ComponentProps<"button"> & {
  variant?: "primary" | "secondary";
};

export function Button({ variant = "primary", className, ...rest }: ButtonProps) {
  return <button className={`btn btn--${variant} ${className ?? ""}`} {...rest} />;
}
```

`React.ComponentProps<"button">` gives you every native button prop, correctly typed, including `onClick`, `disabled`, and `type`. Prefer it over hand-writing a subset.

## Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| Component renders as an unknown tag | Lowercase name | Use `PascalCase` |
| `Objects are not valid as a React child` | Rendering an object | Render a field or `JSON.stringify` for debugging |
| `Each child in a list should have a unique key` | Missing/duplicate key | Use a stable id from data |
| `Unexpected token '<'` | JSX in a `.ts` file | Rename to `.tsx` |
| Handler runs on mount | Called the function: `onClick={save()}` | Pass it: `onClick={save}` or `onClick={() => save(id)}` |
| Native prop ignored | Wrong casing (`onclick`) | Use React's camelCase props |

## Exercise

Build `TaskItem` with typed props: `title`, `done`, `onToggle`, and an optional `actions` slot. Render it in a list with stable keys. Then add a `TaskList` that shows an empty state when the list is empty, without rendering a stray `0`.

## Sources

- [react.dev · Writing Markup with JSX](https://react.dev/learn/writing-markup-with-jsx)
- [react.dev · JavaScript in JSX with Curly Braces](https://react.dev/learn/javascript-in-jsx-with-curly-braces)
- [react.dev · Your First Component](https://react.dev/learn/your-first-component)
- [react.dev · Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [react.dev · Keeping Components Pure](https://react.dev/learn/keeping-components-pure)
- [react.dev · Rendering Lists](https://react.dev/learn/rendering-lists)

Verified 2026-12-09.
