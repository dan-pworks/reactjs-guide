# Testing

Test behaviour your users can observe, not the internals of your components. The stack in this vault: **Vitest** for the runner, **Testing Library** for rendering and queries, **MSW** for the network, **Playwright** for end-to-end flows.

## The shape of the suite

```mermaid
flowchart TD
  E2E["Few E2E tests<br/>Playwright<br/>critical journeys"] --> C["Many component tests<br/>Vitest + Testing Library<br/>user-visible behaviour"]
  C --> U["Unit tests<br/>pure functions, reducers, schemas"]
```

- **Unit**: pure logic, reducers, formatters, validation. Fast, no DOM.
- **Component**: render a component, interact like a user, assert visible output.
- **E2E**: real browser, real routing, mocked or seeded backend. Keep these few and meaningful.

## Install

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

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

Add the test scripts to `package.json`:

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

## Query priority

Testing Library queries are ordered by how accessible they are:

| Priority | Query | Use for |
|---|---|---|
| 1 | `getByRole` | Buttons, headings, inputs, dialogs |
| 2 | `getByLabelText` | Form fields |
| 3 | `getByPlaceholderText` | Only when there is no label |
| 4 | `getByText` | Static text |
| 5 | `getByDisplayValue` | Current input value |
| 6 | `getByAltText` | Images |
| 7 | `getByTitle` | Tooltips / titles |
| 8 | `getByTestId` | Last resort |

If a query is hard, the markup is probably hard to use. Fix the component, not the query.

## Component test

```tsx
// src/features/tasks/TaskForm.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, test, vi } from "vitest";
import { TaskForm } from "./TaskForm";

describe("TaskForm", () => {
  test("submits a trimmed title", async () => {
    const onCreate = vi.fn();
    render(<TaskForm onCreate={onCreate} />);

    await userEvent.type(screen.getByLabelText(/title/i), "  Write tests  ");
    await userEvent.click(screen.getByRole("button", { name: /create/i }));

    expect(onCreate).toHaveBeenCalledWith({ title: "Write tests" });
  });

  test("shows a validation error", async () => {
    render(<TaskForm onCreate={vi.fn()} />);

    await userEvent.click(screen.getByRole("button", { name: /create/i }));

    expect(await screen.findByRole("alert")).toHaveTextContent(/title is required/i);
  });
});
```

Rules:

- Prefer `userEvent` over `fireEvent`; it models real interaction.
- Use `findBy*` for async UI, `getBy*` for synchronous, `queryBy*` for absence.
- Assert what the user sees, not state variables.
- Do not test implementation details (hook calls, internal class names).
- Wrap manual state updates in `act` only when Testing Library cannot.

### Testing async data

```tsx
test("renders tasks from the API", async () => {
  render(<TasksPage />, { wrapper: QueryWrapper });

  expect(await screen.findByText("Write tests")).toBeInTheDocument();
  expect(screen.queryByText(/loading/i)).not.toBeInTheDocument();
});
```

Use a fresh `QueryClient` per test:

```tsx
function QueryWrapper({ children }: { children: React.ReactNode }) {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

## Network mocking with MSW

MSW intercepts `fetch` at the network boundary, so components use the same code as production.

```bash
npm install -D msw
npx msw init public/ --save
```

```ts
// src/test/server.ts
import { http, HttpResponse } from "msw";
import { setupServer } from "msw/node";

export const server = setupServer(
  http.get("/api/tasks", () =>
    HttpResponse.json([{ id: "1", title: "Write tests", done: false }]),
  ),
  http.post("/api/tasks", async ({ request }) => {
    const body = (await request.json()) as { title: string };
    return HttpResponse.json({ id: "2", ...body, done: false }, { status: 201 });
  }),
);
```

```ts
// src/test/setup.ts (add)
import { afterAll, afterEach, beforeAll } from "vitest";
import { server } from "./server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

Override a handler per test:

```ts
server.use(http.get("/api/tasks", () => HttpResponse.json({ message: "boom" }, { status: 500 })));
```

`onUnhandledRequest: "error"` prevents silent real network calls.

## End-to-end with Playwright

```bash
npm init playwright@latest
```

```ts
// e2e/tasks.spec.ts
import { expect, test } from "@playwright/test";

test("creates and completes a task", async ({ page }) => {
  await page.goto("/");
  await page.getByRole("link", { name: "Tasks" }).click();

  await page.getByLabel("Title").fill("Ship the release");
  await page.getByRole("button", { name: "Create task" }).click();

  const row = page.getByRole("listitem").filter({ hasText: "Ship the release" });
  await expect(row).toBeVisible();

  await row.getByRole("checkbox").check();
  await expect(row).toHaveClass(/done/);
});
```

Keep E2E for the flows that would cost money or trust if broken: sign-in, checkout, creating and deleting data, permissions.

## What to test

| Test | Why |
|---|---|
| Reducers and pure functions | Cheap, exhaustive, catches logic errors |
| Validation schemas | Trust boundary |
| Component states: loading, empty, error, success | Most bugs live here |
| User interactions: type, click, submit, keyboard | Behaviour |
| Accessibility names and roles | Also improves the UI |
| Critical E2E journeys | Integration confidence |

## What not to test

- Internal state variables or hook call counts.
- Exact DOM structure or CSS classes (unless the class is the contract).
- Third-party library internals.
- Every branch of a trivial component.

Coverage is a diagnostic, not a target. 100% coverage with no behaviour assertions is worthless.

## Common failures

| Symptom | Cause | Fix |
|---|---|---|
| `not wrapped in act(...)` | State updated outside React's awareness | Await the user event; use `findBy*` |
| `Unable to find role` | Element is not accessible or query is wrong | Inspect the accessibility tree; add a label |
| Test passes alone, fails in suite | Shared state or missing cleanup | Fresh QueryClient; `cleanup` after each |
| `fetch is not defined` | Wrong environment | `environment: "jsdom"` |
| Real network calls in tests | MSW not started or unhandled request allowed | `server.listen`, `onUnhandledRequest: "error"` |

## Exercise

Write three tests for the task form:

1. A reducer unit test for adding a task.
2. A component test for the empty-title validation message.
3. A Playwright test that creates a task, reloads the page, and confirms it persisted.

Then delete any test that asserts implementation details instead of user-visible behaviour.

## Sources

- [Vitest · Getting Started](https://vitest.dev/guide/)
- [Vitest · Configuration](https://vitest.dev/config/)
- [Testing Library · React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Testing Library · Query priority](https://testing-library.com/docs/queries/about/#priority)
- [Testing Library · user-event](https://testing-library.com/docs/user-event/intro)
- [MSW · Getting started](https://mswjs.io/docs/getting-started)
- [Playwright · Getting started](https://playwright.dev/docs/intro)
- [react.dev · act](https://react.dev/reference/react/act)

Verified 2026-12-09.
