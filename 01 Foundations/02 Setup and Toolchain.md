# Setup and Toolchain (macOS, Linux, Windows)

Goal: a working TypeScript React app, the same commands on all three operating systems, and a project you understand.

## 1. Install Node.js LTS

React tooling runs on Node.js. Install the **current LTS** (Node 26 "Lithium" at the time of writing) and verify it.

| OS | Easiest | Version manager (recommended for multiple projects) |
|---|---|---|
| macOS | `brew install node` or the official `.pkg` | `brew install fnm` then `fnm install --lts` |
| Linux | Official tarball from [nodejs.org](https://nodejs.org/en/download) or your distro package | `curl -fsSL https://fnm.vercel.app/install \| bash` then `fnm install --lts` |
| Windows | `winget install OpenJS.NodeJS.LTS` or the official `.msi` | `winget install Schniz.fnm` then `fnm install --lts` |

Verify in a **new** terminal:

```bash
node -v   # v26.x.x
npm -v    # 11.x or newer
npx -v
```

> [!note] Why LTS
> Vite 8 requires Node 20.19+ or 22.12+. LTS gives you a supported, stable runtime. Avoid odd-numbered "Current" releases for project work.

### If you use `fnm`

```bash
# macOS/Linux
fnm install --lts
fnm use --lts
fnm default --lts

# Windows PowerShell
fnm install --lts
fnm use --lts
fnm default --lts
```

`fnm` needs shell integration. Follow its install output; the installer normally adds it to your shell profile (`.zshrc`, `.bashrc`, or the PowerShell profile).

## 2. Create the project

One command, identical everywhere:

```bash
npm create vite@latest my-app -- --template react-ts
```

Then:

```bash
cd my-app
npm install
npm run dev
```

Open the printed URL (usually `http://localhost:5173`). Edit `src/App.tsx`, save, and confirm Fast Refresh updates the page without a full reload.

### What the template gives you

```text
my-app/
├── index.html            # Vite entry; mounts #root
├── package.json          # scripts + dependencies
├── tsconfig.json         # references app and node configs
├── tsconfig.app.json     # browser code, strict mode
├── tsconfig.node.json    # vite.config.ts
├── vite.config.ts        # plugins and build config
├── .oxlintrc.json        # oxlint config
├── public/               # static files copied as-is
└── src/
    ├── main.tsx          # createRoot + <StrictMode>
    ├── App.tsx           # root component
    ├── App.css
    ├── index.css
    └── assets/
```

Exact files vary slightly by template version. What matters: `main.tsx` mounts the app, `App.tsx` is a component, and `vite.config.ts` is where plugins go.

`src/main.tsx` looks like this:

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import "./index.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

`StrictMode` intentionally double-invokes renders and effects **in development** to surface impurity. Keep it on. See [03 Debugging Playbook](../06%20Guides/03%20Debugging%20Playbook.md).

## 3. Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server with Fast Refresh |
| `npm run build` | Type-check (`tsc -b`) and build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run oxlint (the template's linter) |

Run them the same way on macOS, Linux, and Windows PowerShell.

## 4. Tighten TypeScript

The template enables `strict`. Open `tsconfig.app.json` and add the checks that catch real bugs:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true
  }
}
```

- `noUncheckedIndexedAccess` makes `array[0]` possibly `undefined`. Correct, but noisy; keep it for new code.
- `verbatimModuleSyntax` forces `import type` for type-only imports.
- Consider `exactOptionalPropertyTypes` only if your team accepts the extra friction with React props.

Type patterns are in [04 TypeScript with React](04%20TypeScript%20with%20React.md).

## 5. Lint and format

The Vite 8 `react-ts` template ships **oxlint** with React and TypeScript rules (`.oxlintrc.json`, `npm run lint`). Enable the accessibility plugin and add Prettier for formatting:

```bash
npm install -D prettier
```

`.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc", "jsx-a11y"],
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

`.prettierrc`:

```json
{
  "semi": true,
  "singleQuote": false,
  "printWidth": 100
}
```

```bash
npx prettier --write .
npm run lint
```

`npm run lint -- --deny-warnings` makes warnings fail CI. If your template still uses ESLint, keep its flat config and add `eslint-plugin-jsx-a11y`; the commands are the same.

> [!tip] Let the editor do the work
> Install the Oxlint (or ESLint), Prettier, and TypeScript extensions for VS Code (or the equivalent in your editor) and enable format-on-save. The command line stays the source of truth.

## 6. Cross-platform hygiene

These three files prevent most "works on my machine" noise:

```gitattributes
# .gitattributes — one line ending everywhere
* text=auto eol=lf
```

```ini
# .editorconfig
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
```

Add the engine range to `package.json`:

```json
{
  "engines": {
    "node": ">=26"
  }
}
```

Rules that save time:

- Use **forward slashes** in imports and config paths; Node accepts them on Windows.
- Match **import casing exactly**; Linux is case-sensitive even when macOS/Windows are not.
- Do not put `rm -rf`, `cp -r`, or `export FOO=bar` in npm scripts. Use Node scripts or a cross-platform helper.
- PowerShell 7 supports `&&`; Windows PowerShell 5.1 does not. Run commands on separate lines.
- Git on Windows: set `git config --global core.autocrlf false` and rely on `.gitattributes`.

Full command translations: [04 Cross-Platform Command Reference](../06%20Guides/04%20Cross-Platform%20Command%20Reference.md).

## 7. Verify the install

```bash
node -v
npm run build
npm run lint
npm run preview
```

Checklist:

- [ ] `npm run dev` serves the page.
- [ ] Editing `App.tsx` hot-reloads.
- [ ] `npm run build` exits 0.
- [ ] `npm run lint` exits 0.
- [ ] Breaking a type (for example, `<App />` with a required prop missing) fails the build.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `node: command not found` | Node not on `PATH` or terminal not restarted | Reopen the terminal; reinstall; check `fnm` shell setup |
| `EACCES` on npm install (macOS/Linux) | Installing globally without permission | Use a version manager; never `sudo npm install` |
| PowerShell blocks `npm.ps1` | Execution policy | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Port 5173 in use | Another dev server | Stop it or `npm run dev -- --port 5174` |
| `Cannot find module` after pulling | Dependencies changed | `npm install` |
| Build fails on unused variable | `noUnusedLocals` | Remove it or use it |

## Sources

- [react.dev · Build a React App from Scratch](https://react.dev/learn/build-a-react-app-from-scratch)
- [Vite · Getting Started](https://vite.dev/guide/)
- [Vite · React plugin](https://vite.dev/plugins/#vitejs-plugin-react)
- [Node.js · Releases](https://nodejs.org/en/about/previous-releases)
- [TypeScript · tsconfig reference](https://www.typescriptlang.org/tsconfig/)
- [fnm](https://github.com/Schniz/fnm)
- [Oxlint · Linter](https://oxc.rs/docs/guide/usage/linter)
- [ESLint · Flat config](https://eslint.org/docs/latest/use/configure/configuration-files)
- [Prettier](https://prettier.io/docs/)

Verified 2026-12-09.
