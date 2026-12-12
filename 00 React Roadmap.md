# React for Software Engineers — Roadmap

A guided path from "I know JavaScript and TypeScript" to "I can design, build, test, and ship a typed React application". Every note in this vault is written for working software engineers, uses TypeScript as the default language, and links its claims to official documentation.

> [!tip] How to use this vault
> Read the phases in order the first time. Afterwards, use the tables as an index: the [hooks map](#hooks-map) and the [decision tables](#choose-the-right-tool) are the two pages you will come back to most.
>
> Every note follows the same shape: mental model → rules → typed example → pitfalls → exercise → sources. Code examples are inline and complete enough to copy; imports are omitted when they are not the point of the example. Commands are given for macOS/Linux shells and Windows PowerShell.

## Who this is for

| Prerequisite | You should be able to… | Refresh with |
|---|---|---|
| HTML & CSS | Build a semantic page, use forms, flexbox/grid | [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML), [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) |
| Modern JavaScript | Use `let`/`const`, modules, arrow functions, destructuring, promises, `async`/`await` | [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) |
| TypeScript | Annotate functions, use unions, generics, and `interface`/`type` | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) |
| Tooling | Run commands in a terminal, use Git, edit JSON | [Git basics](https://git-scm.com/book/en/v2) |

Estimated effort: **10–13 weeks at 8–10 hours per week**. The capstone is where the time goes; the notes are short on purpose.

## Version baseline

Versions verified against the npm registry and official documentation on **2026-12-09**. Pin these in `package.json` and upgrade deliberately.

| Tool | Version | Why it matters | Source |
|---|---|---|---|
| React / React DOM | 19.3.1 | Hooks, Actions, `use()`, Compiler support, View Transitions | [react.dev](https://react.dev/) |
| TypeScript | 7.0.2 | Strict typing, JSX support, better inference | [typescriptlang.org](https://www.typescriptlang.org/) |
| Vite | 8.4.2 | Dev server and build tool used for learning projects | [vite.dev](https://vite.dev/guide/) |
| `@vitejs/plugin-react` | 6.3.1 | Fast Refresh and JSX transform | [Vite React plugin](https://vite.dev/plugins/#vitejs-plugin-react) |
| Node.js | 26.x LTS (Lithium) | Runtime for Vite, tests, and tooling | [Node releases](https://nodejs.org/en/about/previous-releases) |
| Vitest | 5.1.2 | Unit and component tests | [vitest.dev](https://vitest.dev/guide/) |
| Testing Library React | 16.3.3 | User-centric component tests | [testing-library.com](https://testing-library.com/docs/react-testing-library/intro/) |
| React Router | 8.5.3 | Client routing and framework mode | [reactrouter.com](https://reactrouter.com/) |
| TanStack Query | 5.108.7 | Server-state caching and mutations | [tanstack.com/query](https://tanstack.com/query/latest/docs/framework/react/overview) |
| React Compiler | 1.0.0 | Automatic memoization at build time | [react.dev/compiler](https://react.dev/learn/react-compiler) |

> [!warning] Do not start with Create React App
> CRA is officially sunset. React's own docs recommend a framework (Next.js, React Router, Expo) or a build tool such as Vite. This vault uses **Vite** for learning because it exposes the mechanics with minimal magic; production framework choices are covered in [[03 Routing, Error Boundaries, Suspense, and Folder Structure]].

## Roadmap

```mermaid
flowchart LR
  P0["0 · Prerequisites"] --> P1["1 · Foundations"]
  P1 --> P2["2 · Core concepts"]
  P2 --> P3["3 · Hooks"]
  P3 --> P4["4 · Architecture"]
  P4 --> P5["5 · Quality"]
  P5 --> P6["6 · Capstone"]
  P3 -.-> G["Executable guides"]
  P4 -.-> G
  G -.-> P6
```

## Phases

| Phase | Outcome: you can… | Notes | Time |
|---|---|---|---|
| 0 · Prerequisites | Read and write typed JavaScript confidently | External links above | 1–2 weeks |
| 1 · Foundations | Scaffold a typed app, write JSX, type props, think in components | [[01 What React Solves]], [[02 Setup and Toolchain]], [[03 JSX, Components, and Props]], [[04 TypeScript with React]] | 1 week |
| 2 · Core concepts | Manage state, render lists, handle forms, use refs and context | [[01 State and One-Way Data Flow]], [[02 State Structure, Lists, Keys, and Conditional Rendering]], [[03 Events and Forms]], [[04 Refs, Context, and Composition]] | 2 weeks |
| 3 · Hooks | Choose the right hook, explain its trade-offs, write custom hooks | [[00 Hooks Overview and Rules]], [[01 State and Context Hooks]], [[02 Ref Hooks]], [[03 Effect Hooks]], [[04 Performance Hooks]], [[05 Action Hooks]], [[06 Advanced Hooks]], [[07 Custom Hooks]] | 2–3 weeks |
| 4 · Architecture | Apply SOLID pragmatically, separate server and client state, structure a feature | [[01 SOLID in React]], [[02 State Management and Data Fetching]], [[03 Routing, Error Boundaries, Suspense, and Folder Structure]] | 2 weeks |
| 5 · Quality | Test behaviour, meet accessibility basics, measure performance, avoid XSS | [[01 Testing]], [[02 Accessibility and Security]], [[03 Performance and React Compiler]] | 1–2 weeks |
| 6 · Capstone | Ship a typed, tested, accessible feature-complete app | [[01 TaskFlow Capstone]] | 2–3 weeks |

Executable guides can be used alongside any phase: [[01 Build a Typed App from Scratch]], [[02 Build a Feature End to End]], [[05 JWT Authentication and Sessions]], [[03 Debugging Playbook]], [[04 Cross-Platform Command Reference]].

## The React mental model

### 1. Components are functions that return UI

A component is a plain function. It receives **props** (read-only inputs) and returns **JSX** (a description of UI). React calls it; you do not.

```tsx
type GreetingProps = { name: string };

export function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}
```

Components must be **pure during render**: same props and state → same JSX, no side effects. That rule is what makes React's optimizations (and the Compiler) safe.

### 2. Render → commit → paint

```mermaid
flowchart LR
  A["Trigger<br/>mount or state change"] --> B["Render<br/>call components"]
  B --> C["Reconcile<br/>diff the new tree"]
  C --> D["Commit<br/>update the DOM"]
  D --> E["Paint<br/>browser draws"]
  D --> F["Effects<br/>run after paint"]
  D --> L["Layout effects<br/>before paint"]
```

- **Render** must be pure and can be interrupted.
- **Commit** is where React mutates the DOM.
- **`useLayoutEffect`** runs after commit but before paint; **`useEffect`** runs after paint.

See [[01 State and One-Way Data Flow]] and [[03 Effect Hooks]].

### 3. Data flows down, events flow up

```mermaid
flowchart TD
  S["State lives in a common parent"] -->|props down| C1["Child A"]
  S -->|props down| C2["Child B"]
  C1 -->|event up| S
  C2 -->|event up| S
```

When two components need the same data, move the state to their closest common parent ("lifting state"). When the distance becomes large and the data changes rarely, use context. See [[04 Refs, Context, and Composition]].

### 4. State is a snapshot

Calling a setter does not mutate the variable in the current render. It schedules a new render with a new value. Three `setCount(count + 1)` calls in one handler still add one, because each reads the same snapshot.

```tsx
setCount(count + 1); // reads 0, queues 1
setCount(count + 1); // also reads 0, replaces the queued value with 1
setCount((c) => c + 1); // receives 1, queues 2
```

### 5. Refs escape the render loop

A ref is a mutable box that survives renders and does **not** trigger one when changed. Use it for DOM nodes, timers, and values the UI does not display. Never read or write `ref.current` during render.

### 6. Effects synchronize with the outside world

Effects are for external systems: network connections, browser APIs, subscriptions, third-party widgets. They are **not** for deriving state, transforming props, or handling user events. If no external system is involved, you probably do not need an effect.

## Hooks map

React 19.3 ships the hooks below. Each has a dedicated section in the linked note.

| Category | Hooks | Use for | Note |
|---|---|---|---|
| State | `useState`, `useReducer`, `useOptimistic` | Component memory, complex transitions, optimistic UI | [[01 State and Context Hooks]], [[05 Action Hooks]] |
| Context | `useContext` | Reading shared data without prop drilling | [[01 State and Context Hooks]] |
| Ref | `useRef`, `useImperativeHandle` | DOM nodes, timers, imperative handles | [[02 Ref Hooks]] |
| Effect | `useEffect`, `useLayoutEffect`, `useInsertionEffect`, `useEffectEvent` | External systems, measurement, CSS injection, non-reactive effect logic | [[03 Effect Hooks]] |
| Performance | `useMemo`, `useCallback`, `useTransition`, `useDeferredValue` | Caching, stable references, non-blocking updates | [[04 Performance Hooks]] |
| Actions | `useActionState`, `useFormStatus` | Form submission state, pending UI | [[05 Action Hooks]] |
| Other | `useId`, `useSyncExternalStore`, `useDebugValue` | Accessible IDs, external stores, DevTools labels | [[06 Advanced Hooks]] |
| API (not a hook) | `use` | Reading promises and context, conditionally | [[06 Advanced Hooks]] |
| Custom | your own `use*` functions | Reusing stateful logic | [[07 Custom Hooks]] |

Full signatures and pitfalls: [[01 Hooks Cheatsheet]].

## Choose the right tool

### State vs ref

| Question | `useState` / `useReducer` | `useRef` |
|---|---|---|
| Is the value rendered? | Yes | No |
| Should changing it re-render? | Yes | No |
| Must it survive renders? | Yes | Yes |
| Can you read/write it during render? | Only compute from props/state | No, except initialization |
| Typical use | Form input, filters, counters | DOM node, timer ID, previous value |

### Event handler vs effect

| The code should run because… | Event handler | Effect |
|---|---|---|
| The user clicked, typed, or submitted | ✅ | ❌ |
| The component appeared or a prop changed | ❌ | ✅ |
| An external system needs syncing | ❌ | ✅ |
| A value can be computed from props/state | Compute during render | ❌ |

### Props vs context

| Situation | Prefer props | Prefer context |
|---|---|---|
| 1–2 component levels | ✅ | Overkill |
| Many levels, value changes rarely | Maybe | ✅ |
| Value changes on every keystroke | ✅ | ⚠️ Re-renders every consumer |
| Different subtrees need different values | ✅ | ✅ (nested providers) |

### Manual memoization vs React Compiler

| Situation | `useMemo` / `useCallback` | Compiler |
|---|---|---|
| Compiler enabled and code follows the Rules of React | Rarely needed | ✅ Automatic |
| Compiler not enabled | Measure, then memoize hot paths | ❌ |
| You need referential stability for an effect or memo child | ✅ | ✅ (compiler still helps) |
| Expensive calculation runs on every keystroke | ✅ with measurement | ✅ |

Do not memoize by default. Measure with React DevTools Profiler first. See [[03 Performance and React Compiler]].

### Where should state live?

| Kind of state | Tool | Example |
|---|---|---|
| Local UI | `useState` | Open/closed panel, input draft |
| Complex local transitions | `useReducer` | Multi-step wizard, editor |
| Shareable UI state | URL search params | Filters, tabs, pagination |
| Server data | TanStack Query (or framework loader) | Lists, details, mutations |
| Low-frequency global client state | Context | Theme, current user, locale |
| High-frequency global client state | Zustand / Redux Toolkit | Collaborative editor, large app |
| Form submission | `useActionState` or form library | Create/update forms |

> [!note] The user is not the token
> The session **user object** can live in context. The credential that proves it must not. Keep a short-lived access token in memory and the refresh token in an `HttpOnly` cookie — see [[05 JWT Authentication and Sessions]].

## Architecture in one screen

SOLID is object-oriented vocabulary; in React it translates to components, hooks, and modules. Use it as a lens, not a law.

| Principle | React translation | Smell it fixes |
|---|---|---|
| **S**ingle Responsibility | One component or hook = one reason to change | 300-line component that fetches, formats, and renders |
| **O**pen/Closed | Extend through composition and slots, not boolean flags | `Button` with `isPrimary`, `isDanger`, `isGhost`, `isSmall` |
| **L**iskov Substitution | Variants honour the same prop contract | A "button" variant that silently ignores `onClick` |
| **I**nterface Segregation | Small, purpose-built prop and context types | Passing a whole `User` when only `name` is needed |
| **D**ependency Inversion | Inject data/services; components do not import `fetch` | Component hard-wired to an API endpoint |

Full treatment with before/after code: [[01 SOLID in React]].

Feature-first folder shape:

```text
src/
├── app/                 # providers, router, layout
├── features/
│   └── tasks/
│       ├── api/         # requests + mappers
│       ├── components/  # feature UI
│       ├── hooks/       # feature hooks
│       ├── model/       # types + schemas
│       └── index.ts     # public surface
├── shared/
│   ├── ui/              # design-system primitives
│   ├── lib/             # framework-agnostic helpers
│   └── hooks/           # generic hooks
└── main.tsx
```

## Quality gates

Before calling a feature done:

- [ ] `npx tsc -b` passes with `strict` enabled (the Vite template uses project references).
- [ ] The linter passes, including hooks and accessibility rules.
- [ ] The feature has at least one behaviour test through the UI (not implementation details).
- [ ] Loading, empty, error, and success states all render.
- [ ] Keyboard navigation and screen-reader names work.
- [ ] No secret is exposed through a `VITE_` variable.
- [ ] No long-lived token is stored in `localStorage` or `sessionStorage` — see [[05 JWT Authentication and Sessions]].
- [ ] The production build succeeds and the bundle is inspected.
- [ ] You measured before optimizing.

## Capstone

Build **TaskFlow**: a typed task board with CRUD, filters, optimistic status toggles, routing, tests, and accessibility checks. The brief, milestones, and rubric are in [[01 TaskFlow Capstone]].

## Progress

- [ ] Phase 1 · Foundations
- [ ] Phase 2 · Core concepts
- [ ] Phase 3 · Hooks
- [ ] Phase 4 · Architecture
- [ ] Phase 5 · Quality
- [ ] Phase 6 · Capstone

## Sources

All links and version claims are collected in [[03 React 19 Features and Sources]]. Primary source for this page: [react.dev Learn](https://react.dev/learn) and [react.dev Reference](https://react.dev/reference/react). Verified 2026-12-09.
