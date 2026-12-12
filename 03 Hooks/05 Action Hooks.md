# Action Hooks

Actions are async functions used with transitions and forms. React 19 ships three hooks around them: `useActionState` for the result and pending state of an action, `useOptimistic` for instant feedback, and `useFormStatus` for submit-button state.

They are designed for **mutations** (create, update, delete, submit), not for reading data. Use a query library or framework loader for reads.

---

## `useActionState`

### Signature

```ts
function useActionState<State, Payload>(
  action: (state: Awaited<State>, payload: Payload) => State | Promise<State>,
  initialState: Awaited<State>,
  permalink?: string,
): [
  state: Awaited<State>,
  dispatch: (payload: Payload) => void,
  isPending: boolean,
];
```

### Purpose

Wraps an action so React tracks its result and pending state. The action receives the previous result and the payload. Multiple dispatches are queued and run sequentially, each receiving the result of the previous one.

```tsx
type FormState = { error: string | null; createdId: string | null };

async function createTask(
  _previous: FormState,
  formData: FormData,
): Promise<FormState> {
  const parsed = taskSchema.safeParse({
    title: formData.get("title"),
    priority: formData.get("priority"),
  });

  if (!parsed.success) {
    return { error: parsed.error.issues[0]?.message ?? "Invalid input", createdId: null };
  }

  try {
    const task = await api.createTask(parsed.data);
    return { error: null, createdId: task.id };
  } catch {
    return { error: "Could not create the task", createdId: null };
  }
}

export function CreateTaskForm() {
  const [state, formAction, isPending] = useActionState(createTask, {
    error: null,
    createdId: null,
  });

  return (
    <form action={formAction}>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" required maxLength={120} />

      <label htmlFor="priority">Priority</label>
      <select id="priority" name="priority" defaultValue="medium">
        <option value="low">Low</option>
        <option value="medium">Medium</option>
        <option value="high">High</option>
      </select>

      <button type="submit" disabled={isPending}>
        {isPending ? "Creating…" : "Create task"}
      </button>

      {state.error ? <p role="alert">{state.error}</p> : null}
      {state.createdId ? <p role="status">Created {state.createdId}</p> : null}
    </form>
  );
}
```

### Why not `useState` + `isPending`?

You can write it manually, but then you own the pending flag, the error state, the reset, and the race handling. `useActionState` gives you one state machine and works with `<form action>` and progressive enhancement.

### Rules

- Call it at the top level of a component or custom hook.
- The action must be pure with respect to React state: return the next state, do not mutate it.
- Use `permalink` only for progressive enhancement with Server Functions.
- The `dispatch` function has a stable identity.
- The action result is **not** the same as your form data; return the state your UI needs.

### TypeScript pattern

```tsx
type State =
  | { status: "idle" }
  | { status: "error"; message: string }
  | { status: "success"; id: string };
```

A discriminated union makes the UI exhaustive and impossible states unrepresentable.

---

## `useOptimistic`

### Signature

```ts
function useOptimistic<S, A>(
  passthrough: S,
  reducer?: (state: S, action: A) => S,
): [optimisticState: S, setOptimistic: (action: A) => void];
```

### Purpose

Shows the expected result immediately while an Action is pending, then automatically reverts to the real value if the action fails.

```tsx
type Message = { id: string; text: string; sending?: boolean };

export function MessageComposer({ messages }: { messages: Message[] }) {
  const [optimisticMessages, addOptimistic] = useOptimistic(
    messages,
    (current, text: string) => [
      ...current,
      { id: `optimistic-${crypto.randomUUID()}`, text, sending: true },
    ],
  );

  async function send(formData: FormData) {
    const text = String(formData.get("text") ?? "").trim();
    if (!text) return;

    addOptimistic(text); // must be called inside an Action
    await api.sendMessage(text);
  }

  return (
    <>
      <ul>
        {optimisticMessages.map((message) => (
          <li key={message.id} style={{ opacity: message.sending ? 0.6 : 1 }}>
            {message.text}
          </li>
        ))}
      </ul>

      <form action={send}>
        <label htmlFor="text">Message</label>
        <input id="text" name="text" />
        <button type="submit">Send</button>
      </form>
    </>
  );
}
```

### Rules

- The optimistic value is `passthrough` unless an Action is pending.
- Call the setter **inside an Action or transition**. Outside, React warns and the optimistic state appears briefly.
- The reducer must be pure.
- On success, the real state replaces the optimistic one. On failure, React reverts automatically.
- Use a temporary id for optimistic rows and replace it with the server id on success.

### Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| Optimistic row never disappears | The action did not update the source list | Invalidate/refetch the query, or return the saved item |
| Warning "optimistic state update outside a transition" | Calling the setter in a plain event handler | Wrap the mutation in `startTransition` or use a form action |
| Duplicate rows | Optimistic id matches the server id | Use a temporary id until the response arrives |

---

## `useFormStatus`

### Signature

```ts
function useFormStatus(): {
  pending: boolean;
  data: FormData | null;
  method: "get" | "post";
  action: string | ((formData: FormData) => void | Promise<void>) | null;
};
```

### Purpose

Reads the submission status of the **parent** `<form>`. It lets a submit button show pending state without prop drilling.

```tsx
import { useFormStatus } from "react-dom";

function SubmitButton({ children }: { children: React.ReactNode }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Saving…" : children}
    </button>
  );
}

export function TaskForm({ action }: { action: (formData: FormData) => Promise<void> }) {
  return (
    <form action={action}>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" required />
      <SubmitButton>Save task</SubmitButton>
    </form>
  );
}
```

### Rules

- The component calling `useFormStatus` must be **rendered inside** the `<form>`.
- It reads the nearest parent form, not forms rendered by the same component or its children.
- Import it from `react-dom`, not `react`.
- Use it for submit buttons and inline pending indicators. Use `useActionState` when you need the result.

### `pending` vs `isPending`

| Hook | Scope |
|---|---|
| `useFormStatus().pending` | The parent `<form>` submission |
| `useActionState().isPending` | Actions dispatched by that specific hook |
| `useTransition().isPending` | The transition you started |

They can overlap. Pick the one that matches the UI you are updating.

---

## Putting them together

```mermaid
sequenceDiagram
  participant U as User
  participant F as Form
  participant A as Action
  participant S as Server

  U->>F: submit
  F->>A: formAction(formData)
  A->>A: set optimistic state
  A->>S: POST /tasks
  S-->>A: saved task
  A-->>F: new state
  F-->>U: render confirmed task
  Note over A,F: on failure, optimistic state reverts
```

| Need | Hook |
|---|---|
| Result of a form action + pending | `useActionState` |
| Instant visual feedback during a mutation | `useOptimistic` |
| Disable the submit button while the form submits | `useFormStatus` |
| Read data | Query library / loader |

## Exercise

Build a "like" button for a list of posts:

1. Clicking increments the count immediately (`useOptimistic`).
2. The request can fail; the count must revert.
3. The button is disabled while the specific request is pending.
4. A form version uses `useActionState` and shows an error message on failure.

Then add a test that mocks a rejected request and asserts the count returns to its original value.

## Sources

- [react.dev · useActionState](https://react.dev/reference/react/useActionState)
- [react.dev · useOptimistic](https://react.dev/reference/react/useOptimistic)
- [react.dev · useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [react.dev · React 19 · Actions](https://react.dev/blog/2024/12/05/react-19#actions)
- [react.dev · <form>](https://react.dev/reference/react-dom/components/form)
- [react.dev · useTransition](https://react.dev/reference/react/useTransition)

Verified 2026-12-09.
