# Hooks Cheatsheet

Every hook in React 19.3 on one page: signature, what it returns, when to reach for it, and the caveat that bites. Detailed treatment is linked per row.

## At a glance

| Hook | Import | Returns | Reach for it when… | Main caveat |
|---|---|---|---|---|
| `useState` | `react` | `[S, Dispatch<SetStateAction<S>>]` | Local value that the UI renders | Updates are snapshots; never mutate |
| `useReducer` | `react` | `[S, Dispatch<A>]` | Many related fields, complex transitions | Reducer must be pure |
| `useContext` | `react` | `T` | Shared value for a deep subtree | Every consumer re-renders on change |
| `useRef` | `react` | `RefObject<T>` | DOM node or value that must not render | Do not touch `current` during render |
| `useImperativeHandle` | `react` | `void` | Expose `focus()`/`play()` to a parent | Rare; props are usually better |
| `useEffect` | `react` | `void` | Synchronize with an external system | Not for derived state or events |
| `useLayoutEffect` | `react` | `void` | Measure/mutate before paint | Blocks paint; no SSR |
| `useInsertionEffect` | `react` | `void` | CSS-in-JS style injection | Library code only |
| `useEffectEvent` | `react` | an Effect Event function | Read latest values without re-running an effect | Identity changes every render; call only from effects |
| `useMemo` | `react` | `T` | Measurably expensive calculation | Not a semantic guarantee |
| `useCallback` | `react` | `T` | Stable function for memo child/effect dep | Useless without a memoized consumer |
| `useTransition` | `react` | `[boolean, (scope) => void]` | Keep UI responsive during a slow update | The update is not instant |
| `useDeferredValue` | `react` | `T` | Defer a value you do not own the setter for | No fixed delay; no request dedup |
| `useActionState` | `react` | `[state, action, isPending]` | Async form action result + pending | Returns state, not form data |
| `useOptimistic` | `react` | `[S, setOptimistic]` | Instant feedback during a mutation | Setter must run in an Action |
| `useFormStatus` | `react-dom` | `{ pending, data, method, action }` | Submit button reads parent form | Must be inside the `<form>` |
| `useId` | `react` | `string` | Accessible `id`/`htmlFor`/`aria-*` | Not for list keys |
| `useSyncExternalStore` | `react` | `T` | Subscribe to a browser API or store | Snapshot must be immutable |
| `useDebugValue` | `react` | `void` | Label a custom hook in DevTools | Custom hooks only |
| `use` | `react` | `T` | Read a promise or context conditionally | Not a hook, but Rules of Hooks still do not apply; promise must be cached |
| `use*` | your code | anything | Reuse stateful logic | Must start with `use` |

## Signatures

```ts
// State
function useState<S>(initialState: S | (() => S)): [S, React.Dispatch<React.SetStateAction<S>>];
function useReducer<S, A>(reducer: (s: S, a: A) => S, initial: S): [S, React.Dispatch<A>];
function useReducer<S, A, I>(reducer: (s: S, a: A) => S, arg: I, init: (arg: I) => S): [S, React.Dispatch<A>];

// Context
function useContext<T>(context: React.Context<T>): T;

// Refs
function useRef<T>(initial: T): React.RefObject<T>;
function useRef<T>(initial: T | null): React.RefObject<T | null>;
function useRef<T = undefined>(): React.RefObject<T | undefined>;
function useImperativeHandle<T, R extends T>(
  ref: React.Ref<T> | undefined,
  createHandle: () => R,
  deps?: React.DependencyList,
): void;

// Effects
type EffectCallback = () => void | (() => void);
function useEffect(effect: EffectCallback, deps?: React.DependencyList): void;
function useLayoutEffect(effect: EffectCallback, deps?: React.DependencyList): void;
function useInsertionEffect(effect: EffectCallback, deps?: React.DependencyList): void;
function useEffectEvent<Args extends unknown[], Fn extends (...args: Args) => unknown>(callback: Fn): Fn;

// Performance
function useMemo<T>(factory: () => T, deps: React.DependencyList): T;
function useCallback<T extends Function>(callback: T, deps: React.DependencyList): T;
function useTransition(): [boolean, (scope: () => void | Promise<void>) => void];
function useDeferredValue<T>(value: T, initialValue?: T): T;

// Actions
function useActionState<State, Payload>(
  action: (state: Awaited<State>, payload: Payload) => State | Promise<State>,
  initialState: Awaited<State>,
  permalink?: string,
): [Awaited<State>, (payload: Payload) => void, boolean];
function useOptimistic<S, A>(passthrough: S, reducer?: (s: S, a: A) => S): [S, (action: A) => void];
function useFormStatus(): {
  pending: boolean;
  data: FormData | null;
  method: "get" | "post";
  action: string | ((formData: FormData) => void | Promise<void>) | null;
};

// Other
function useId(): string;
function useSyncExternalStore<T>(
  subscribe: (onStoreChange: () => void) => () => void,
  getSnapshot: () => T,
  getServerSnapshot?: () => T,
): T;
function useDebugValue<T>(value: T, format?: (value: T) => unknown): void;
function use<T>(usable: Promise<T> | React.Context<T>): T;
```

Signatures are simplified to the shapes you use. React's types include additional overloads.

## Decision table

| Need | Hook |
|---|---|
| Remember a value and render it | `useState` |
| Many related values with named transitions | `useReducer` |
| Read shared data deep in the tree | `useContext` |
| Hold a DOM node, timer, or previous value | `useRef` |
| Expose an imperative method | `useImperativeHandle` |
| Talk to an external system after paint | `useEffect` |
| Measure or mutate layout before paint | `useLayoutEffect` |
| Inject CSS before layout (library) | `useInsertionEffect` |
| Read latest props/state from an effect without re-subscribing | `useEffectEvent` |
| Cache an expensive calculation | `useMemo` |
| Keep a function identity stable | `useCallback` |
| Mark an update non-blocking | `useTransition` |
| Defer a value you receive as a prop | `useDeferredValue` |
| Track an async form result | `useActionState` |
| Show a mutation result immediately | `useOptimistic` |
| Pending state for a submit button | `useFormStatus` |
| Accessible unique id | `useId` |
| Subscribe to a store or browser API | `useSyncExternalStore` |
| Label a custom hook in DevTools | `useDebugValue` |
| Read a cached promise or conditional context | `use` |
| Reuse stateful logic | custom `use*` hook |

## Rules

1. Call hooks at the top level — not in conditions, loops, `try`/`catch`, or after early returns.
2. Call them from components or custom hooks only.
3. Custom hooks start with `use`.
4. List every reactive value in a dependency array.
5. Cleanup must undo setup.
6. `use()` is the exception: it can be conditional.

## Minimal examples

```tsx
const [count, setCount] = useState(0);
const [state, dispatch] = useReducer(reducer, initialState);
const theme = useContext(ThemeContext);
const inputRef = useRef<HTMLInputElement>(null);
useImperativeHandle(ref, () => ({ focus: () => inputRef.current?.focus() }), []);

useEffect(() => {
  const id = setInterval(onTick, 1000);
  return () => clearInterval(id);
}, [onTick]);

const total = useMemo(() => items.reduce((sum, item) => sum + item.price, 0), [items]);
const onSave = useCallback(() => dispatch({ type: "saved" }), []);
const [isPending, startTransition] = useTransition();
const deferredQuery = useDeferredValue(query);

const [result, formAction, isPending] = useActionState(action, initialState);
const [optimistic, addOptimistic] = useOptimistic(items, reducer);
const { pending } = useFormStatus();

const id = useId();
const isOnline = useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
useDebugValue(isOnline ? "Online" : "Offline");
const data = use(promise);
```

## Hooks by lifecycle cost

| Cost | Hooks |
|---|---|
| No render, no effect | `useRef`, `useId`, `useDebugValue` |
| Re-render on change | `useState`, `useReducer`, `useContext`, `useSyncExternalStore` |
| Commit-adjacent work | `useLayoutEffect`, `useEffect`, `useInsertionEffect` |
| Deferred work | `useTransition`, `useDeferredValue` |
| Suspension | `use(promise)`, `lazy` |

## Related

- Rules and mental model: [00 Hooks Overview and Rules](../03%20Hooks/00%20Hooks%20Overview%20and%20Rules.md)
- State and context: [01 State and Context Hooks](../03%20Hooks/01%20State%20and%20Context%20Hooks.md)
- Refs: [02 Ref Hooks](../03%20Hooks/02%20Ref%20Hooks.md)
- Effects: [03 Effect Hooks](../03%20Hooks/03%20Effect%20Hooks.md)
- Performance: [04 Performance Hooks](../03%20Hooks/04%20Performance%20Hooks.md)
- Actions: [05 Action Hooks](../03%20Hooks/05%20Action%20Hooks.md)
- Advanced and `use`: [06 Advanced Hooks](../03%20Hooks/06%20Advanced%20Hooks.md)
- Custom hooks: [07 Custom Hooks](../03%20Hooks/07%20Custom%20Hooks.md)

## Sources

- [react.dev · Built-in React Hooks](https://react.dev/reference/react/hooks)
- [react.dev · use](https://react.dev/reference/react/use)
- [react.dev · Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [react.dev · useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)

Verified 2026-12-09.
