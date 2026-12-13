# State Management and Data Fetching

Most "state management" problems are categorization problems. Decide **what kind of state** you have, and the tool follows. Putting server data in a global store or URL state in `useState` creates synchronization work that never ends.

## Five kinds of state

| Kind | Examples | Source of truth | Tool |
|---|---|---|---|
| **Local UI** | Open panel, hover, draft input | Component | `useState` / `useReducer` |
| **Shareable UI** | Filters, tabs, pagination, search | URL | Router search params |
| **Server** | Tasks, users, orders | Server | TanStack Query / framework loader |
| **Global client** | Theme, session, feature flags | App | Context (rare changes) or Zustand/Redux |
| **Form** | Field values, errors, pending | Form | Local state / `useActionState` / form library |

```mermaid
flowchart TD
  Q["Does the server own it?"] -->|Yes| S["Query library / loader"]
  Q -->|No| U["Should a URL reproduce it?"]
  U -->|Yes| URL["Search params"]
  U -->|No| G["Do many distant components need it?"]
  G -->|No| L["Local useState/useReducer"]
  G -->|Yes| F["How often does it change?"]
  F -->|Rarely| C["Context"]
  F -->|Often| Z["Zustand / Redux Toolkit"]
```

## Server state is not global state

A server cache needs: deduplication, background refresh, retries, invalidation, pagination, and mutation tracking. A global store gives you none of that for free. Keep them separate.

### TanStack Query setup

```bash
npm install @tanstack/react-query
```

```tsx
// app/providers.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import type { ReactNode } from "react";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,
      retry: 1,
      refetchOnWindowFocus: false,
    },
  },
});

export function Providers({ children }: { children: ReactNode }) {
  return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
}
```

### A typed query

```tsx
// features/tasks/api.ts
export type Task = { id: string; title: string; done: boolean };

export async function fetchTasks(signal?: AbortSignal): Promise<Task[]> {
  const response = await fetch("/api/tasks", { signal });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  // shortcut: trusts the server payload; parse with a schema at a real boundary.
  return response.json() as Promise<Task[]>;
}
```

The cast is fine for a demo. Real API responses are `unknown`; validate them with Zod before they enter the cache. See [02 Build a Feature End to End](../06%20Guides/02%20Build%20a%20Feature%20End%20to%20End.md).

```tsx
// features/tasks/useTasks.ts
import { useQuery } from "@tanstack/react-query";

export function useTasks() {
  return useQuery({
    queryKey: ["tasks"],
    queryFn: ({ signal }) => fetchTasks(signal),
  });
}
```

```tsx
// features/tasks/TasksPage.tsx
export function TasksPage() {
  const { data, isPending, isError, error, refetch } = useTasks();

  if (isPending) return <Spinner />;
  if (isError) {
    return (
      <div role="alert">
        <p>Could not load tasks: {error.message}</p>
        <button onClick={() => void refetch()}>Try again</button>
      </div>
    );
  }

  return <TaskList tasks={data} />;
}
```

`data` is typed, `isPending` covers the first load, and `error` is `Error` because `fetchTasks` throws `Error` (the default `error` type is `Error`). If you throw non-`Error` values, type the query generically or normalize at the boundary.

### Mutations and invalidation

```tsx
export function useCreateTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (input: NewTask) => createTask(input),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: ["tasks"] });
    },
  });
}
```

```tsx
function CreateTask() {
  const createTask = useCreateTask();

  return (
    <form
      action={(formData) => {
        createTask.mutate({ title: String(formData.get("title")) });
      }}
    >
      <input name="title" required />
      <button type="submit" disabled={createTask.isPending}>Create</button>
      {createTask.isError ? <p role="alert">{createTask.error.message}</p> : null}
    </form>
  );
}
```

### Optimistic mutation with rollback

```tsx
export function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (task: Task) => updateTask(task.id, { done: !task.done }),
    onMutate: async (task) => {
      await queryClient.cancelQueries({ queryKey: ["tasks"] });
      const previous = queryClient.getQueryData<Task[]>(["tasks"]);

      queryClient.setQueryData<Task[]>(["tasks"], (current = []) =>
        current.map((item) => (item.id === task.id ? { ...item, done: !item.done } : item)),
      );

      return { previous };
    },
    onError: (_error, _task, context) => {
      if (context?.previous) queryClient.setQueryData(["tasks"], context.previous);
    },
    onSettled: () => {
      void queryClient.invalidateQueries({ queryKey: ["tasks"] });
    },
  });
}
```

The UI updates instantly, rolls back on failure, and reconciles with the server afterwards. For form-driven mutations, `useOptimistic` is the built-in alternative. See [05 Action Hooks](../03%20Hooks/05%20Action%20Hooks.md).

## URL state

If a user should be able to bookmark or share a view, the URL is the source of truth.

```tsx
import { useSearchParams } from "react-router";

export function useTaskFilters() {
  const [params, setParams] = useSearchParams();

  const status = params.get("status") ?? "all";
  const query = params.get("q") ?? "";

  function update(next: Record<string, string>) {
    const copy = new URLSearchParams(params);
    for (const [key, value] of Object.entries(next)) {
      if (value) copy.set(key, value);
      else copy.delete(key);
    }
    setParams(copy, { replace: true });
  }

  return { status, query, update };
}
```

Query keys should include URL state:

```tsx
queryKey: ["tasks", { status, query }];
```

## Global client state

Use context when the value changes rarely: current session, theme, locale, feature flags.

```tsx
const ThemeContext = createContext<"light" | "dark" | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<"light" | "dark">("light");
  const value = useMemo(() => ({ theme, setTheme }), [theme]);
  return <ThemeContext value={value}>{children}</ThemeContext>;
}
```

Use Zustand when many components read and write the same client state frequently:

```tsx
import { create } from "zustand";

type EditorStore = {
  selection: string[];
  select: (id: string) => void;
  clear: () => void;
};

export const useEditorStore = create<EditorStore>((set) => ({
  selection: [],
  select: (id) =>
    set((state) => ({
      selection: state.selection.includes(id)
        ? state.selection.filter((x) => x !== id)
        : [...state.selection, id],
    })),
  clear: () => set({ selection: [] }),
}));
```

Redux Toolkit remains a good choice for large teams that want a single event log, strict devtools, and established conventions. Do not add it to a small app that already has TanStack Query + local state.

## Anti-patterns

| Anti-pattern | Why it hurts | Fix |
|---|---|---|
| `useEffect` fetch on every mount | No cache, races, duplicate requests | Query library or loader |
| Server data copied into `useState` | Two sources of truth | Use the query cache |
| Context for form fields | Every keystroke re-renders consumers | Local state |
| Global store for a modal toggle | Ceremony for local state | `useState` |
| Derived state stored | Drifts from the source | Compute during render |
| URL state in `useState` | Lost on refresh/share | Search params |

## Decision checklist

- [ ] Server data lives in a query cache or loader.
- [ ] Shareable UI state lives in the URL.
- [ ] Local UI state stays in the component.
- [ ] Global client state is small and changes rarely.
- [ ] No `useEffect` is used to fetch data that a library could cache.
- [ ] Every mutation has error handling and a reconciliation strategy.

## Exercise

Build the task board with three layers:

1. `useSearchParams` for `status` and `q`.
2. TanStack Query for the list, keyed by those filters.
3. `useMutation` with optimistic toggle and rollback.

Deliberately break the API, then confirm the optimistic UI reverts and the error is announced.

## Sources

- [TanStack Query · React overview](https://tanstack.com/query/latest/docs/framework/react/overview)
- [TanStack Query · Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
- [TanStack Query · Mutations](https://tanstack.com/query/latest/docs/framework/react/guides/mutations)
- [TanStack Query · Optimistic updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [react.dev · Managing State](https://react.dev/learn/managing-state)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [React Router · useSearchParams](https://reactrouter.com/api/hooks/useSearchParams)
- [Zustand](https://zustand.docs.pmnd.rs/)

Verified 2026-12-09.
