# SOLID in React

SOLID is a set of object-oriented design principles. React is functional and composition-based, so the acronym does not map one-to-one. Used as a **lens**, it names the smells that make React code hard to change. Used as dogma, it produces abstractions nobody asked for.

> [!note] Scope
> This note is engineering guidance, not React documentation. The canonical definitions come from Robert C. Martin's SOLID principles; the React idioms come from react.dev. Links at the bottom.

## The mapping

| Principle | In React terms | Smell it fixes |
|---|---|---|
| **S**ingle Responsibility | One component/hook/module = one reason to change | Component fetches, formats, validates, and renders |
| **O**pen/Closed | Extend through composition, children, and variants; do not edit call sites | Boolean prop explosions, copy-pasted components |
| **L**iskov Substitution | Variants honour the same prop contract and behaviour | A "button" that ignores `onClick` or changes semantics |
| **I**nterface Segregation | Small prop and context types per consumer | Passing an entire entity when one field is needed |
| **D**ependency Inversion | Inject data/services; components depend on interfaces | `fetch` hard-coded inside a component |

## S — Single Responsibility

A component should have one reason to change. "Fetching users", "formatting dates", and "rendering a card" are three reasons.

```tsx
// ❌ Four responsibilities in one function.
function UserCard({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);

  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then((r) => r.json())
      .then(setUser);
  }, [userId]);

  if (!user) return <p>Loading…</p>;

  return (
    <article>
      <img src={user.avatarUrl} alt="" />
      <h2>{user.name}</h2>
      <p>{new Intl.DateTimeFormat("en", { dateStyle: "medium" }).format(user.joinedAt)}</p>
    </article>
  );
}
```

```tsx
// ✅ Each piece has one reason to change.
function useUser(userId: string) {
  return useQuery({
    queryKey: ["user", userId],
    queryFn: () => fetchUser(userId),
  });
}

function UserAvatar({ src, name }: { src: string; name: string }) {
  return <img src={src} alt={name} />;
}

function UserCard({ userId }: { userId: string }) {
  const { data: user, isPending, error } = useUser(userId);

  if (isPending) return <p>Loading…</p>;
  if (error) return <p role="alert">Could not load the user.</p>;

  return (
    <article>
      <UserAvatar src={user.avatarUrl} name={user.name} />
      <h2>{user.name}</h2>
      <p>{formatDate(user.joinedAt)}</p>
    </article>
  );
}
```

The hook can now be reused by a profile page and tested without rendering a card.

## O — Open/Closed

Open for extension, closed for modification. In React, extend through `children`, slots, variants, and wrappers — not by adding a boolean per use case.

```tsx
// ❌ Every new look edits this component and every caller.
type ButtonProps = {
  isPrimary?: boolean;
  isDanger?: boolean;
  isGhost?: boolean;
  isSmall?: boolean;
  isLoading?: boolean;
};
```

```tsx
// ✅ New looks add a variant; call sites stay the same.
const buttonClass = {
  primary: "btn btn--primary",
  secondary: "btn btn--secondary",
  danger: "btn btn--danger",
} satisfies Record<string, string>;

type Variant = keyof typeof buttonClass;

type ButtonProps = React.ComponentProps<"button"> & {
  variant?: Variant;
  isLoading?: boolean;
};

export function Button({
  variant = "primary",
  isLoading = false,
  disabled,
  children,
  ...rest
}: ButtonProps) {
  return (
    <button
      className={buttonClass[variant]}
      disabled={disabled || isLoading}
      aria-busy={isLoading}
      {...rest}
    >
      {isLoading ? "Loading…" : children}
    </button>
  );
}
```

For layout, prefer slots over flags:

```tsx
// ❌
<Layout showSidebar showHeader />

// ✅
<Layout header={<Header />} sidebar={<Sidebar />}>
  <Main />
</Layout>
```

A new use case becomes a new wrapper, not a change to the base component.

## L — Liskov Substitution

If `IconButton` claims to be a `Button`, it must accept the same props and behave the same way. Surprises break callers.

```tsx
// ❌ A "link button" that ignores onClick when href is absent.
function LinkButton({ href, onClick, children }: {
  href?: string;
  onClick?: () => void;
  children: React.ReactNode;
}) {
  return <a href={href} onClick={onClick}>{children}</a>;
}
```

If `href` is missing, this renders an `<a>` without a destination; if `onClick` is missing, it does nothing. The contract is unclear.

```tsx
// ✅ Make the valid combinations explicit.
type LinkButtonProps =
  | { href: string; onClick?: never; children: React.ReactNode }
  | { href?: never; onClick: () => void; children: React.ReactNode };

function LinkButton(props: LinkButtonProps) {
  if (props.href) {
    return <a href={props.href}>{props.children}</a>;
  }
  return <button type="button" onClick={props.onClick}>{props.children}</button>;
}
```

A discriminated union makes illegal states unrepresentable and keeps each variant honest.

## I — Interface Segregation

Components should receive only what they use. Small props are easier to test and cheaper to change.

```tsx
// ❌ Couples the card to the whole User entity.
function UserCard({ user }: { user: User }) {
  return <h2>{user.name}</h2>;
}
```

```tsx
// ✅ Only the fields this component renders.
type UserCardProps = Pick<User, "name" | "avatarUrl">;

function UserCard({ name, avatarUrl }: UserCardProps) {
  return (
    <article>
      <img src={avatarUrl} alt="" />
      <h2>{name}</h2>
    </article>
  );
}
```

The same applies to context. One "AppContext" with user, theme, toasts, and feature flags re-renders every consumer when any field changes. Split it:

```tsx
<SessionProvider>
  <ThemeProvider>
    <ToastProvider>
      <App />
    </ToastProvider>
  </ThemeProvider>
</SessionProvider>
```

## D — Dependency Inversion

High-level UI should not depend on low-level transport. Components should depend on an interface, and the composition root chooses the implementation.

```tsx
// domain/taskRepository.ts
export interface TaskRepository {
  list(signal?: AbortSignal): Promise<Task[]>;
  create(input: NewTask): Promise<Task>;
}
```

```tsx
// features/tasks/useTasks.ts
export function useTasks(repository: TaskRepository) {
  return useQuery({
    queryKey: ["tasks"],
    queryFn: ({ signal }) => repository.list(signal),
  });
}
```

```tsx
// app/providers.tsx — the composition root picks the implementation.
const repository = createHttpTaskRepository({ baseUrl: "/api" });

<TaskRepositoryProvider value={repository}>
  <App />
</TaskRepositoryProvider>
```

```tsx
// tests
const fakeRepository: TaskRepository = {
  list: async () => [{ id: "1", title: "Write tests", done: false }],
  create: async (input) => ({ id: "2", ...input, done: false }),
};
```

The hook does not know whether data comes from HTTP, IndexedDB, or a test double.

Do not invert everything. Pure helpers (date formatting, class names) can be imported directly. Inject the boundaries where implementations vary or where tests need control: network, storage, analytics, clocks, and randomness.

## Summary table

| Principle | Question to ask | Refactor |
|---|---|---|
| SRP | How many reasons does this change? | Split component/hook |
| OCP | Can I add a case without editing this? | Variants, slots, wrappers |
| LSP | Does every variant honour the contract? | Discriminated unions |
| ISP | Does this component use every prop it receives? | `Pick`, small contexts |
| DIP | Is the transport hard-coded? | Inject a repository/service |

## Over-abstraction warning

```tsx
// ❌ A hook, a factory, and an adapter for one line of logic.
const useFullName = () => useMemo(() => `${first} ${last}`, [first, last]);
```

Signs you went too far:

- More files than behaviours.
- Every component has a `useXxx` wrapper that returns one value.
- Abstractions with a single call site.
- "Generic" components with five type parameters.

The goal is changeability, not a diagram. Three similar lines are cheaper than a premature abstraction.

## Exercise

Take a 200-line component that fetches a list, filters it, formats dates, renders rows, and handles a delete confirmation. Refactor it with all five principles:

1. Extract the data hook (SRP, DIP).
2. Replace boolean variants with a union (OCP, LSP).
3. Narrow the row props with `Pick` (ISP).
4. Inject the repository in tests.
5. Delete any abstraction that ends up with one call site.

## Sources

- [react.dev · Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [react.dev · Thinking in React](https://react.dev/learn/thinking-in-react)
- [react.dev · Reusing Logic with Custom Hooks](https://react.dev/learn/reusing-logic-with-custom-hooks)
- [react.dev · useContext](https://react.dev/reference/react/useContext)
- [SOLID · Wikipedia](https://en.wikipedia.org/wiki/SOLID)
- [Martin Fowler · Inversion of Control](https://martinfowler.com/articles/injection.html)

Verified 2026-12-09.
