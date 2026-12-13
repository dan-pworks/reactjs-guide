# Routing, Error Boundaries, Suspense, and Folder Structure

A React SPA needs four things beyond components: a router, a way to fail gracefully, a way to load code lazily, and a folder layout that survives growth.

## Routing with React Router 8

Install the unified package:

```bash
npm install react-router
```

### Data router setup

```tsx
// src/app/router.tsx
import { createBrowserRouter, RouterProvider } from "react-router";
import { AppLayout } from "./AppLayout";
import { HomePage } from "../features/home/HomePage";
import { TasksPage } from "../features/tasks/TasksPage";
import { TaskPage } from "../features/tasks/TaskPage";
import { NotFound } from "./NotFound";
import { RouteError } from "./RouteError";

const router = createBrowserRouter([
  {
    path: "/",
    element: <AppLayout />,
    errorElement: <RouteError />,
    children: [
      { index: true, element: <HomePage /> },
      { path: "tasks", element: <TasksPage /> },
      { path: "tasks/:taskId", element: <TaskPage /> },
      { path: "*", element: <NotFound /> },
    ],
  },
]);

export function AppRouter() {
  return <RouterProvider router={router} />;
}
```

### Layout and outlet

`<Outlet />` renders the matched child route.

```tsx
import { NavLink, Outlet } from "react-router";

export function AppLayout() {
  return (
    <div className="app">
      <header>
        <nav aria-label="Main">
          <NavLink to="/">Home</NavLink>{" "}
          <NavLink
            to="/tasks"
            className={({ isActive }) => (isActive ? "nav-link nav-link--active" : "nav-link")}
          >
            Tasks
          </NavLink>
        </nav>
      </header>

      <main>
        <Outlet />
      </main>
    </div>
  );
}
```

### Params and navigation

```tsx
import { useNavigate, useParams } from "react-router";

export function TaskPage() {
  const { taskId } = useParams<{ taskId: string }>();
  const navigate = useNavigate();

  if (!taskId) return <p>Missing task id.</p>;

  return (
    <section>
      <h1>Task {taskId}</h1>
      <button onClick={() => navigate("/tasks")}>Back to tasks</button>
    </section>
  );
}
```

### Search params

Filters and pagination belong in the URL. See [02 State Management and Data Fetching](02%20State%20Management%20and%20Data%20Fetching.md).

```tsx
const [params, setParams] = useSearchParams();
const status = params.get("status") ?? "all";
```

### Lazy routes

```tsx
import { lazy, Suspense } from "react";

const TaskPage = lazy(() => import("../features/tasks/TaskPage"));

{
  path: "tasks/:taskId",
  element: (
    <Suspense fallback={<Spinner />}>
      <TaskPage />
    </Suspense>
  ),
}
```

`TaskPage.tsx` must have a default export for `lazy`.

### Deploying an SPA

Static hosts must rewrite unknown paths to `index.html`, or refreshing `/tasks/42` returns 404.

| Host | Configuration |
|---|---|
| Netlify | `_redirects`: `/* /index.html 200` |
| Vercel | Rewrite all paths to `/index.html` |
| Nginx | `try_files $uri $uri/ /index.html;` |
| GitHub Pages | Use a 404 fallback or hash routing |

### React Router vs Next.js

| Need | React Router 8 | Next.js App Router |
|---|---|---|
| Client SPA | ✅ Native | ✅ Supported |
| Server rendering | ✅ Framework mode | ✅ Default |
| Server Components | ❌ | ✅ |
| File-based routes | Optional framework mode | ✅ |
| Learning curve | Lower | Higher |

React's own docs recommend a framework for production; this vault uses React Router library mode because it keeps the client model visible. Server Components are covered in [03 React 19 Features and Sources](../07%20Reference/03%20React%2019%20Features%20and%20Sources.md).

## Error boundaries

An error boundary catches render, lifecycle, and constructor errors in its subtree. It does **not** catch event handler, async, or server errors.

```tsx
import { Component, type ErrorInfo, type ReactNode } from "react";

type Props = { fallback: ReactNode; children: ReactNode };
type State = { hasError: boolean };

export class ErrorBoundary extends Component<Props, State> {
  state: State = { hasError: false };

  static getDerivedStateFromError(): State {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error("Unhandled UI error", error, info.componentStack);
    reportToTelemetry(error);
  }

  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

Usage:

```tsx
<ErrorBoundary fallback={<p role="alert">Something went wrong.</p>}>
  <TaskChart />
</ErrorBoundary>
```

Place boundaries around regions that can fail independently (a widget, a route, a panel), not only at the app root.

### Route errors

```tsx
import { isRouteErrorResponse, useRouteError } from "react-router";

export function RouteError() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    return (
      <section role="alert">
        <h1>{error.status}</h1>
        <p>{error.statusText}</p>
      </section>
    );
  }

  return (
    <section role="alert">
      <h1>Unexpected error</h1>
      <p>{error instanceof Error ? error.message : "Unknown error"}</p>
    </section>
  );
}
```

### Error boundary limits

| Error source | Caught? | Handle with |
|---|---|---|
| Render | ✅ | Error boundary |
| Lifecycle | ✅ | Error boundary |
| Event handler | ❌ | `try`/`catch` + local error state |
| Async promise | ❌ | `catch` or query library |
| Server | ❌ | Server logs + error responses |
| Route loader | ✅ | `errorElement` |

## Suspense

`<Suspense>` shows a fallback while a subtree is not ready: lazy components, `use(promise)`, or Suspense-enabled data libraries.

```tsx
<Suspense fallback={<TaskSkeleton />}>
  <TaskDetails taskId={taskId} />
</Suspense>
```

Guidelines:

- Put boundaries where a loading skeleton makes sense, not only at the root.
- Keep fallbacks layout-stable to avoid content jumps.
- Do not use Suspense as a generic `isLoading` flag; it is a rendering mechanism.
- Errors thrown during suspension are handled by the nearest Error Boundary.

```tsx
<ErrorBoundary fallback={<TaskError />}>
  <Suspense fallback={<TaskSkeleton />}>
    <TaskDetails taskId={taskId} />
  </Suspense>
</ErrorBoundary>
```

## Folder structure

Feature-first, with a small shared layer:

```text
src/
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   ├── providers.tsx
│   ├── AppLayout.tsx
│   ├── RouteError.tsx
│   └── NotFound.tsx
├── features/
│   └── tasks/
│       ├── api/
│       │   ├── taskRepository.ts
│       │   └── httpTaskRepository.ts
│       ├── components/
│       │   ├── TaskList.tsx
│       │   ├── TaskItem.tsx
│       │   └── TaskForm.tsx
│       ├── hooks/
│       │   ├── useTasks.ts
│       │   └── useTaskFilters.ts
│       ├── model/
│       │   ├── types.ts
│       │   └── schema.ts
│       ├── TaskPage.tsx
│       └── index.ts          # public surface
├── shared/
│   ├── ui/                   # Button, Dialog, Spinner
│   ├── lib/                  # dates, http, result helpers
│   └── hooks/                # generic hooks
├── test/
│   ├── setup.ts
│   └── render.tsx
└── main.tsx
```

Rules:

- A feature imports from another feature **only through its `index.ts`**.
- Shared code must not import from features.
- Tests live next to the code or in a mirrored `__tests__` folder; pick one.
- Route components live at the feature root; internal components stay in `components/`.
- `app/` is the composition root: providers, router, layout, global error handling.

```ts
// features/tasks/index.ts
export { TaskPage } from "./TaskPage";
export { useTasks } from "./hooks/useTasks";
export type { Task } from "./model/types";
```

This keeps refactors local: moving `TaskList` does not touch other features.

## Exercise

1. Add routes for `/tasks`, `/tasks/:taskId`, and a 404.
2. Put filters in search params and verify a refresh keeps them.
3. Lazy-load the task detail route and show a skeleton.
4. Add a route error element and a component-level Error Boundary around a chart.
5. Restructure one feature into `api/`, `components/`, `hooks/`, `model/`, with an `index.ts` public surface.

## Sources

- [React Router · Installation](https://reactrouter.com/start/library/installation)
- [React Router · Picking a Mode](https://reactrouter.com/start/modes)
- [React Router · createBrowserRouter](https://reactrouter.com/api/data-routers/createBrowserRouter)
- [react.dev · <Suspense>](https://react.dev/reference/react/Suspense)
- [react.dev · lazy](https://react.dev/reference/react/lazy)
- [react.dev · ErrorBoundary (Component)](https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary)
- [react.dev · Creating a React App](https://react.dev/learn/creating-a-react-app)
- [Next.js · Docs](https://nextjs.org/docs)

Verified 2026-12-09.
