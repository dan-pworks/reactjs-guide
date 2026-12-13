# What React Solves

React is a **JavaScript library for building user interfaces from components**. It is not a full framework: routing, data fetching, and build tooling come from other packages. Its core job is to keep the UI in sync with state without you writing manual DOM updates.

## The problem React removes

Without React, you mutate the DOM by hand and must remember every place that depends on a value:

```js
// Vanilla: every state change needs a matching DOM update.
let count = 0;
const label = document.querySelector("#count");

document.querySelector("#increment").addEventListener("click", () => {
  count += 1;
  label.textContent = String(count); // easy to forget, easy to desync
});
```

As the UI grows, the number of "remember to update X when Y changes" rules grows faster than the UI. React replaces those rules with one:

```text
UI = f(state)
```

You describe what the UI should look like for a given state, and React figures out the DOM operations.

```tsx
import { useState } from "react";

export function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount((c) => c + 1)}>
      Count: {count}
    </button>
  );
}
```

## The four ideas that matter

| Idea | Meaning | Consequence |
|---|---|---|
| **Declarative** | You return JSX for the current state; React updates the DOM | You stop writing "show/hide/update" sequences |
| **Component-based** | UI is a tree of functions with typed props | Reuse, test, and reason locally |
| **One-way data flow** | Props go down, events go up | Data flow is traceable |
| **Reconciliation** | React diffs the new tree against the previous one | You can re-render freely; React applies the minimum changes |

Reconciliation is why list `key` props matter and why mutating state in place breaks updates. See [02 State Structure, Lists, Keys, and Conditional Rendering](../02%20Core%20Concepts/02%20State%20Structure%2C%20Lists%2C%20Keys%2C%20and%20Conditional%20Rendering.md).

## Rendering strategies you will hear about

| Strategy | Where HTML is produced | First paint | Typical tool |
|---|---|---|---|
| **CSR** (client-side rendering) | Browser, after JS loads | Slower | Vite SPA |
| **SSR** (server-side rendering) | Server, per request, then hydrates | Fast | Next.js, React Router |
| **SSG** (static site generation) | Build time | Fastest | Next.js static export, Astro |
| **RSC** (React Server Components) | Server, streamed; no client JS for server components | Fast | Next.js App Router |

For learning React itself, a Vite SPA is the least magical option. Production framework choices are covered in [03 Routing, Error Boundaries, Suspense, and Folder Structure](../04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md).

## Thinking in React

React's official method for turning a design into components:

1. **Break the UI into a component hierarchy.** Draw boxes around each responsibility.
2. **Build a static version.** Render from props; no state yet.
3. **Find the minimal but complete representation of UI state.** Ask: does it change over time? Is it passed from a parent? Can it be computed? If not state, it is not state.
4. **Identify where state should live.** Find the closest common parent of every component that needs it.
5. **Add inverse data flow.** Pass setters or callbacks down so children can request changes.

Worked example: a searchable product table has `filterText`, `inStockOnly`, and a product list. The list is data, not state. The two filters are state and live in the table, because both the search bar and the rows need them.

## When React is a good fit

- The UI has meaningful, frequently changing state.
- The same patterns repeat and should become components.
- You need a large ecosystem and hiring pool.
- You want to share code across web and native (via React Native).

## When it is not

- A static page with no interactivity: plain HTML/CSS is smaller and faster.
- A tiny widget where a few lines of DOM code suffice.
- You need the smallest possible bundle and no build step.
- The team cannot commit to the JavaScript/TypeScript toolchain.

## Exercise

Take a settings page with a profile form, a theme toggle, and a notifications list. Draw the component tree and mark each piece of state as **local**, **lifted**, or **not state**. Compare with [01 State and One-Way Data Flow](../02%20Core%20Concepts/01%20State%20and%20One-Way%20Data%20Flow.md).

## Sources

- [react.dev · Learn](https://react.dev/learn)
- [react.dev · Thinking in React](https://react.dev/learn/thinking-in-react)
- [react.dev · Creating a React App](https://react.dev/learn/creating-a-react-app)
- [react.dev · Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)
- [MDN · DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)

Verified 2026-12-09.
