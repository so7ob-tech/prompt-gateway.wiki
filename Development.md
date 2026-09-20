# Development

Prompt Gateway is a Manifest V3 Chrome extension built with React, TypeScript, Vite, and IndexedDB.

## Prerequisites

- Node.js 22 or newer
- npm
- Google Chrome or a Chromium-based browser
- Git

## Local setup

```bash
git clone https://github.com/so7ob-tech/prompt-gateway.git
cd prompt-gateway
npm ci
```

## Build and test

Build the production extension with:

```bash
npm run build
```

The output is written to `dist/`. Run the complete test suite with:

```bash
npm test
```

The same build and test commands run automatically in GitHub Actions for pull requests targeting `develop` and `main`.

## Load the extension locally

1. Run `npm run build`.
2. Open `chrome://extensions`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the repository's `dist/` directory.
6. Open a supported website and launch the Chrome side panel.

After changing source files, build again and press **Reload** for the extension. Reload provider tabs when content scripts have also changed.

## Project structure

| Path | Responsibility |
| --- | --- |
| `src/app.tsx` | Side-panel application and workspace views |
| `src/types.ts` | Domain entities and backup contracts |
| `src/storage/db.ts` | IndexedDB schema and migrations |
| `src/services/repositories.ts` | Local persistence and integrity rules |
| `src/services/cloudSync.ts` | Optional Google Drive synchronization |
| `src/providers/adapters.ts` | Provider and composer boundaries |
| `src/content.ts` | Current-page messaging and composer actions |
| `src/background.ts` | Context menus, side panel, and background events |
| `src/styles.css` | Side-panel layout and theme styles |
| `tests/` | Contract and regression tests |

## Contribution workflow

Open an issue before substantial work. Create a focused feature branch from `develop`, keep the change small, and preserve backward compatibility. Run `npm test` and `npm run build` before opening a pull request.

Pull requests must pass the **Build and test extension** status check and receive the required review configured on `develop` and `main`.

## Useful references

- [Repository README](https://github.com/so7ob-tech/prompt-gateway/blob/develop/README.md)
- [Workspace data model](https://github.com/so7ob-tech/prompt-gateway/blob/develop/docs/workspaces.md)
- [Contributing guide](https://github.com/so7ob-tech/prompt-gateway/blob/develop/CONTRIBUTING.md)