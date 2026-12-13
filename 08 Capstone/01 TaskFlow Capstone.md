# TaskFlow Capstone

Build **TaskFlow**, a typed task board. It is deliberately small in scope and complete in depth: every phase of this vault appears once, in a feature you can finish in 2–3 weeks.

No backend is required. Start with an in-memory repository behind the `TaskRepository` interface, add artificial latency and failures, and swap in HTTP later without touching the UI.

## Brief

A single-page app where a user can:

- See all tasks, filtered by status and priority, searched by title.
- Create a task with a title and priority.
- Complete and reopen a task with optimistic feedback.
- Edit a title inline and delete a task with confirmation.
- Share a filtered view through the URL.
- Use the whole app with a keyboard and a screen reader.

Non-goals: authentication, real-time collaboration, drag-and-drop, mobile apps, a server.

## Architecture

```mermaid
flowchart TD
  UI["Pages + components"] --> H["Feature hooks<br/>useTasks, useTaskFilters, useTaskBoard"]
  H --> Q["TanStack Query cache"]
  Q --> R["TaskRepository interface"]
  R --> M["In-memory adapter<br/>(capstone default)"]
  R --> HTTP["HTTP adapter<br/>(optional)"]
  UI --> URL["URL search params"]
```

| Layer | Rule |
|---|---|
| `model/` | Types and Zod schemas. No React, no fetch. |
| `api/` | Implements `TaskRepository`. No React. |
| `hooks/` | Query keys, mutations, URL state. No JSX. |
| `components/` | Props in, JSX out. No fetch. |
| `TasksPage` | Composes the above and renders states. |
| `app/` | Providers, router, layout, error handling. |

Folder shape: see [03 Routing, Error Boundaries, Suspense, and Folder Structure](../04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md).

## Data model

```ts
export type Priority = "low" | "medium" | "high";
export type TaskStatus = "open" | "done";

export type Task = {
  id: string;
  title: string;
  priority: Priority;
  status: TaskStatus;
  createdAt: string;
  updatedAt: string;
};

export type NewTask = Pick<Task, "title" | "priority">;
```

```ts
import { z } from "zod";

export const taskSchema: z.ZodType<Task> = z.object({
  id: z.string(),
  title: z.string().min(1).max(120),
  priority: z.enum(["low", "medium", "high"]),
  status: z.enum(["open", "done"]),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});
```

Model the status as a union, not a `done: boolean` plus an `archived: boolean`. Impossible states should not compile.

## Repository contract

```ts
export interface TaskRepository {
  list(signal?: AbortSignal): Promise<Task[]>;
  create(input: NewTask): Promise<Task>;
  update(id: string, patch: Partial<Pick<Task, "title" | "priority" | "status">>): Promise<Task>;
  remove(id: string): Promise<void>;
}
```

```ts
// Capstone adapter: in-memory with latency, persistence, and failure injection.
export function createMemoryTaskRepository(seed: Task[] = []): TaskRepository {
  let tasks = [...seed];
  const wait = (ms: number, signal?: AbortSignal) =>
    new Promise<void>((resolve, reject) => {
      const id = setTimeout(resolve, ms);
      signal?.addEventListener("abort", () => {
        clearTimeout(id);
        reject(new DOMException("Aborted", "AbortError"));
      });
    });

  const fail = () => {
    if (Math.random() < 0.15) throw new Error("Simulated network failure");
  };

  return {
    async list(signal) {
      await wait(400, signal);
      return tasks;
    },
    async create(input) {
      await wait(500);
      fail();
      const now = new Date().toISOString();
      const task: Task = {
        id: crypto.randomUUID(),
        title: input.title,
        priority: input.priority,
        status: "open",
        createdAt: now,
        updatedAt: now,
      };
      tasks = [...tasks, task];
      return task;
    },
    async update(id, patch) {
      await wait(500);
      fail();
      const existing = tasks.find((task) => task.id === id);
      if (!existing) throw new Error("Task not found");
      const updated = { ...existing, ...patch, updatedAt: new Date().toISOString() };
      tasks = tasks.map((task) => (task.id === id ? updated : task));
      return updated;
    },
    async remove(id) {
      await wait(400);
      fail();
      tasks = tasks.filter((task) => task.id !== id);
    },
  };
}
```

Fifteen percent failures are enough to prove your error and rollback paths work. Turn failure injection off for the final demo.

## Milestones

### M0 · Skeleton (day 1)

- [ ] Vite `react-ts` project with strict TypeScript.
- [ ] Linter with hooks and `jsx-a11y` rules (oxlint in the Vite template); Prettier.
- [ ] `package.json` scripts: `typecheck` (`tsc -b`), `test`, `test:run`.
- [ ] `app/` with providers, router, layout, error element, 404.
- [ ] `npm run typecheck`, `lint`, `test:run`, `build` all pass.
- [ ] CI runs the four commands.

Reference: [01 Build a Typed App from Scratch](../06%20Guides/01%20Build%20a%20Typed%20App%20from%20Scratch.md).

### M1 · Read path (days 2–4)

- [ ] `TaskRepository` + in-memory adapter.
- [ ] `useTasks` query with abort signal.
- [ ] Filters (`status`, `priority`, `q`) in URL search params.
- [ ] Loading, empty, error, success states.
- [ ] Empty state distinguishes "no tasks" from "no matches".
- [ ] One component test per state.

Acceptance: refreshing a filtered URL reproduces the same view, and the error state has a working retry.

### M2 · Write path (days 5–8)

- [ ] Create form with schema validation and pending state.
- [ ] Optimistic status toggle with rollback on failure.
- [ ] Inline title edit with validation.
- [ ] Delete with a confirmation dialog.
- [ ] Every mutation invalidates or updates the cache consistently.
- [ ] Tests for success and failure of each mutation.

Acceptance: killing the network mid-mutation leaves the UI consistent, and the user sees an error.

Reference: [02 Build a Feature End to End](../06%20Guides/02%20Build%20a%20Feature%20End%20to%20End.md), [05 Action Hooks](../03%20Hooks/05%20Action%20Hooks.md).

### M3 · Navigation and resilience (days 9–10)

- [ ] `/tasks` and `/tasks/:taskId` routes.
- [ ] Lazy-loaded detail route with a layout-stable skeleton.
- [ ] Route `errorElement` and a component-level Error Boundary around the board.
- [ ] 404 route.
- [ ] Deep-link refresh works in the production preview.

Acceptance: an error in the board does not blank the header or navigation.

### M4 · Tests and accessibility (days 11–13)

- [ ] Reducer and schema unit tests.
- [ ] Component tests for all four states and every mutation failure.
- [ ] One end-to-end journey: create → filter → complete → reload.
- [ ] Keyboard-only pass: create, edit, toggle, delete, navigate.
- [ ] Visible focus, labelled fields, announced errors.
- [ ] Axe check with zero violations on `/tasks`.

Reference: [01 Testing](../05%20Quality/01%20Testing.md), [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md).

### M5 · Performance and ship (days 14–15)

- [ ] Profile the list with 1,000 seeded tasks.
- [ ] Apply one structural fix and one measured optimization.
- [ ] Confirm typing latency and interaction latency.
- [ ] Inspect the bundle; lazy-load anything heavy.
- [ ] `npm run build && npm run preview` passes the full manual test.
- [ ] Deploy with SPA rewrites configured.
- [ ] README documents setup, commands, and decisions.

Reference: [03 Performance and React Compiler](../05%20Quality/03%20Performance%20and%20React%20Compiler.md).

## Required behaviours

| Behaviour | Detail |
|---|---|
| Filter | Status and priority in the URL; invalid values fall back safely |
| Search | Debounced or deferred; empty query shows all |
| Create | Trims the title, rejects empty, resets only on success |
| Toggle | Instant UI, rolls back on failure, one row pending at a time |
| Edit | Enter saves, Escape cancels, same schema as create |
| Delete | Confirmation dialog with focus management |
| Errors | Text, announced, retryable, no stack traces in production |
| Empty | Different copy for "no tasks" and "no matches" |

## Rubric

| Area | Weight | Excellent |
|---|---|---|
| Types | 15% | Strict, no `any`, discriminated unions, schema-inferred types |
| State design | 15% | Server state in cache, filters in URL, minimal local state |
| Component design | 15% | Small components, composition over flags, no prop drilling |
| Correctness | 20% | Loading/empty/error/success, rollback, no races |
| Tests | 15% | Behaviour-focused, failure paths covered |
| Accessibility | 10% | Keyboard, names, announcements, axe clean |
| Performance | 5% | Measured, one structural win, justified memoization |
| Delivery | 5% | CI green, deployed, README accurate |

A feature that works but has no failure state scores lower than one that fails visibly and recovers.

## Definition of done

- [ ] All milestones checked.
- [ ] No `TODO` without an issue link.
- [ ] No `"use no memo"` without a documented reason.
- [ ] `npm run typecheck`, lint, tests, and build pass on a clean clone.
- [ ] Manual keyboard pass on the deployed build.
- [ ] One measured performance improvement recorded before/after.
- [ ] README explains the architecture in under one page.

## Stretch goals

Only after the definition of done:

- Swap the in-memory adapter for HTTP + MSW in development.
- Add `<Activity>` to preserve board state when navigating to detail.
- Add View Transitions for route changes, gated behind `prefers-reduced-motion`.
- Add a `browser()`-gated widget that needs `localStorage`.
- Add optimistic inline editing with `useOptimistic`.
- Add pagination or virtualization for 10,000 tasks.
- Add authentication and a real session with [05 JWT Authentication and Sessions](../06%20Guides/05%20JWT%20Authentication%20and%20Sessions.md).

## Self-review questions

1. Where does each piece of state live, and why?
2. Which effects exist, and which external system does each synchronize with?
3. What happens when every mutation fails?
4. Can a keyboard-only user complete every task?
5. What did you measure, and what changed?
6. Which abstraction has only one call site, and can it be deleted?

If you can answer all six in a code review, you have finished the vault.

## Sources

- [react.dev · Learn](https://react.dev/learn)
- [react.dev · Thinking in React](https://react.dev/learn/thinking-in-react)
- [TanStack Query · Overview](https://tanstack.com/query/latest/docs/framework/react/overview)
- [React Router · Picking a Mode](https://reactrouter.com/start/modes)
- [Testing Library · Intro](https://testing-library.com/docs/react-testing-library/intro/)
- [W3C · WCAG 2.2](https://www.w3.org/WAI/WCAG22/quickref/)
- [web.dev · Core Web Vitals](https://web.dev/vitals/)
- [MDN · View Transition API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API)

Verified 2026-12-09.
