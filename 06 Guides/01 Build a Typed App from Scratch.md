# Build a Typed App from Scratch

A repeatable recipe for going from an empty folder to a typed React app with routing, data fetching, tests, and linting. Commands are given for macOS/Linux shells and Windows PowerShell where they differ. Full translations: [04 Cross-Platform Command Reference](04%20Cross-Platform%20Command%20Reference.md).

## 1. Prerequisites

| Requirement | Check |
|---|---|
| Node.js LTS (26.x) | `node -v` |
| npm 11+ | `npm -v` |
| Git | `git --version` |

If a check fails, see [02 Setup and Toolchain](../01%20Foundations/02%20Setup%20and%20Toolchain.md).

## 2. Scaffold

```bash
npm create vite@latest taskflow -- --template react-ts
cd taskflow
npm install
```

Windows PowerShell: the same two commands. The `--` is required so npm passes `--template` to Vite.

```bash
npm run dev
```

Open the printed URL. You should see the Vite + React counter.

## 3. Baseline cleanup

Delete the demo content but keep the structure:

- `src/App.tsx` → replace with a minimal shell.
- `src/App.css`, `src/assets/react.svg` → remove or ignore.
- `public/vite.svg` → replace with your own icon later.
- `index.html` → set `<title>` and `<html lang="en">`.

```tsx
// src/App.tsx
export default function App() {
  return (
    <main>
      <h1>TaskFlow</h1>
    </main>
  );
}
```

## 4. Dependencies

One command per concern, so you can stop early if you do not need a piece.

```bash
# Routing
npm install react-router

# Server state
npm install @tanstack/react-query

# Validation
npm install zod

# Tests
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event

# Network mocking (optional)
npm install -D msw

# Lint and format extras
npm install -D prettier
```

> [!note] The Vite 8 template uses oxlint
> Enable `jsx-a11y` in `.oxlintrc.json` (see [02 Setup and Toolchain](../01%20Foundations/02%20Setup%20and%20Toolchain.md)). If your template uses ESLint, also install `eslint-config-prettier` and `eslint-plugin-jsx-a11y`.

> [!tip] Pin what matters
> Commit `package-lock.json`. Use exact versions for React and TypeScript until the team agrees on an upgrade cadence.

## 5. Folder skeleton

```text
src/
├── app/
│   ├── App.tsx
│   ├── providers.tsx
│   ├── router.tsx
│   ├── AppLayout.tsx
│   ├── RouteError.tsx
│   └── NotFound.tsx
├── features/
│   └── tasks/
│       ├── api/
│       │   └── taskRepository.ts
│       ├── components/
│       ├── hooks/
│       ├── model/
│       │   └── types.ts
│       ├── TasksPage.tsx
│       └── index.ts
├── shared/
│   ├── ui/
│   ├── lib/
│   └── hooks/
├── test/
│   ├── setup.ts
│   └── render.tsx
├── main.tsx
└── index.css
```

Create it with `mkdir -p` (macOS/Linux) or `New-Item -ItemType Directory` (PowerShell):

```bash
mkdir -p src/app src/features/tasks/{api,components,hooks,model} src/shared/{ui,lib,hooks} src/test
```

```powershell
New-Item -ItemType Directory -Force src/app, src/features/tasks/api, src/features/tasks/components, src/features/tasks/hooks, src/features/tasks/model, src/shared/ui, src/shared/lib, src/shared/hooks, src/test
```

## 6. Providers

```tsx
// src/app/providers.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import type { ReactNode } from "react";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, retry: 1, refetchOnWindowFocus: false },
  },
});

export function Providers({ children }: { children: ReactNode }) {
  return <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>;
}
```

## 7. Router

```tsx
// src/app/router.tsx
import { createBrowserRouter, RouterProvider } from "react-router";
import { AppLayout } from "./AppLayout";
import { NotFound } from "./NotFound";
import { RouteError } from "./RouteError";
import { TasksPage } from "../features/tasks";

const router = createBrowserRouter([
  {
    path: "/",
    element: <AppLayout />,
    errorElement: <RouteError />,
    children: [
      { index: true, element: <p>Welcome to TaskFlow.</p> },
      { path: "tasks", element: <TasksPage /> },
      { path: "*", element: <NotFound /> },
    ],
  },
]);

export function AppRouter() {
  return <RouterProvider router={router} />;
}
```

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { Providers } from "./app/providers";
import { AppRouter } from "./app/router";
import "./index.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <Providers>
      <AppRouter />
    </Providers>
  </StrictMode>,
);
```

## 8. Tests

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    css: true,
  },
});
```

```ts
// src/test/setup.ts
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach } from "vitest";

afterEach(() => cleanup());
```

Add the test and typecheck scripts to `package.json`:

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "typecheck": "tsc -b"
  }
}
```

```bash
npm run test:run
npm run typecheck
```

## 9. First feature slice

```ts
// src/features/tasks/model/types.ts
import { z } from "zod";

export const taskSchema = z.object({
  id: z.string(),
  title: z.string(),
  done: z.boolean(),
});

export const taskListSchema = z.array(taskSchema);

export type Task = z.infer<typeof taskSchema>;
```

```ts
// src/features/tasks/api/taskRepository.ts
import { taskListSchema, type Task } from "../model/types";

export interface TaskRepository {
  list(signal?: AbortSignal): Promise<Task[]>;
}

export function createHttpTaskRepository(baseUrl: string): TaskRepository {
  return {
    async list(signal) {
      const response = await fetch(`${baseUrl}/tasks`, { signal });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return taskListSchema.parse(await response.json());
    },
  };
}

export const taskRepository = createHttpTaskRepository("/api");
```

```tsx
// src/features/tasks/hooks/useTasks.ts
import { useQuery } from "@tanstack/react-query";
import { taskRepository } from "../api/taskRepository";

export function useTasks() {
  return useQuery({
    queryKey: ["tasks"],
    queryFn: ({ signal }) => taskRepository.list(signal),
  });
}
```

```tsx
// src/features/tasks/TasksPage.tsx
import { useTasks } from "./hooks/useTasks";

export function TasksPage() {
  const { data, isPending, isError, error } = useTasks();

  if (isPending) return <p>Loading…</p>;
  if (isError) return <p role="alert">Could not load tasks: {error.message}</p>;
  if (data.length === 0) return <p>No tasks yet.</p>;

  return (
    <ul>
      {data.map((task) => (
        <li key={task.id}>{task.title}</li>
      ))}
    </ul>
  );
}
```

```ts
// src/features/tasks/index.ts
export { TasksPage } from "./TasksPage";
export { useTasks } from "./hooks/useTasks";
export type { Task } from "./model/types";
```

## 10. Quality gates

```bash
npm run typecheck
npm run lint
npm run test:run
npm run build
npm run preview
```

Add these to CI in this order. A failing type check is cheaper than a failing browser test.

## 11. Single-page hosting

Configure a rewrite so deep links work:

| Host | Rule |
|---|---|
| Netlify | `/* /index.html 200` in `_redirects` |
| Vercel | Rewrite `/(.*)` to `/index.html` |
| Nginx | `try_files $uri $uri/ /index.html;` |
| GitHub Pages | 404 fallback or hash router |

## Checklist

- [ ] Node LTS installed and `node -v` verified.
- [ ] Project scaffolded with the `react-ts` template.
- [ ] Strict TypeScript with `noUncheckedIndexedAccess`.
- [ ] Linter includes hooks and `jsx-a11y` rules.
- [ ] Router, providers, and layout live in `app/`.
- [ ] One feature slice with `api/`, `hooks/`, `model/`, `index.ts`.
- [ ] Tests run in CI and cover loading, empty, error, success.
- [ ] Deep links work in production hosting.

## Next

Continue with [02 Build a Feature End to End](02%20Build%20a%20Feature%20End%20to%20End.md) to turn this skeleton into a complete slice. When you need a real user session, add [05 JWT Authentication and Sessions](05%20JWT%20Authentication%20and%20Sessions.md).

## Sources

- [react.dev · Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)
- [Vite · Getting Started](https://vite.dev/guide/)
- [React Router · Installation](https://reactrouter.com/start/library/installation)
- [TanStack Query · Installation](https://tanstack.com/query/latest/docs/framework/react/installation)
- [Vitest · Getting Started](https://vitest.dev/guide/)
- [Testing Library · Setup](https://testing-library.com/docs/react-testing-library/setup)

Verified 2026-12-09.
