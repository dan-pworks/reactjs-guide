# React 19 Features and Sources

What changed in React 19.x, what it means for application code, and the official sources behind every claim in this vault. Versions verified against the npm registry and react.dev on **2026-12-09**.

## Release timeline

| Release | Date | Headline |
|---|---|---|
| React 19.0 | 2024-12-05 | Actions, `use`, ref as a prop, Server Components stable, document metadata |
| React Compiler 1.0 | 2025-10-07 | Automatic memoization, stable |
| React 19.1 | 2025-03-28 | Bug fixes and small improvements |
| React 19.2 | 2025-10-01 | `<Activity>`, `useEffectEvent`, `cacheSignal`, Performance Tracks, partial pre-rendering |
| React 19.3 | 2026-09-09 | View Transitions, Fragment Refs, `browser()`, Trusted Types, Context in Server Components |

Patch baseline used in this vault: **React 19.3.1**, TypeScript **7.0.2**, Vite **8.4.2**, Vitest **5.1.2**, React Router **8.5.3**, TanStack Query **5.108.7**, Node **26.15.0 LTS**.

## React 19.0

### Actions and form hooks

A form can take an async function as `action`. React manages the submit lifecycle, and the new hooks expose its state.

| API | Purpose |
|---|---|
| `<form action={fn}>` | Submit without a manual `onSubmit` + `preventDefault` |
| `useActionState` | Action result + pending state, queued dispatches |
| `useFormStatus` | Pending/data/method of the parent form |
| `useOptimistic` | Instant UI during a pending mutation |

```tsx
const [state, formAction, isPending] = useActionState(saveTask, initialState);
return <form action={formAction}>...</form>;
```

Details: [05 Action Hooks](../03%20Hooks/05%20Action%20Hooks.md).

### `use`

Reads a promise or context during render. It is **not** a hook and can be called conditionally. Promise reads suspend; wrap them in `<Suspense>`.

```tsx
const comments = use(commentsPromise);
```

Details: [06 Advanced Hooks](../03%20Hooks/06%20Advanced%20Hooks.md).

### `ref` as a prop

Function components receive `ref` like any other prop. `forwardRef` is no longer required for new code.

```tsx
function Input({ ref, ...rest }: React.ComponentProps<"input"> & { ref?: React.Ref<HTMLInputElement> }) {
  return <input ref={ref} {...rest} />;
}
```

### Context as a provider

```tsx
<ThemeContext value={theme}>{children}</ThemeContext>
```

`<ThemeContext.Provider>` still works.

### Document metadata and resource preloading

React 19 hoists `<title>`, `<meta>`, and `<link>` to `<head>`, deduplicates them, and provides `preload`, `preinit`, `prefetchDNS`, and `preconnect` from `react-dom`.

```tsx
<title>Tasks · TaskFlow</title>
<meta name="description" content="Manage your tasks" />
```

### Server Components and Server Functions

Server Components render on the server and ship no component code to the client. Server Functions (`"use server"`) let client components call server code. These require a framework (Next.js App Router, React Router framework mode) and are out of scope for the Vite SPA used in this vault. See [03 Routing, Error Boundaries, Suspense, and Folder Structure](../04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md).

### Removed and deprecated in 19

| Change | Effect |
|---|---|
| `propTypes` ignored | Use TypeScript |
| `defaultProps` removed for function components | Use default parameters |
| String refs removed | Use callback refs or `useRef` |
| Legacy context removed | Use `createContext` |
| `react-test-renderer` deprecated | Use Testing Library |
| `ReactDOM.render` removed | Use `createRoot` |

## React 19.2

### `<Activity>`

Keeps a subtree mounted while hiding it. State is preserved, effects are unmounted, and updates are deferred.

```tsx
<Activity mode={isVisible ? "visible" : "hidden"}>
  <Page />
</Activity>
```

Use it to keep a tab's state, pre-render a likely next screen, or preserve a form while the user navigates away. Do not use it as a replacement for conditional rendering when you want the DOM gone.

### `useEffectEvent`

Extracts non-reactive logic from an effect. The event always reads the latest props and state but is not a dependency.

```tsx
const onConnected = useEffectEvent(() => {
  showNotification(`Connected to ${roomId}`, theme);
});

useEffect(() => {
  const connection = createConnection(roomId);
  connection.on("connected", onConnected);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]); // theme is intentionally not a dependency
```

Call it only from effects or other Effect Events. Do not use it to hide a dependency that should re-run the effect. Details: [03 Effect Hooks](../03%20Hooks/03%20Effect%20Hooks.md).

### `cacheSignal`

Server Components only. Lets cached work observe when the cache lifetime ends, so it can abort fetches when rendering completes, aborts, or fails.

```ts
const dedupedFetch = cache(fetch);
await dedupedFetch(url, { signal: cacheSignal() });
```

### Performance Tracks

React 19.2 adds Scheduler and Components tracks to the Chrome DevTools Performance panel, so you can see priority, render work, and blocking next to browser work. See [03 Performance and React Compiler](../05%20Quality/03%20Performance%20and%20React%20Compiler.md).

### Partial pre-rendering

Pre-render static shell HTML ahead of time, then resume with dynamic content:

```ts
const { prelude, postponed } = await prerender(<App />, { signal: controller.signal });
// later
const stream = await resume(<App />, await getPostponedState(request));
```

Server-side API; relevant when you adopt a framework with SSR.

### Other 19.2 changes

- Suspense boundaries are batched during SSR.
- Node Web Streams support for SSR.
- `eslint-plugin-react-hooks` v6 with compiler-powered rules.
- `useId` prefix changed from `:r:` to `«r»` (still opaque; do not parse it).

## React 19.3

### View Transitions

`<ViewTransition>` animates enter, exit, update, and share transitions using the browser's View Transition API. Animations run only for updates inside a Transition, a Suspense reveal, or a deferred value.

```tsx
import { ViewTransition, startTransition, useState } from "react";

function Panel() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => startTransition(() => setOpen((v) => !v))}>Toggle</button>
      {open ? (
        <ViewTransition>
          <Details />
        </ViewTransition>
      ) : null}
    </>
  );
}
```

`addTransitionType` labels a transition so CSS can choose an animation per navigation direction. Suspense fallbacks, images, and fonts can participate too.

### Fragment Refs

Pass a ref to `<Fragment>` to get a `FragmentInstance` with a small DOM API (`focus()`, `scrollIntoView()`, event listeners, layout measurement) even when the component renders sibling nodes or does not forward a ref.

```tsx
import { Fragment, useRef, type FragmentInstance } from "react";

const fragmentRef = useRef<FragmentInstance>(null);

return (
  <Fragment ref={fragmentRef}>
    <h2>Title</h2>
    <p>Body</p>
  </Fragment>
);
```

Use it when a wrapper `<div>` would break layout. It is not a general replacement for element refs.

> [!note] TypeScript and `@types/react-dom`
> The DOM methods (`focus()`, `scrollIntoView()`, and the rest) are declared by `@types/react-dom`'s module augmentation. If your `tsconfig` restricts `types`, import `react-dom` once or add it to the list so TypeScript sees them.

### `browser()`

`use(browser())` opts a component out of server rendering during hydration. It suspends on the server but not on the client, replacing the `mounted` state / `typeof window` dance for browser-only widgets.

```tsx
import { use } from "react";
import { browser } from "react-dom";

function LocalTime() {
  use(browser());
  return <time>{new Date().toLocaleTimeString()}</time>;
}
```

Prefer a hydration-safe value first; reach for this only when no server-renderable output exists.

### Trusted Types

React now passes `TrustedHTML`, `TrustedScript`, and `TrustedScriptURL` objects through to the DOM instead of coercing them to strings. This lets a strict CSP with `require-trusted-types-for 'script'` work with React. See [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md).

### Context in Server Components

Server Components can import and render a Context object directly from a `'use client'` module, without a wrapper provider component.

```tsx
// user-context.tsx
"use client";
import { createContext } from "react";
export const UserContext = createContext<User | null>(null);

// layout.tsx (Server Component)
import { UserContext } from "./user-context";
return <UserContext value={currentUser}>{children}</UserContext>;
```

## What this means for a Vite SPA

| Feature | Usable in a plain Vite SPA? |
|---|---|
| Actions, `useActionState`, `useOptimistic`, `useFormStatus` | ✅ |
| `use`, `useEffectEvent`, `<Activity>` | ✅ |
| View Transitions, Fragment Refs, `browser()` | ✅ |
| Trusted Types | ✅ with a CSP |
| Server Components, Server Functions, `cacheSignal`, partial pre-rendering | ❌ needs a framework with a server |

## Version policy

- Pin React, React DOM, and TypeScript exactly; upgrade on purpose.
- Keep `react` and `react-dom` on the same version.
- The React Compiler targets React 19 by default; React 17/18 need `target` configured.
- Read the changelog before a minor upgrade; React follows semantic versioning but behaviour can change in minors for bug fixes.
- Check peer dependency ranges before upgrading a framework or query library.

## Verification method

- Package versions read from the npm registry `latest` tags for `react`, `react-dom`, `typescript`, `vite`, `vitest`, `@testing-library/react`, `react-router`, `@tanstack/react-query`, `@vitejs/plugin-react`, and `babel-plugin-react-compiler`.
- Feature behaviour read from the official react.dev release posts and API pages.
- Node LTS confirmed from `nodejs.org/dist/index.json`.
- Every note in this vault ends with its own source list and the same verification date.

## Sources

| Topic | Source |
|---|---|
| Learn React | [react.dev/learn](https://react.dev/learn) |
| API reference | [react.dev/reference/react](https://react.dev/reference/react) |
| Rules of Hooks | [react.dev/reference/rules/rules-of-hooks](https://react.dev/reference/rules/rules-of-hooks) |
| React 19 release | [react.dev/blog/2024/12/05/react-19](https://react.dev/blog/2024/12/05/react-19) |
| React 19.2 | [react.dev/blog/2025/10/01/react-19-2](https://react.dev/blog/2025/10/01/react-19-2) |
| React 19.3 | [react.dev/blog/2026/09/09/react-19-3](https://react.dev/blog/2026/09/09/react-19-3) |
| React Compiler 1.0 | [react.dev/blog/2025/10/07/react-compiler-1](https://react.dev/blog/2025/10/07/react-compiler-1) |
| Version history | [react.dev/versions](https://react.dev/versions) |
| TypeScript with React | [react.dev/learn/typescript](https://react.dev/learn/typescript) |
| Vite | [vite.dev/guide](https://vite.dev/guide/) |
| TypeScript | [typescriptlang.org/docs](https://www.typescriptlang.org/docs/) |
| Node releases | [nodejs.org/en/about/previous-releases](https://nodejs.org/en/about/previous-releases) |
| Vitest | [vitest.dev/guide](https://vitest.dev/guide/) |
| Testing Library | [testing-library.com/docs/react-testing-library/intro](https://testing-library.com/docs/react-testing-library/intro/) |
| React Router | [reactrouter.com](https://reactrouter.com/) |
| TanStack Query | [tanstack.com/query/latest](https://tanstack.com/query/latest/docs/framework/react/overview) |
| Zustand | [zustand.docs.pmnd.rs](https://zustand.docs.pmnd.rs/) |
| MSW | [mswjs.io/docs](https://mswjs.io/docs/) |
| Playwright | [playwright.dev/docs/intro](https://playwright.dev/docs/intro) |
| WCAG 2.2 | [w3.org/WAI/WCAG22/quickref](https://www.w3.org/WAI/WCAG22/quickref/) |
| OWASP Top 10 | [owasp.org/www-project-top-ten](https://owasp.org/www-project-top-ten/) |
| MDN | [developer.mozilla.org](https://developer.mozilla.org/) |
| SOLID | [en.wikipedia.org/wiki/SOLID](https://en.wikipedia.org/wiki/SOLID) |

Verified 2026-12-09.
