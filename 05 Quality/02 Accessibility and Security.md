# Accessibility and Security

Accessibility is a correctness requirement: a UI that cannot be operated by keyboard or a screen reader is broken for real users. Security is the same: React escapes text by default, but the escape hatches are sharp.

## Accessibility: start with HTML

The cheapest accessibility win is semantic markup. A `<button>` is focusable, keyboard-activatable, and announced as a button. A `<div onClick>` is none of those.

```tsx
// ❌ Not a button.
<div className="btn" onClick={save}>Save</div>

// ✅ A button.
<button type="button" onClick={save}>Save</button>
```

| Use | Not |
|---|---|
| `<button>` for actions | `<div onClick>` |
| `<a href>` for navigation | `<a onClick>` without `href` |
| `<label htmlFor>` | Placeholder-only labels |
| `<nav>`, `<main>`, `<header>` | Nested `<div>` soup |
| `<ul>`/`<li>` for lists | `<div>` per row |
| `<dialog>` for modals | Absolutely positioned `<div>` |

## Accessible names

Every interactive element needs an accessible name.

```tsx
// Visible label
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// Icon-only button
<button type="button" aria-label="Close dialog">
  <CloseIcon aria-hidden="true" />
</button>

// Labelled region
<nav aria-label="Main">...</nav>
```

Use `useId` for generated ids so labels and hints stay linked across server and client renders.

```tsx
function PasswordField({ hint }: { hint: string }) {
  const id = useId();
  return (
    <>
      <label htmlFor={`${id}-password`}>Password</label>
      <input
        id={`${id}-password`}
        type="password"
        aria-describedby={`${id}-hint`}
      />
      <p id={`${id}-hint`}>{hint}</p>
    </>
  );
}
```

## Keyboard and focus

- Every action must be reachable with `Tab` and triggerable with `Enter`/`Space`.
- Do not remove focus outlines; style them instead.
- Manage focus when opening/closing dialogs and after route changes.
- Trap focus inside modal dialogs, and return it to the trigger on close.
- Provide a "Skip to content" link.

```tsx
function Dialog({ open, onClose, title, children }: {
  open: boolean;
  onClose: () => void;
  title: string;
  children: React.ReactNode;
}) {
  const ref = useRef<HTMLDialogElement>(null);

  useEffect(() => {
    const dialog = ref.current;
    if (!dialog) return;
    if (open && !dialog.open) dialog.showModal();
    if (!open && dialog.open) dialog.close();
  }, [open]);

  return (
    <dialog ref={ref} onClose={onClose} aria-labelledby="dialog-title">
      <h2 id="dialog-title">{title}</h2>
      {children}
      <button type="button" onClick={onClose}>Close</button>
    </dialog>
  );
}
```

`<dialog>` gives you focus management and the backdrop for free.

## Live regions

Announce asynchronous changes that the user cannot see.

```tsx
<p role="status" aria-live="polite">{isPending ? "Saving…" : "Saved"}</p>
<p role="alert">{error}</p>
```

Use `polite` for status and `assertive` (via `alert`) only for errors that need immediate attention.

## Motion and colour

- Respect `prefers-reduced-motion`.
- Do not use colour alone to convey state; add text or an icon.
- Meet WCAG AA contrast: 4.5:1 for normal text, 3:1 for large text and UI components.
- Ensure focus indicators have sufficient contrast.

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

## Tooling

| Tool | Checks |
|---|---|
| `jsx-a11y` lint plugin (oxlint or ESLint) | Missing labels, invalid ARIA, click handlers on non-interactive elements |
| `@axe-core/playwright` | Automated WCAG checks in a real browser |
| Browser accessibility tree | The truth for names and roles |
| Keyboard-only pass | The truth for operability |

```ts
// e2e/a11y.spec.ts
import AxeBuilder from "@axe-core/playwright";
import { expect, test } from "@playwright/test";

test("tasks page has no detectable a11y violations", async ({ page }) => {
  await page.goto("/tasks");
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```

Automated tools catch roughly a third of issues. Do a keyboard pass and a screen-reader spot check.

## Security: React's default is safe

React escapes text inserted with `{}`. This is safe:

```tsx
<p>{userInput}</p>
```

These are not:

```tsx
// ❌ Raw HTML: XSS if userInput is untrusted.
<div dangerouslySetInnerHTML={{ __html: userInput }} />

// ❌ javascript: URLs.
<a href={userProvidedUrl}>Open</a>
```

### Sanitize raw HTML

Only use `dangerouslySetInnerHTML` when the HTML comes from a trusted renderer or a sanitizer.

```tsx
import DOMPurify from "dompurify";

function Article({ html }: { html: string }) {
  const clean = DOMPurify.sanitize(html, { USE_PROFILES: { html: true } });
  return <article dangerouslySetInnerHTML={{ __html: clean }} />;
}
```

Sanitize on the server too. Never trust the client.

### Validate URLs

```tsx
function safeHref(value: string): string | undefined {
  try {
    const url = new URL(value, window.location.origin);
    return url.protocol === "https:" || url.protocol === "http:" ? url.href : undefined;
  } catch {
    return undefined;
  }
}
```

### Tokens and secrets

| Item | Safe place |
|---|---|
| Session token | `HttpOnly`, `Secure`, `SameSite` cookie |
| Access token in a SPA | Short-lived, in memory; refresh via cookie |
| `VITE_*` variables | **Public** — they ship in the bundle |
| Server secrets | Server environment only |

Do not put API keys in `VITE_` variables and assume they are hidden.

The full pattern — short-lived access token in memory, refresh token in an `HttpOnly; Secure; SameSite` cookie, plus the CSRF and CORS rules — is built step by step in [05 JWT Authentication and Sessions](../06%20Guides/05%20JWT%20Authentication%20and%20Sessions.md).

### Content Security Policy and Trusted Types

A strict CSP limits the damage of an injection. React 19.3 passes Trusted Types objects through to the DOM instead of coercing them to strings, so a policy with `require-trusted-types-for 'script'` can work.

```http
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  object-src 'none';
  base-uri 'self';
  require-trusted-types-for 'script';
```

Start with `Content-Security-Policy-Report-Only` and fix violations before enforcing.

### Dependencies and input

- Run `npm audit` and keep lockfiles committed.
- Review new dependencies; prefer maintained packages with few transitive deps.
- Validate every input at the trust boundary with a schema (Zod) on the client **and** server.
- Treat API responses as `unknown` until validated.
- Use CSRF protection for cookie-authenticated mutations.
- Never log tokens, passwords, or personal data.

```tsx
const response = await fetch("/api/tasks", { method: "POST", body: JSON.stringify(input) });
const json: unknown = await response.json();
const tasks = taskListSchema.parse(json); // throws on malformed data
```

### Threat checklist

- [ ] No untrusted HTML reaches `dangerouslySetInnerHTML`.
- [ ] URLs are validated against an allowlist of protocols.
- [ ] Auth tokens are not in `localStorage`.
- [ ] `VITE_` variables contain no secrets.
- [ ] Inputs are validated on the server.
- [ ] CSP is at least in report-only mode.
- [ ] `npm audit` is clean or triaged.
- [ ] Error messages do not leak stack traces or personal data.

## Exercise

1. Enable the `jsx-a11y` rules in your linter (oxlint plugin or `eslint-plugin-jsx-a11y`) and fix every warning in one feature.
2. Navigate the feature with the keyboard only; fix the first three problems.
3. Add an axe check to a Playwright test.
4. Find every `dangerouslySetInnerHTML` and `href={...}` in the app; sanitize or validate them.
5. Run `npm audit` and document the decisions for each finding.

## Sources

- [react.dev · Common components (accessibility)](https://react.dev/reference/react-dom/components/common#accessibility)
- [W3C · WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [MDN · ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
- [eslint-plugin-jsx-a11y](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y)
- [axe-core · Playwright](https://github.com/dequelabs/axe-core-npm/tree/develop/packages/playwright)
- [OWASP · Top Ten](https://owasp.org/www-project-top-ten/)
- [OWASP · XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [react.dev · React 19.3 · Trusted Types](https://react.dev/blog/2026/09/09/react-19-3#trusted-types-support)
- [DOMPurify](https://github.com/cure53/DOMPurify)

Verified 2026-12-09.
