# Cross-Platform Command Reference

The same task, three shells: **bash/zsh** (macOS, Linux, Git Bash), **PowerShell 7** (Windows, cross-platform), and **Windows PowerShell 5.1** (the built-in one). Where 5.1 differs, it is called out. Everything here is about React projects, not general shell scripting.

## The rule that prevents most pain

Put **no shell syntax in `package.json` scripts**. Scripts run through `cmd.exe` on Windows by default, so `rm -rf`, `cp`, `export`, and `&&` may not work for your teammates.

| Instead of | Use |
|---|---|
| `rm -rf dist` | `node -e "fs.rmSync('dist',{recursive:true,force:true})"` |
| `cp -r public dist` | `node -e "fs.cpSync('public','dist',{recursive:true})"` |
| `FOO=bar vite` | `cross-env FOO=bar vite` |
| `&&` chains in scripts | Separate scripts, or `npm-run-all` |
| `$(pwd)` | `process.cwd()` inside Node |

Node's `fs` API is identical on every OS, which is why it is the safest escape hatch.

## Files and folders

| Task | bash/zsh | PowerShell |
|---|---|---|
| List | `ls -la` | `Get-ChildItem -Force` (`ls` works) |
| Create folder | `mkdir -p src/app` | `New-Item -ItemType Directory -Force src/app` |
| Create nested folders | `mkdir -p a/b a/c` | `New-Item -ItemType Directory -Force a/b, a/c` |
| Copy folder | `cp -r public dist` | `Copy-Item -Recurse public dist` |
| Move/rename | `mv old new` | `Move-Item old new` |
| Delete file | `rm file.txt` | `Remove-Item file.txt` |
| Delete folder | `rm -rf dist` | `Remove-Item -Recurse -Force dist` |
| Find file | `find . -name "*.tsx"` | `Get-ChildItem -Recurse -Filter *.tsx` |
| Search text | `grep -rn "TODO" src` | `Get-ChildItem -Recurse -File src \| Select-String "TODO"` |
| Show file | `cat package.json` | `Get-Content package.json` |
| Current path | `pwd` | `Get-Location` (`pwd` works) |

## Environment variables

| Task | bash/zsh | PowerShell |
|---|---|---|
| Set for one command | `NODE_ENV=production npm run build` | `$env:NODE_ENV="production"; npm run build` |
| Set for session | `export NODE_ENV=production` | `$env:NODE_ENV="production"` |
| Read | `echo $NODE_ENV` | `$env:NODE_ENV` |
| Unset | `unset NODE_ENV` | `Remove-Item Env:NODE_ENV` |
| Persist (user) | Add to `~/.zshrc` | `[Environment]::SetEnvironmentVariable("NODE_ENV","production","User")` |

For project config, prefer Vite's `.env` files over shell variables:

```ini
# .env.local — not committed
VITE_API_URL=http://localhost:3000
```

Only `VITE_`-prefixed variables reach the browser, and **they are public**. See [02 Accessibility and Security](../05%20Quality/02%20Accessibility%20and%20Security.md).

## Processes and ports

| Task | bash/zsh | PowerShell |
|---|---|---|
| Find process on port 5173 | `lsof -i :5173` | `Get-NetTCPConnection -LocalPort 5173` |
| Kill by PID | `kill -9 1234` | `Stop-Process -Id 1234 -Force` |
| Kill by name | `pkill -f vite` | `Stop-Process -Name node -Force` |
| List node processes | `ps aux \| grep node` | `Get-Process node` |
| Run in background | `npm run dev &` | `Start-Process npm -ArgumentList "run dev"` |

On Windows, `npm run dev` in one terminal and a second terminal for other commands is simpler than backgrounding.

## Commands in this vault

| Goal | Command (all platforms) |
|---|---|
| Scaffold | `npm create vite@latest my-app -- --template react-ts` |
| Install | `npm install` |
| Dev server | `npm run dev` |
| Build | `npm run build` |
| Preview build | `npm run preview` |
| Lint | `npm run lint` |
| Type check | `npx tsc -b` |
| Tests (watch) | `npm run test` |
| Tests (once) | `npm run test:run` |
| Format | `npx prettier --write .` |
| Add dependency | `npm install react-router` |
| Add dev dependency | `npm install -D vitest` |

These are intentionally identical on macOS, Linux, and Windows.

> [!warning] `tsc --noEmit` is not enough in a Vite project
> The root `tsconfig.json` only lists project references, so `tsc --noEmit` can exit 0 without checking anything. Use `tsc -b` (build mode) or `tsc --noEmit -p tsconfig.app.json`.

## Node version managers

| OS | Install | Use |
|---|---|---|
| macOS | `brew install fnm` | `fnm install --lts && fnm use --lts` |
| Linux | `curl -fsSL https://fnm.vercel.app/install \| bash` | `fnm install --lts && fnm use --lts` |
| Windows | `winget install Schniz.fnm` | `fnm install --lts; fnm use --lts` |

PowerShell 5.1 does not support `&&`. Run the commands on separate lines.

## Paths and imports

| Issue | macOS | Linux | Windows |
|---|---|---|---|
| Separator | `/` | `/` | `\` in shells, `/` accepted by Node |
| Case sensitivity | Usually insensitive | **Sensitive** | Usually insensitive |
| Long paths | Fine | Fine | May need `LongPathsEnabled` |
| Drive letters | N/A | N/A | `C:\` |

Rules:

- Write imports with forward slashes: `import { x } from "./features/tasks"`.
- Match file name casing exactly. `./TaskList` and `./tasklist` are different files on Linux CI.
- Do not use absolute paths in committed config. Use `path.resolve` / `fileURLToPath(import.meta.url)`.

```ts
// vite.config.ts — safe on every OS
import { fileURLToPath, URL } from "node:url";

export default defineConfig({
  resolve: {
    alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
  },
});
```

## Git line endings

Windows uses CRLF, macOS/Linux use LF. Normalize once:

```bash
git config --global core.autocrlf false
```

```gitattributes
# .gitattributes
* text=auto eol=lf
*.png binary
*.jpg binary
```

Then renormalize an existing repo:

```bash
git add --renormalize .
git commit -m "Normalize line endings"
```

## npm scripts that stay portable

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "lint": "oxlint",
    "test": "vitest",
    "test:run": "vitest run",
    "clean": "node -e \"fs.rmSync('dist',{recursive:true,force:true})\""
  }
}
```

`&&` in npm scripts works through `cmd.exe` on modern Windows, but if you support older shells, split it:

```json
{
  "scripts": {
    "typecheck": "tsc -b",
    "build": "npm run typecheck && vite build"
  }
}
```

## Shell gotchas

| Gotcha | bash/zsh | PowerShell |
|---|---|---|
| Quote paths with spaces | `"my folder"` | `"my folder"` |
| Escape character | `\` | `` ` `` |
| Command separator | `;` or `&&` | `;` (5.1), `&&` (7+) |
| Home directory | `~` | `$HOME` |
| Executable lookup | `which node` | `Get-Command node` |
| Pipe | `\|` | `\|` |
| Redirect stderr | `2>` | `2>` |

## Checklist

- [ ] `package.json` scripts call Node tools, not shell built-ins.
- [ ] Imports use forward slashes and exact casing.
- [ ] `.gitattributes` enforces LF.
- [ ] `.env` files are documented; no secrets in `VITE_` variables.
- [ ] Node version is pinned with `engines` and documented in the README.
- [ ] The setup steps were run once on a clean Windows machine or CI runner.

## Sources

- [Node.js · `fs`](https://nodejs.org/api/fs.html)
- [npm · package.json scripts](https://docs.npmjs.com/cli/v11/using-npm/scripts)
- [Vite · Env variables and modes](https://vite.dev/guide/env-and-mode)
- [Git · gitattributes](https://git-scm.com/docs/gitattributes)
- [Microsoft · about_Operators](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_operators)
- [fnm](https://github.com/Schniz/fnm)
- [Oxlint · Linter](https://oxc.rs/docs/guide/usage/linter)
- [cross-env](https://github.com/kentcdodds/cross-env)

Verified 2026-12-09.
