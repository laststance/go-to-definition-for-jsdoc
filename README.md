# Go To Definition for JSDoc

Go To Definition for JSDoc makes inline documentation links jump to TypeScript workspace symbols even when the current file does not import the symbol.

[![Go To Definition for JSDoc demo](./media/demo.gif)](./media/demo.mp4)

## Why This Exists

This extension is a practical solution to the frustration described in [microsoft/TypeScript#47718 — Provide way to link to other files from JSDoc comments](https://github.com/microsoft/TypeScript/issues/47718): make symbol-name JSDoc links work with Go to Definition today, without adding throwaway imports just for navigation.

It focuses on the everyday symbol-navigation case rather than replacing native relative-file links or TypeScript protocol support.

## Install

- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=laststance.go-to-definition-for-jsdoc)
- [Open VSX Registry](https://open-vsx.org/extension/laststance/go-to-definition-for-jsdoc)

## Features

- Jump from JSDoc inline links to workspace TypeScript symbols.
- Supports unimported symbols such as `{@link 'useReadableDrawingItemSettingsQuery'}`.
- Falls back to a TypeScript AST scan when VS Code's workspace symbol provider has no result.

## Usage

```ts
/**
 * Reads drawing settings from the shared query.
 * See {@link 'useReadableDrawingItemSettingsQuery'}.
 */
```

Hover over the symbol name to highlight it when the extension finds a definition. To jump there, place the cursor inside the name and run **Go to Definition** (F12).

## Supported Links

- `{@link SymbolName}`
- `{@link 'SymbolName'}`
- `{@link "SymbolName"}`
- `{@link Namespace.SymbolName}`
- `{@linkplain SymbolName}`
- `{@linkcode SymbolName}`

## How It Resolves

1. Ask VS Code's workspace symbol provider for the exact symbol.
2. If nothing is found, scan TypeScript and JavaScript files with the TypeScript AST.

The fallback skips common generated and dependency directories such as `node_modules`, `dist`, `out`, `.next`, and `.git`.

## Development

```sh
pnpm install
pnpm validate
pnpm run package
```

To try the extension locally, open this folder in VS Code and run the `Run Go To Definition Extension` launch configuration.

## Publishing

The [Release workflow](https://github.com/laststance/go-to-definition-for-jsdoc/blob/main/.github/workflows/release.yml) publishes the same VSIX to the VS Code Marketplace and Open VSX with trusted publishing (OIDC), so it needs no stored token.

1. Open a pull request titled `chore(release): <version>` that updates `version` in `package.json` and adds a `## <version>` entry to `CHANGELOG.md`.
2. Squash-merge it and keep the title. The title starts the release.
3. Approve the `release` environment on the run page. The workflow then publishes to both stores and creates the `v<version>` tag and GitHub Release.

If a job fails, use **Re-run failed jobs**; a store that already has the version is skipped. To check the sign-in to both stores without publishing, run `gh workflow run release.yml --ref main`.

Both stores trust only `release.yml` in the `release` environment of this repository. Renaming either one stops publishing until the store settings match again.

If the workflow cannot publish, `pnpm run publish:stores` publishes from a maintainer machine. It reads `VSCE_PAT` and `OVSX_PAT` from 1Password through `.env.1password`. Microsoft [retires global Personal Access Tokens on January 27, 2027](https://devblogs.microsoft.com/devops/retirement-of-global-personal-access-tokens-in-azure-devops/), so `VSCE_PAT` stops working then.
