# JWT Authentication and Sessions

This is the third worked example in the vault, after [01 Build a Typed App from Scratch](01%20Build%20a%20Typed%20App%20from%20Scratch.md) and [02 Build a Feature End to End](02%20Build%20a%20Feature%20End%20to%20End.md). The first two build the app and its data layer; this one adds the piece every real app eventually needs — **a user session** — without turning one stolen token into a week of impersonation.

The source video, [Stop Storing JWTs in localStorage](https://www.youtube.com/watch?v=7Nn7q5G11jk) by Time To Program, tells a small, believable story: a token saved with `localStorage.setItem` is read by one line of injected JavaScript and sent to an attacker's server. The fix is not "hide the token better". It is to put the durable credential where JavaScript cannot read it, keep the short-lived one in memory, and then handle the two problems that remain — CSRF and CORS misconfiguration — explicitly.

> [!warning] The one-line default is the bug
> `localStorage.setItem("token", jwt)` survives refreshes and works in every tutorial. It is also readable by every script on the page: your components, every npm package in the bundle, analytics, chat widgets, and any tag added later. There is no permission prompt. From the browser's point of view, that script belongs to your site.

## The trade in one picture

```mermaid
flowchart TD
  T["Where does the credential live?"] --> LS["localStorage / sessionStorage"]
  T --> MEM["Memory: React state or context"]
  T --> CK["HttpOnly cookie"]
  LS --> X1["Any script reads it<br/>XSS steals a long-lived token"]
  MEM --> M1["Gone on reload<br/>needs a silent refresh"]
  CK --> C1["JavaScript cannot read it<br/>XSS cannot steal it"]
  C1 --> C2["Browser sends it automatically<br/>CSRF can borrow it"]
  C2 --> C3["SameSite=Lax / Strict"]
```

That is the whole trade. Cookies buy protection from theft and pay for it with exposure to forgery; `SameSite` takes the forgery back. Memory has neither problem but forgets on every reload, so it needs a cookie to restore the session.

## The three attacks

| Attack | What it does | Where it lands | Primary defense |
|---|---|---|---|
| **XSS** | Runs attacker JavaScript inside your origin, with your origin's permissions | Anything that renders untrusted HTML, runs a compromised dependency, or injects a script | React escaping, sanitize HTML, CSP, Trusted Types, dependency hygiene |
| **CSRF** | Another site makes the browser send your cookie to your API | Cookie-authenticated state changes | `SameSite=Lax`/`Strict`; CSRF token or `Origin` check when `None` |
| **CORS** | Browser rule about which origins may **read** cross-origin responses — not an authorization check | Cross-origin calls to your API | Exact origin allowlist, `credentials: true`, never `*` with credentials |

The distinction matters because the three are constantly confused:

- **XSS steals.** If the credential is in `localStorage`, one line exfiltrates it.
- **CSRF borrows.** With a cookie, the attacker never sees the value; they trick the browser into sending it.
- **CORS is not a defense against either.** A cross-site form POST is *sent* whether or not CORS would let the attacker read the response. CORS protects reads, not writes; use `SameSite` or a CSRF token for writes.

The video's key sentence: with `localStorage`, CSRF does not apply because the token is not sent automatically, but XSS steals it. With cookies, XSS cannot steal it, but CSRF can borrow it. `SameSite` is how you get the cookie's safety without the forgery.

## Session storage options

| Store | XSS can read it? | Sent automatically? | Survives reload? | Verdict |
|---|---|---|---|---|
| `localStorage` | Yes, one line | No (you add the header) | Yes | Avoid for long-lived tokens |
| `sessionStorage` | Yes, one line | No | Yes, until the tab closes | Same risk, shorter life |
| Memory (state/context) | Only while the tab is open | No | No | Good for a short-lived access token |
| `HttpOnly` cookie | No | Yes, to its path | Yes | Good for the refresh token, with `SameSite` |

React state and context are memory. A `useRef` is memory. A module-level variable is memory. None of them survive `F5`, which is why the refresh flow exists.

## The three cookie flags

| Flag | Set it to | Stops |
|---|---|---|
| `HttpOnly` | `true` | JavaScript reading the cookie — theft through XSS |
| `Secure` | `true` in production | Sending the cookie over plain HTTP — snooping |
| `SameSite` | `Lax` (default choice) | Cross-site sending — CSRF |

`SameSite` values:

| Value | Same-site request | Top-level cross-site navigation | Cross-site `fetch`/form/iframe |
|---|---|---|---|
| `Strict` | Sent | Not sent | Not sent |
| `Lax` | Sent | Sent on safe methods such as `GET` | Not sent |
| `None` | Sent | Sent | Sent (requires `Secure`) |

Modern browsers treat a cookie with no `SameSite` as `Lax`, but do not rely on that default: set it explicitly and test the browsers you support.

> [!note] `HttpOnly` stops theft, not use
> If attacker code is already running in the tab, it can still call your API, and the browser will attach the cookie. The attacker can act as the user until the tab closes. That is a far smaller blast radius than a token usable anywhere for seven days, but it is why **preventing XSS is the real defense**. Storage choice limits the damage; it does not remove the need for sanitization, a CSP, and updated dependencies.

## Recommended architecture: two tokens

```mermaid
sequenceDiagram
  participant B as Browser (React)
  participant A as API (Express)
  B->>A: POST /auth/login { email, password }
  A-->>B: Set-Cookie refresh (HttpOnly, Secure, SameSite=Lax, Path=/auth)<br/>+ accessToken, user
  Note over B: Access token lives in memory (context), refresh token is invisible to JS
  B->>A: GET /tasks with Authorization Bearer access
  A-->>B: 401 Unauthorized (access expired)
  B->>A: POST /auth/refresh (refresh cookie attached)
  A-->>B: Set-Cookie rotated refresh + accessToken, user
  B->>A: retry GET /tasks with the new access token
  A-->>B: 200 OK
```

| Token | Lifetime | Lives in | Sent how | Why |
|---|---|---|---|---|
| **Access** | Short, e.g. 15 minutes | Memory (`AuthProvider` state) | `Authorization: Bearer` header | Not automatic, so CSRF cannot use it; stolen copies expire fast |
| **Refresh** | Long, e.g. 7 days | `HttpOnly; Secure; SameSite=Lax` cookie, `Path=/auth` | Browser, automatically | Unreadable by JavaScript; path-scoped to the refresh/logout endpoints |

Server rules that make this work:

- **Rotate on every refresh.** Issue a new refresh token each time and invalidate the old one.
- **Store a hash, not the token.** Keep refresh tokens hashed in the database, the way you store passwords.
- **Detect reuse.** If an already-used refresh token appears again, assume it was copied: revoke every session for that user.
- **Make logout real.** Delete the refresh token server-side and clear the cookie. A stolen refresh token is rejected immediately; a stolen access token expires within minutes, not seven days.

The access token is never persisted, so a page reload loses it. On startup the app calls `/auth/refresh`; the browser attaches the cookie and the session comes back without a password. That is the trick that makes in-memory storage practical.

> [!tip] One refresh in flight
> A dashboard can fire five requests at once; all five can return `401`. If each one refreshes, you get five rotations racing each other and some requests fail. Share one promise: the first `401` starts the refresh, the other four await the same result, then all retry. The `AuthProvider` below does exactly that with `refreshRef`.

## Build the React layer

The files are feature-first, matching [03 Routing, Error Boundaries, Suspense, and Folder Structure](../04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md): `features/auth/` owns the types, the API calls, the provider, and the guard.

```text
src/features/auth/
├── types.ts          # User, Session
├── api.ts            # login, refresh, logout
├── AuthProvider.tsx  # memory access token + single-flight refresh
├── RequireAuth.tsx   # route guard
└── LoginPage.tsx     # accessible form
```

### 1. Types and API calls

Responses cross a trust boundary, so validate them with a schema, as in [02 Build a Feature End to End](02%20Build%20a%20Feature%20End%20to%20End.md).

```ts
// src/features/auth/types.ts
export type User = {
  id: string;
  name: string;
  email: string;
};

export type Session = {
  accessToken: string;
  user: User;
};
```

```ts
// src/features/auth/api.ts
import { z } from "zod";
import type { Session } from "./types";

const API_URL = import.meta.env.VITE_API_URL ?? "/api";

const sessionSchema: z.ZodType<Session> = z.object({
  accessToken: z.string().min(1),
  user: z.object({
    id: z.string(),
    name: z.string(),
    email: z.string(),
  }),
});

async function readSession(response: Response): Promise<Session> {
  if (!response.ok) throw new Error(`Request failed: ${response.status}`);
  return sessionSchema.parse(await response.json());
}

export async function login(email: string, password: string): Promise<Session> {
  return readSession(
    await fetch(`${API_URL}/auth/login`, {
      method: "POST",
      credentials: "include",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ email, password }),
    }),
  );
}

export async function refresh(): Promise<Session> {
  return readSession(
    await fetch(`${API_URL}/auth/refresh`, {
      method: "POST",
      credentials: "include",
    }),
  );
}

export async function logout(): Promise<void> {
  await fetch(`${API_URL}/auth/logout`, {
    method: "POST",
    credentials: "include",
  });
}
```

`credentials: "include"` is what tells the browser to send and accept cookies on a cross-origin call. Without it the refresh cookie is silently dropped and every reload looks logged out. It also requires the server to answer with an exact origin and `Access-Control-Allow-Credentials: true`; see [CORS and deployment](#cors-and-deployment).

### 2. The auth provider

The access token lives in state, never in storage. A ref mirrors it so the fetch wrapper always reads the current value. A second ref holds the in-flight refresh promise so concurrent `401`s share one rotation.

```tsx
// src/features/auth/AuthProvider.tsx
import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useRef,
  useState,
  type ReactNode,
} from "react";
import { login as apiLogin, logout as apiLogout, refresh as apiRefresh } from "./api";
import type { User } from "./types";

type AuthStatus = "loading" | "authenticated" | "anonymous";

type AuthContextValue = {
  user: User | null;
  status: AuthStatus;
  login: (email: string, password: string) => Promise<void>;
  logout: () => Promise<void>;
  authFetch: (input: RequestInfo | URL, init?: RequestInit) => Promise<Response>;
};

const AuthContext = createContext<AuthContextValue | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [status, setStatus] = useState<AuthStatus>("loading");
  const tokenRef = useRef<string | null>(null);
  const refreshRef = useRef<Promise<string> | null>(null);

  const refresh = useCallback((): Promise<string> => {
    refreshRef.current ??= apiRefresh()
      .then((session) => {
        tokenRef.current = session.accessToken;
        setUser(session.user);
        setStatus("authenticated");
        return session.accessToken;
      })
      .catch((error: unknown) => {
        tokenRef.current = null;
        setUser(null);
        setStatus("anonymous");
        throw error;
      })
      .finally(() => {
        refreshRef.current = null;
      });
    return refreshRef.current;
  }, []);

  // Restore the session once on startup; the refresh cookie does the work.
  useEffect(() => {
    void refresh().catch(() => {
      // No refresh cookie: the user stays anonymous.
    });
  }, [refresh]);

  const login = useCallback(async (email: string, password: string) => {
    const session = await apiLogin(email, password);
    tokenRef.current = session.accessToken;
    setUser(session.user);
    setStatus("authenticated");
  }, []);

  const logout = useCallback(async () => {
    try {
      await apiLogout();
    } finally {
      tokenRef.current = null;
      setUser(null);
      setStatus("anonymous");
    }
  }, []);

  const authFetch = useCallback(
    async (input: RequestInfo | URL, init: RequestInit = {}) => {
      const send = (token: string | null) => {
        const headers = new Headers(init.headers);
        if (token) headers.set("Authorization", `Bearer ${token}`);
        return fetch(input, { ...init, headers, credentials: "include" });
      };

      let response = await send(tokenRef.current);
      if (response.status !== 401) return response;

      const token = await refresh();
      response = await send(token);
      return response;
    },
    [refresh],
  );

  const value = useMemo<AuthContextValue>(
    () => ({ user, status, login, logout, authFetch }),
    [user, status, login, logout, authFetch],
  );

  return <AuthContext value={value}>{children}</AuthContext>;
}

export function useAuth(): AuthContextValue {
  const context = useContext(AuthContext);
  if (!context) throw new Error("useAuth must be used inside AuthProvider");
  return context;
}
```

Points worth pausing on:

- `authFetch` retries exactly once. If the refresh or the retry fails, the caller gets the failure and the app sends the user to login.
- Reusing `init` for the retry is safe for string bodies (JSON). A one-shot `ReadableStream` body cannot be replayed; build the body again if you use one.
- The provider is the only place that writes the token ref. Components consume `authFetch`, never the raw token.
- In development, `StrictMode` invokes effects twice. The single-flight ref collapses the two concurrent bootstrap refreshes; keep the startup refresh in one place.

### 3. Route guard and login page

React Router v8 is covered in [03 Routing, Error Boundaries, Suspense, and Folder Structure](../04%20Architecture/03%20Routing%2C%20Error%20Boundaries%2C%20Suspense%2C%20and%20Folder%20Structure.md). A layout route keeps the guard in one place.

```tsx
// src/features/auth/RequireAuth.tsx
import { Navigate, Outlet, useLocation } from "react-router";
import { useAuth } from "./AuthProvider";

export function RequireAuth() {
  const { status } = useAuth();
  const location = useLocation();

  if (status === "loading") {
    return <p role="status">Checking your session…</p>;
  }
  if (status === "anonymous") {
    return <Navigate to="/login" state={{ from: location }} replace />;
  }
  return <Outlet />;
}
```

```tsx
// src/features/auth/LoginPage.tsx
import { useId, useState, type FormEvent } from "react";
import { Navigate, useLocation } from "react-router";
import { useAuth } from "./AuthProvider";

export function LoginPage() {
  const { login, status } = useAuth();
  const location = useLocation();
  const emailId = useId();
  const passwordId = useId();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [pending, setPending] = useState(false);

  const from =
    (location.state as { from?: { pathname?: string } } | null)?.from?.pathname ?? "/";

  if (status === "authenticated") return <Navigate to={from} replace />;

  async function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    setPending(true);
    setError(null);
    try {
      await login(email, password);
    } catch {
      setError("Invalid email or password.");
    } finally {
      setPending(false);
    }
  }

  return (
    <form onSubmit={handleSubmit} noValidate>
      <h1>Sign in</h1>
      <label htmlFor={emailId}>Email</label>
      <input
        id={emailId}
        type="email"
        autoComplete="email"
        value={email}
        onChange={(event) => setEmail(event.currentTarget.value)}
        required
      />
      <label htmlFor={passwordId}>Password</label>
      <input
        id={passwordId}
        type="password"
        autoComplete="current-password"
        value={password}
        onChange={(event) => setPassword(event.currentTarget.value)}
        required
      />
      <button type="submit" disabled={pending}>
        {pending ? "Signing in…" : "Sign in"}
      </button>
      {error ? <p role="alert">{error}</p> : null}
    </form>
  );
}
```

The form follows [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md): a real `<button>`, a `<label htmlFor>`, `useId` for stable ids, and an error announced with `role="alert"`. While `status` is `"loading"`, the guard shows a status message instead of flashing the login page on every reload.

## Server contract

The React side assumes three endpoints. The server is the part that actually enforces the security properties.

| Method | Path | Body | Returns | Cookie |
|---|---|---|---|---|
| `POST` | `/auth/login` | `{ email, password }` | `{ accessToken, user }` | Sets the refresh cookie |
| `POST` | `/auth/refresh` | — | `{ accessToken, user }` | Rotates the refresh cookie |
| `POST` | `/auth/logout` | — | `204` | Clears the refresh cookie |

Cookie attributes:

| Attribute | Value | Why |
|---|---|---|
| `HttpOnly` | `true` | JavaScript cannot read it |
| `Secure` | `true` (production) | HTTPS only |
| `SameSite` | `Lax` | Same-site requests work; cross-site POSTs do not carry the cookie |
| `Path` | `/auth` | Sent only to refresh and logout, not every API call |
| `Max-Age` | 7 days | Refresh lifetime |
| `Domain` | omitted | Keep it host-only; do not widen it to every subdomain |

```ts
// server/auth.ts — Express 5 sketch. The React layer above is the focus.
import express, { type Request, type Response } from "express";
import cookieParser from "cookie-parser";
import cors from "cors";
import helmet from "helmet";

const REFRESH_COOKIE = "refresh_token";
const REFRESH_PATH = "/auth";
const REFRESH_MAX_AGE = 7 * 24 * 60 * 60 * 1000;

const app = express();
app.set("trust proxy", 1); // Render/Fly/nginx: makes req.secure/req.protocol reflect the original HTTPS
app.use(helmet());
app.use(
  cors({
    origin: "https://app.example.com", // exact origin, never "*"
    credentials: true,
    allowedHeaders: ["Content-Type", "Authorization"],
  }),
);
app.use(express.json());
app.use(cookieParser());

function setRefreshCookie(res: Response, token: string) {
  res.cookie(REFRESH_COOKIE, token, {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: REFRESH_PATH,
    maxAge: REFRESH_MAX_AGE,
  });
}

app.post("/auth/login", async (req: Request, res: Response) => {
  const user = await verifyCredentials(req.body.email, req.body.password);
  const accessToken = signAccessToken(user); // 15 minutes
  const refreshToken = await issueRefreshToken(user); // store only a hash
  setRefreshCookie(res, refreshToken);
  res.json({ accessToken, user });
});

app.post("/auth/refresh", async (req: Request, res: Response) => {
  const rotated = await rotateRefreshToken(req.cookies[REFRESH_COOKIE]);
  if (!rotated) return res.status(401).json({ error: "Session expired" });
  setRefreshCookie(res, rotated.refreshToken);
  res.json({ accessToken: rotated.accessToken, user: rotated.user });
});

app.post("/auth/logout", async (req: Request, res: Response) => {
  await revokeRefreshToken(req.cookies[REFRESH_COOKIE]);
  res.clearCookie(REFRESH_COOKIE, {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: REFRESH_PATH,
  });
  res.status(204).end();
});
```

`verifyCredentials`, `signAccessToken`, `issueRefreshToken`, `rotateRefreshToken`, and `revokeRefreshToken` are your auth service. The signatures that matter: `issueRefreshToken` returns a random token and stores a hash; `rotateRefreshToken` rejects a reused token and revokes the family; `revokeRefreshToken` is idempotent.

> [!note] Clear the cookie with the same attributes
> `res.clearCookie` only matches the cookie when `path` (and normally `sameSite`/`secure`) match how it was set. A logout that clears `/` while the cookie was set on `/auth` leaves the cookie in place.

## CSRF, CORS, and XSS in practice

### CSRF

- `SameSite=Lax` blocks the classic attack: a hidden cross-site form POST to a cookie-authenticated endpoint arrives without the cookie, so the API sees an anonymous request. In this design the sensitive endpoints are `/auth/refresh` and `/auth/logout`.
- Those are the only cookie-authenticated writes. That is why the cookie is scoped to `Path=/auth`; normal API writes use the bearer token and are not CSRF-able.
- If you must set `SameSite=None` (a truly cross-site front end), add a second defense: a double-submit CSRF token, or reject requests whose `Origin` header is not your front end. Do not rely on CORS for this — the forged request is sent before any response is read.
- `SameSite` compares **sites**, not origins. `app.example.com` and `api.example.com` are the same site, so `Lax` works across them; `app.vercel.app` and `api.onrender.com` are different sites, so it does not.

### CORS

- CORS is the browser's rule for **reading** cross-origin responses. It is not authentication and not CSRF protection.
- For a credentialed cross-origin call, the server must return the exact origin in `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials: true`. `*` is invalid once credentials are included; the browser rejects the response.
- The client must opt in with `credentials: "include"` (fetch) or `withCredentials: true` (Axios). A `401` that looks like "cookie missing" is often this flag.
- `Authorization` is not a safelisted request header, so it triggers a preflight. Allow it explicitly (`allowedHeaders`) and make sure the `OPTIONS` route is handled.
- Behind a TLS-terminating proxy, `app.set("trust proxy", 1)` makes `req.protocol`/`req.secure` reflect the original HTTPS request. That matters when you derive cookie flags or use `express-session` with `secure: "auto"`; without it, `req.secure` is false even though the browser is on HTTPS. `res.cookie({ secure: true })` still sets the attribute either way — the browser is what rejects a `Secure` cookie over HTTP.

### XSS

- Keep rendering text through `{}`. React escapes it. The escape hatches are `dangerouslySetInnerHTML`, untrusted `href` values, `eval`/`new Function`, and third-party scripts.
- Sanitize any HTML you render, on the server and again on the client. See the DOMPurify pattern in [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md).
- Ship a Content Security Policy (`helmet()` is a good start) and consider Trusted Types; React 19.3 passes Trusted Types through to the DOM. Details in [03 React 19 Features and Sources](../07%20Reference/03%20React%2019%20Features%20and%20Sources.md).
- Keep dependencies current and lockfiles committed. The September 2025 npm supply-chain worm reached widely used packages — `chalk` alone had roughly 300 million weekly downloads — so `npm install` can add code that runs in your page. Run `npm audit` and review what you add.
- `HttpOnly` means a compromised script cannot *steal* the refresh token, but it can still *use* the session while the tab is open. Preventing XSS is what closes that gap.

## CORS and deployment

On your laptop, React runs on `localhost:5173` and the API on `localhost:5000`. Different ports are the same site, so the cookie flows and everything works. Deployed to two different domains, the API's cookie becomes a third-party cookie and the same code breaks.

| Setup | Cookie sent? | What to do |
|---|---|---|
| `localhost:5173` + `localhost:5000` | Yes (same site) | Nothing |
| `app.example.com` + `api.example.com` | Yes (same site) | CORS for the origin; `SameSite=Lax` |
| `app.example.com` + `api.other.com` | No with `Lax`/`Strict`; `None` is third-party | Put both under one site, or proxy `/api` |
| Safari, cross-site | No by default | Avoid third-party cookies; same-site or proxy |

The durable fix is to make the browser see one site:

- Serve the API on a subdomain of the same registrable domain (`app.example.com` + `api.example.com`), or
- Proxy `/api` through the front-end host (Vercel rewrites, nginx) so the browser only talks to one origin.

`SameSite=None` is a workaround, not a fix: it requires `Secure`, still needs CSRF protection, and is blocked by Safari's third-party cookie policy.

> [!warning] `Access-Control-Allow-Origin: *` with credentials
> The combination is rejected by browsers. Use an exact origin (or a vetted allowlist that reflects the request origin) and `credentials: true`.

## Which setup should you use?

| Situation | Recommendation |
|---|---|
| React app and API are one project on the same site (most apps) | One `HttpOnly; Secure; SameSite=Lax` cookie holding a session ID or JWT. No `localStorage`, no refresh interceptor. The browser does the work. |
| The API also serves a mobile app or other clients that need a bearer token | Two tokens: access in memory, refresh in an `HttpOnly` cookie with rotation and reuse detection |
| Prototype, hackathon, or internal tool with a short-lived token and nothing valuable behind it | `localStorage` is an acceptable shortcut — if you understand the trade |

The problem was never `localStorage` as a technology. It is putting a **long-lived** credential somewhere any script can copy and carry away.

## Common pitfalls

| Symptom | Likely cause | Fix |
|---|---|---|
| Token stolen by one injected script | Token in `localStorage`/`sessionStorage` | Move the durable token to an `HttpOnly` cookie; keep access in memory |
| Logout does not end the attacker's session | Only the client copy was deleted | Revoke the refresh token server-side; rotate and detect reuse |
| Every reload logs the user out | Access token in memory only, no bootstrap refresh | Call `/auth/refresh` on startup |
| Cookie missing on cross-origin calls | `credentials: "include"` / `withCredentials` missing | Add it; allow the exact origin on the server |
| `req.secure` is false behind a TLS-terminating proxy | `trust proxy` not set | `app.set("trust proxy", 1)` |
| Five requests refresh at once | No single-flight guard | Share one refresh promise |
| Cookie set on login, not cleared on logout | `clearCookie` path/attributes differ | Clear with the same `path`, `secure`, `sameSite` |
| Works on localhost, fails on the deployed domain | Third-party cookie or `SameSite` mismatch | Same site (subdomains or proxy) |
| Token appears in logs, history, or analytics | Token in a URL or query string | Keep it in the header or cookie only |

## Exercise

1. Take a demo app that stores a JWT in `localStorage` and move it to the two-token setup above. Confirm `localStorage.getItem("token")` returns `null` after login.
2. Make the API return `401` once for an expired access token. Confirm the app refreshes and retries without a visible logout.
3. Fire five requests with an expired token at once. Log the refresh calls; there should be one.
4. Deploy the front end and API to different hosts and reproduce the cookie failure. Fix it with a `/api` proxy, not `SameSite=None`.
5. Add a CSP and a sanitizer around a `dangerouslySetInnerHTML` demo, then try the payload from the video.
6. Write a test for the `401 → refresh → retry` path, and one for "refresh fails → anonymous".

## Sources

- [YouTube · Stop Storing JWTs in localStorage (Do This Instead)](https://www.youtube.com/watch?v=7Nn7q5G11jk) — Time To Program
- [OWASP · Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP · Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP · Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP · HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html)
- [OWASP · Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP · A06:2021 Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/)
- [MDN · Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie)
- [MDN · HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
- [MDN · Third-party cookies](https://developer.mozilla.org/en-US/docs/Web/Privacy/Third-party_cookies)
- [MDN · CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [MDN · Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Credentials)
- [MDN · Access-Control-Allow-Origin](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Access-Control-Allow-Origin)
- [MDN · Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [web.dev · SameSite cookies explained](https://web.dev/articles/samesite-cookies-explained)
- [Express · Behind proxies](https://expressjs.com/en/guide/behind-proxies.html)
- [Helmet](https://helmetjs.github.io/)
- [Axios · Interceptors](https://axios-http.com/docs/interceptors)
- [RFC 9700 · OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 7519 · JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [react.dev · Common components (`dangerouslySetInnerHTML`)](https://react.dev/reference/react-dom/components/common)
- [react.dev · React 19.3 · Trusted Types](https://react.dev/blog/2026/09/09/react-19-3)
- [AWS Security Blog · Defending against the Chalk/Debug and Shai-Hulud supply-chain attacks](https://aws.amazon.com/blogs/security/defending-against-supply-chain-attacks-like-chalk-debug-and-the-shai-hulud-worm)

Verified 2026-12-10.
