# Build a Feature End to End

A feature is not done when it renders. This note walks one realistic slice — **create a task, with filters and optimistic completion** — through every layer: model, transport, server state, URL state, UI states, form, tests, accessibility, and performance.

Use it as a template. Swap "task" for whatever your domain has.

## The vertical slice

```mermaid
flowchart TD
  M["model/types.ts<br/>domain types + schema"] --> A["api/taskRepository.ts<br/>transport + mapping"]
  A --> H["hooks/useTasks.ts<br/>query + mutation"]
  H --> U["TasksPage.tsx<br/>states + URL filters"]
  U --> C["components/<br/>TaskList, TaskItem, TaskForm"]
  C --> T["tests<br/>component + hook + E2E"]
```

Each layer has one job. A change to the API stops at `api/`; a change to the layout stops at `components/`.

## Step 1 — Define the model

Start with the data the UI needs, not the shape the API happens to return.

```ts
// src/features/tasks/model/types.ts
export type Task = {
  id: string;
  title: string;
  done: boolean;
  priority: "low" | "medium" | "high";
  createdAt: string; // ISO 8601
};

export type TaskFilter = "all" | "open" | "done";
export type NewTask = Pick<Task, "title" | "priority">;
```

```ts
// src/features/tasks/model/schema.ts
import { z } from "zod";
import type { Task } from "./types";

export const taskSchema: z.ZodType<Task> = z.object({
  id: z.string(),
  title: z.string().min(1).max(120),
  done: z.boolean(),
  priority: z.enum(["low", "medium", "high"]),
  createdAt: z.string().datetime(),
});

export const newTaskSchema = z.object({
  title: z.string().trim().min(1, "Title is required").max(120, "Keep it under 120 characters"),
  priority: z.enum(["low", "medium", "high"]),
});

export type NewTaskInput = z.infer<typeof newTaskSchema>;
```

Why a schema if TypeScript already has types? Types vanish at runtime. API responses and form data are `unknown` until a schema proves otherwise.

## Step 2 — Wrap the transport

```ts
// src/features/tasks/api/taskRepository.ts
import { z } from "zod";
import { taskSchema } from "../model/schema";
import type { NewTask, Task } from "../model/types";

export interface TaskRepository {
  list(signal?: AbortSignal): Promise<Task[]>;
  create(input: NewTask): Promise<Task>;
  setDone(id: string, done: boolean): Promise<Task>;
}

export function createHttpTaskRepository(baseUrl: string): TaskRepository {
  async function request<T>(path: string, schema: z.ZodType<T>, init?: RequestInit): Promise<T> {
    const response = await fetch(`${baseUrl}${path}`, {
      headers: { "Content-Type": "application/json", ...init?.headers },
      ...init,
    });
    if (!response.ok) throw new Error(`HTTP ${response.status} ${response.statusText}`);
    return schema.parse(await response.json());
  }

  return {
    list: (signal) => request("/tasks", z.array(taskSchema), { signal }),
    create: (input) => request("/tasks", taskSchema, { method: "POST", body: JSON.stringify(input) }),
    setDone: (id, done) =>
      request(`/tasks/${id}`, taskSchema, { method: "PATCH", body: JSON.stringify({ done }) }),
  };
}

export const taskRepository = createHttpTaskRepository("/api");
```

The component never sees `fetch`, and every response crosses a schema before it reaches the cache. Tests pass a fake repository instead of mocking the network.

## Step 3 — Server state

```tsx
// src/features/tasks/hooks/useTasks.ts
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";
import { taskRepository } from "../api/taskRepository";
import type { NewTask, Task } from "../model/types";

const tasksKey = ["tasks"] as const;

export function useTasks() {
  return useQuery({
    queryKey: tasksKey,
    queryFn: ({ signal }) => taskRepository.list(signal),
  });
}

export function useCreateTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (input: NewTask) => taskRepository.create(input),
    onSuccess: (created) => {
      queryClient.setQueryData<Task[]>(tasksKey, (current = []) => [...current, created]);
    },
  });
}

export function useToggleTask() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (task: Task) => taskRepository.setDone(task.id, !task.done),
    onMutate: async (task) => {
      await queryClient.cancelQueries({ queryKey: tasksKey });
      const previous = queryClient.getQueryData<Task[]>(tasksKey);

      queryClient.setQueryData<Task[]>(tasksKey, (current = []) =>
        current.map((item) => (item.id === task.id ? { ...item, done: !item.done } : item)),
      );

      return { previous };
    },
    onError: (_error, _task, context) => {
      if (context?.previous) queryClient.setQueryData(tasksKey, context.previous);
    },
    onSettled: () => {
      void queryClient.invalidateQueries({ queryKey: tasksKey });
    },
  });
}
```

Three rules:

- `onMutate` returns the rollback data.
- `onError` restores it.
- `onSettled` reconciles with the server either way.

## Step 4 — URL state for filters

Filters should survive refresh and be shareable.

```tsx
// src/features/tasks/hooks/useTaskFilters.ts
import { useSearchParams } from "react-router";
import type { TaskFilter } from "../model/types";

const filters: readonly TaskFilter[] = ["all", "open", "done"];

function parseFilter(value: string | null): TaskFilter {
  return filters.find((filter) => filter === value) ?? "all";
}

export { parseFilter };

export function useTaskFilters() {
  const [params, setParams] = useSearchParams();
  const filter = parseFilter(params.get("status"));

  function setFilter(next: TaskFilter) {
    const copy = new URLSearchParams(params);
    if (next === "all") copy.delete("status");
    else copy.set("status", next);
    setParams(copy, { replace: true });
  }

  return { filter, setFilter };
}
```

`parseFilter` is the trust boundary: the URL is user input.

## Step 5 — UI states

Every data view needs four states. Write them once, in one place.

```tsx
// src/features/tasks/TasksPage.tsx
import { useTasks } from "./hooks/useTasks";
import { parseFilter, useTaskFilters } from "./hooks/useTaskFilters";
import { TaskList } from "./components/TaskList";
import { TaskForm } from "./components/TaskForm";

export function TasksPage() {
  const { filter, setFilter } = useTaskFilters();
  const { data, isPending, isError, error, refetch } = useTasks();

  return (
    <section>
      <h1>Tasks</h1>
      <TaskForm />

      <label htmlFor="filter">Filter</label>
      <select
        id="filter"
        value={filter}
        onChange={(event) => setFilter(parseFilter(event.currentTarget.value))}
      >
        <option value="all">All</option>
        <option value="open">Open</option>
        <option value="done">Done</option>
      </select>

      {isPending ? <p>Loading tasks…</p> : null}

      {isError ? (
        <div role="alert">
          <p>Could not load tasks: {error.message}</p>
          <button type="button" onClick={() => void refetch()}>Try again</button>
        </div>
      ) : null}

      {data ? <TaskList tasks={data} filter={filter} /> : null}
    </section>
  );
}
```

```tsx
// src/features/tasks/components/TaskList.tsx
import type { Task, TaskFilter } from "../model/types";
import { TaskItem } from "./TaskItem";

export function TaskList({ tasks, filter }: { tasks: Task[]; filter: TaskFilter }) {
  const visible = tasks.filter((task) =>
    filter === "open" ? !task.done : filter === "done" ? task.done : true,
  );

  if (visible.length === 0) {
    return <p>{tasks.length === 0 ? "No tasks yet. Create the first one." : "Nothing matches this filter."}</p>;
  }

  return (
    <ul>
      {visible.map((task) => (
        <TaskItem key={task.id} task={task} />
      ))}
    </ul>
  );
}
```

The empty state distinguishes "no data" from "no matches". Users notice the difference.

## Step 6 — Form with pending and errors

```tsx
// src/features/tasks/components/TaskForm.tsx
import { useState, type FormEvent } from "react";
import { newTaskSchema } from "../model/schema";
import { useCreateTask } from "../hooks/useTasks";

export function TaskForm() {
  const createTask = useCreateTask();
  const [title, setTitle] = useState("");
  const [priority, setPriority] = useState("medium");
  const [error, setError] = useState<string | null>(null);

  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const parsed = newTaskSchema.safeParse({ title, priority });
    if (!parsed.success) {
      setError(parsed.error.issues[0]?.message ?? "Invalid task");
      return;
    }

    setError(null);
    createTask.mutate(parsed.data, {
      onSuccess: () => {
        setTitle("");
        setPriority("medium");
      },
    });
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <label htmlFor="title">Title</label>
      <input
        id="title"
        name="title"
        value={title}
        onChange={(event) => setTitle(event.currentTarget.value)}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? "title-error" : undefined}
        maxLength={120}
      />

      <label htmlFor="priority">Priority</label>
      <select
        id="priority"
        value={priority}
        onChange={(event) => setPriority(event.currentTarget.value)}
      >
        <option value="low">Low</option>
        <option value="medium">Medium</option>
        <option value="high">High</option>
      </select>

      <button type="submit" disabled={createTask.isPending}>
        {createTask.isPending ? "Creating…" : "Create task"}
      </button>

      {error ? <p id="title-error" role="alert">{error}</p> : null}
      {createTask.isError ? <p role="alert">{createTask.error.message}</p> : null}
    </form>
  );
}
```

The form reset happens in `onSuccess`, not immediately, so a failed request does not lose the user's input.

## Step 7 — Row with optimistic toggle

```tsx
// src/features/tasks/components/TaskItem.tsx
import type { Task } from "../model/types";
import { useToggleTask } from "../hooks/useTasks";

export function TaskItem({ task }: { task: Task }) {
  const toggle = useToggleTask();

  return (
    <li className={task.done ? "task task--done" : "task"}>
      <label>
        <input
          type="checkbox"
          checked={task.done}
          onChange={() => toggle.mutate(task)}
          disabled={toggle.isPending && toggle.variables?.id === task.id}
        />
        <span>{task.title}</span>
      </label>
      <span className={`priority priority--${task.priority}`}>{task.priority}</span>
      {toggle.isError && toggle.variables?.id === task.id ? (
        <span role="alert">Could not update. Reverted.</span>
      ) : null}
    </li>
  );
}
```

`toggle.variables` tells you which row is in flight, so one slow request does not disable every checkbox.

## Step 8 — Tests

```tsx
// src/features/tasks/TasksPage.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router";
import { expect, test, vi } from "vitest";
import { TasksPage } from "./TasksPage";

function renderPage() {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={client}>
      <MemoryRouter>
        <TasksPage />
      </MemoryRouter>
    </QueryClientProvider>,
  );
}

test("shows the empty state when there are no tasks", async () => {
  vi.stubGlobal("fetch", vi.fn(async () => Response.json([])));
  renderPage();
  expect(await screen.findByText(/no tasks yet/i)).toBeInTheDocument();
});

test("rejects an empty title", async () => {
  vi.stubGlobal("fetch", vi.fn(async () => Response.json([])));
  renderPage();
  await userEvent.click(await screen.findByRole("button", { name: /create task/i }));
  expect(await screen.findByRole("alert")).toHaveTextContent(/title is required/i);
});
```

Test the four states before the happy path if time is short — that is where bugs live.

| Layer | Test style |
|---|---|
| Schema | `safeParse` with valid, invalid, boundary values |
| Repository | Fake `fetch` / MSW handler |
| Query + mutation | Fresh `QueryClient`, assert visible result |
| Page | `MemoryRouter` + provider, user interactions |
| Journey | Playwright: create, filter, reload, complete |

## Step 9 — Accessibility pass

- [ ] The filter, title, and priority have visible labels.
- [ ] The error is text and linked with `aria-describedby`.
- [ ] The submit button is disabled only while a request is actually pending.
- [ ] The checkbox is operable with `Space` and has a name.
- [ ] The list is a `<ul>`; each row is an `<li>`.
- [ ] Focus is not lost when a row is removed or updated.

Details: [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md).

## Step 10 — Performance check

- [ ] The page renders once per filter change, not once per row.
- [ ] No `useEffect` fetches; the query library deduplicates.
- [ ] Typing in the title does not re-render the list.
- [ ] The list is virtualized above ~200 rows.
- [ ] Bundle impact of new dependencies is known.

Details: [03 Performance and React Compiler](../05%20Quality/03%20Performance%20and%20React%20Compiler.md).

## Review checklist

- [ ] Model and schema live in `model/`.
- [ ] All network access goes through `api/`.
- [ ] Server state is in the query cache, not `useState`.
- [ ] Filters live in the URL.
- [ ] Loading, empty, error, success, and pending states exist.
- [ ] Mutations roll back on failure and invalidate on settle.
- [ ] Tests cover the four states and the failure path.
- [ ] Keyboard and screen-reader names work.
- [ ] Types are strict, with no `any` at the boundary.

## Exercise

Implement editing a task title inline. It must:

1. Enter edit mode on double-click or via an "Edit" button.
2. Validate with the same schema.
3. Show a pending state on the row only.
4. Revert on failure.
5. Be keyboard accessible (Enter saves, Escape cancels).
6. Have a component test for the failure path.

Next in the series: add a real user session with [05 JWT Authentication and Sessions](05%20JWT%20Authentication%20and%20Sessions.md).

## Sources

- [react.dev · Managing State](https://react.dev/learn/managing-state)
- [react.dev · You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
- [TanStack Query · Queries](https://tanstack.com/query/latest/docs/framework/react/guides/queries)
- [TanStack Query · Optimistic updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates)
- [react.dev · useActionState](https://react.dev/reference/react/useActionState)
- [Testing Library · Priority](https://testing-library.com/docs/queries/about/#priority)
- [Zod](https://zod.dev/)

Verified 2026-12-09.
