# Agents

## Cursor Cloud specific instructions

This is a **VS Code extension** project called "Diff Panel" — a quick diff tool for comparing text (JSON, YAML, etc.) inside VS Code.

### Project structure

- `src/extension.ts` — the entire extension logic (single file)
- `src/test/` — Mocha integration tests that run inside a VS Code instance via `@vscode/test-electron`
- `webpack.config.js` — bundles TypeScript into `dist/extension.js`
- `.vscode/launch.json` — "Run Extension" and "Extension Tests" launch configs

### Key commands

All commands use **pnpm** (lockfile: `pnpm-lock.yaml`).

| Command | Description |
|---|---|
| `pnpm run lint` | ESLint |
| `pnpm run compile` | Webpack build (dev) |
| `pnpm run compile-tests` | TypeScript compile tests to `out/` |
| `pnpm run watch` | Webpack watch mode |
| `pnpm run test` | Full test pipeline: compile-tests → compile → lint → run tests |
| `pnpm run package` | Production build |

### Gotchas

- `@types/minimatch@5` must be installed as a dev dependency — without it, `pnpm run compile-tests` fails because `@types/glob@7.2.0` depends on it but doesn't declare it as a dependency. The update script handles this automatically.
- Tests (`pnpm run test`) download VS Code via `@vscode/test-electron` and require a display server (`$DISPLAY`). The Cloud VM has `:1` available. Ignore the D-Bus errors in test output — they are harmless.
- The extension itself can only be manually tested inside VS Code (F5 → "Run Extension" launch config). In the Cloud VM, you can launch VS Code headlessly or via the Desktop pane to test the extension GUI.
