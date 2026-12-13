# Events and Forms

React events look like DOM events but are attached through JSX props and normalized across browsers. Forms are the place where events, state, validation, and accessibility meet.

## Event handlers

```tsx
type SearchProps = {
  onSearch: (query: string) => void;
};

export function Search({ onSearch }: SearchProps) {
  const [query, setQuery] = useState("");

  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault(); // stop the browser navigation
    onSearch(query.trim());
  }

  return (
    <form onSubmit={handleSubmit} role="search">
      <label htmlFor="search">Search</label>
      <input
        id="search"
        value={query}
        onChange={(event) => setQuery(event.currentTarget.value)}
      />
      <button type="submit">Search</button>
    </form>
  );
}
```

Rules:

- Pass the function, do not call it: `onClick={save}`.
- Use an arrow when you need an argument: `onClick={() => remove(id)}`.
- Always set `type="button"` on non-submit buttons inside a form; the default is `submit`.
- Call `preventDefault()` on submit when you handle it in JavaScript.

## The event object

React wraps native events in a `SyntheticEvent` with the same useful fields. It is not pooled anymore, so you can read it asynchronously.

| Field | Use |
|---|---|
| `event.currentTarget` | The element the handler is attached to (best for forms) |
| `event.target` | The element that originated the event |
| `event.preventDefault()` | Cancel default browser behavior |
| `event.stopPropagation()` | Stop bubbling to ancestors |
| `event.nativeEvent` | Escape hatch to the browser event |

Prefer `currentTarget` over `target` when reading input values inside a handler.

## Controlled inputs

A controlled input's value lives in React state. This is the default choice when you need validation, formatting, or dependent fields.

```tsx
type Profile = { name: string; bio: string };

export function ProfileForm({ initial }: { initial: Profile }) {
  const [profile, setProfile] = useState<Profile>(initial);

  function update<K extends keyof Profile>(key: K, value: Profile[K]) {
    setProfile((prev) => ({ ...prev, [key]: value }));
  }

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        save(profile);
      }}
    >
      <label htmlFor="name">Name</label>
      <input
        id="name"
        value={profile.name}
        onChange={(e) => update("name", e.currentTarget.value)}
      />

      <label htmlFor="bio">Bio</label>
      <textarea
        id="bio"
        value={profile.bio}
        onChange={(e) => update("bio", e.currentTarget.value)}
      />

      <button type="submit">Save</button>
    </form>
  );
}
```

The generic `update` keeps the key and value types tied together without casts.

## Uncontrolled inputs

Use the DOM as the source of truth when you only need the value at submit time, or for file inputs.

```tsx
function ImportForm({ onImport }: { onImport: (file: File) => void }) {
  function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    const file = data.get("file");

    if (!(file instanceof File)) return;
    onImport(file);
    event.currentTarget.reset();
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="file">CSV file</label>
      <input id="file" name="file" type="file" accept=".csv" required />
      <button type="submit">Import</button>
    </form>
  );
}
```

`FormData` is the cross-platform browser API for reading named fields. Every input needs a `name`.

## React 19 form actions

React 19 lets a `<form>` take a function as `action`. React handles the submit event, pending state, and reset for uncontrolled fields.

```tsx
import { useActionState } from "react";

type FormState = { error: string | null };

async function createTask(_previous: FormState, formData: FormData): Promise<FormState> {
  const title = String(formData.get("title") ?? "").trim();
  if (!title) return { error: "Title is required" };

  try {
    await api.createTask({ title });
    return { error: null };
  } catch {
    return { error: "Could not create the task" };
  }
}

export function CreateTaskForm() {
  const [state, formAction, isPending] = useActionState(createTask, { error: null });

  return (
    <form action={formAction}>
      <label htmlFor="title">Title</label>
      <input id="title" name="title" required />
      <button type="submit" disabled={isPending}>
        {isPending ? "Creating…" : "Create"}
      </button>
      {state.error ? <p role="alert">{state.error}</p> : null}
    </form>
  );
}
```

Details: [05 Action Hooks](../03%20Hooks/05%20Action%20Hooks.md).

## Validation

Validate in two layers:

| Layer | Purpose | Example |
|---|---|---|
| **HTML constraints** | Fast feedback, works before JS loads | `required`, `type="email"`, `minLength`, `pattern` |
| **Runtime schema** | Trust boundary, shared with the server | Zod / Valibot |

```tsx
import { z } from "zod";

const taskSchema = z.object({
  title: z.string().trim().min(1, "Title is required").max(120),
  priority: z.enum(["low", "medium", "high"]),
});

type TaskInput = z.infer<typeof taskSchema>;
```

Keep error messages next to the field and announce them:

```tsx
<input
  id="title"
  aria-invalid={Boolean(errors.title)}
  aria-describedby={errors.title ? "title-error" : undefined}
/>;
{errors.title ? <p id="title-error" role="alert">{errors.title}</p> : null}
```

## Accessibility checklist for forms

- [ ] Every input has a `<label htmlFor>` or `aria-label`.
- [ ] Errors are text, not colour alone, and linked with `aria-describedby`.
- [ ] The form submits with Enter.
- [ ] Focus moves to the first invalid field after a failed submit.
- [ ] Disabled buttons still explain *why* they are disabled when relevant.

See [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md).

## Common mistakes

| Symptom | Cause | Fix |
|---|---|---|
| Page reloads on submit | No `preventDefault` | Handle `onSubmit` or use form `action` |
| Input does not update | `value` without `onChange`, or `value={undefined}` later | Controlled value + handler |
| State lags by one keystroke | Reading state right after setting it | Use the event value or an updater |
| Wrong button submits | Missing `type="button"` | Add it |
| `FormData.get` returns `null` | Input has no `name` | Add `name` |
| File input ignores `value` | Browser security | Use uncontrolled + `FormData` |

## Exercise

Build a settings form with a name, an email, and a role select. Use a discriminated union for validation errors, disable submit while pending, and make every field reachable by keyboard with a visible label. Then write the same form with `useActionState` and compare the amount of state you manage.

## Sources

- [react.dev · Responding to Events](https://react.dev/learn/responding-to-events)
- [react.dev · <form>](https://react.dev/reference/react-dom/components/form)
- [react.dev · <input>](https://react.dev/reference/react-dom/components/input)
- [react.dev · useActionState](https://react.dev/reference/react/useActionState)
- [react.dev · Managing State](https://react.dev/learn/managing-state)
- [MDN · FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
- [Zod](https://zod.dev/)

Verified 2026-12-09.
