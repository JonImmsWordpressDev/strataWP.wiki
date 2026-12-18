# Packages

StrataWP is made of several packages. A new theme installs the ones it needs, so you rarely add them by hand. This page says what each one does.

## In every theme

| Package                                                                                  | Version | What it does                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`create-stratawp`](https://www.npmjs.com/package/create-stratawp)                       | 3.0.1   | Creates a theme. Run with `npx`, never installed.                                                                                                                               |
| [`@stratawp/cli`](https://www.npmjs.com/package/@stratawp/cli)                           | 3.0.1   | The `stratawp` command. A dev dependency of each theme, pinned to the version that made it.                                                                                     |
| [`@stratawp/vite-plugin`](https://www.npmjs.com/package/@stratawp/vite-plugin)           | 0.7.0   | Connects Vite to WordPress: builds blocks, writes `dist/hot` for the dev server, reloads on PHP changes, generates `theme.json` from design tokens, makes AVIF and WebP images. |
| [`stratawp/core`](https://packagist.org/packages/stratawp/core) (Composer)               | 3.0.1   | The PHP framework: the `Theme` class and its components.                                                                                                                        |
| [`@stratawp/theme-review`](https://www.npmjs.com/package/@stratawp/theme-review)         | 1.0.0   | The `pnpm review` checks.                                                                                                                                                       |
| [`@stratawp/testing`](https://www.npmjs.com/package/@stratawp/testing)                   | 0.6.0   | Vitest and Playwright helpers, screenshots and visual compare.                                                                                                                  |
| [`@stratawp/stylelint-config`](https://www.npmjs.com/package/@stratawp/stylelint-config) | 0.1.0   | The Stylelint rules behind `pnpm lint:css`.                                                                                                                                     |

`@stratawp/cli` and `create-stratawp` are always released together with the same version number. The other packages have their own versions.

## Optional

| Package                                                                  | Version | What it does                                                                                           | Install                                                         |
| ------------------------------------------------------------------------ | ------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| [`@stratawp/explorer`](https://www.npmjs.com/package/@stratawp/explorer) | 0.8.0   | Browse a theme's blocks, patterns, templates and parts                                                 | `pnpm add -D @stratawp/explorer`, then `pnpm stratawp explorer` |
| [`@stratawp/headless`](https://www.npmjs.com/package/@stratawp/headless) | 0.10.0  | REST client, React hooks and Next.js helpers                                                           | See [Headless](Headless)                                        |
| [`@stratawp/sync`](https://www.npmjs.com/package/@stratawp/sync)         | 1.0.1   | Database sync and deploy snapshots. The CLI uses it; you only install it to use it from your own code. | `pnpm add @stratawp/sync`                                       |
| [`@stratawp/mcp`](https://www.npmjs.com/package/@stratawp/mcp)           | 1.0.1   | An MCP server for AI agents. See [AI-Assisted Development](AI-Assisted-Development).                   | Configure in your AI tool                                       |

Versions are the latest at the time of writing. To see what your theme has and what is newer:

```bash
pnpm stratawp update --check
```

You should see a table like:

```
Package                     Current  Latest  Status
---------------------------------------------------------------
@stratawp/cli               3.0.1    3.0.1   Up to date
@stratawp/vite-plugin       0.7.0    0.7.0   Up to date
```

Run `pnpm stratawp update` to apply updates.

## `stratawp/core`

Core is the PHP side of StrataWP. Your `functions.php` creates a `Theme` and gives it a list of **components**, such as `Assets`, `Blocks` and `Fonts`. Each component sets up one feature.

A theme gets core in two ways:

1. **A copy inside the theme**, in `vendor/stratawp/core/`. The theme boots from it with no Composer at all. `stratawp bundle` always includes it.
2. **Composer**, if you use it. `composer.json` requires `stratawp/core` from [Packagist](https://packagist.org/packages/stratawp/core). Running `composer install` or `composer update` replaces the copy with the release.

To update core with Composer:

```bash
composer update stratawp/core
```

You should see `Installing stratawp/core (v3.0.x)`, or `Nothing to install` when you are up to date.

New themes require `~3.0.0`, so `composer update` takes 3.0 bug-fix releases but not 3.1. Change the constraint in `composer.json` when you want a newer minor version.

**Parent and child themes:** if both use StrataWP, keep them on the same core release.

## How the pieces fit

```
create-stratawp ──copies a template──▶ your theme
                                        ├── @stratawp/cli          (pnpm stratawp …)
                                        ├── @stratawp/vite-plugin  (pnpm dev, pnpm build)
                                        ├── @stratawp/theme-review (pnpm review)
                                        ├── @stratawp/testing      (pnpm test, test:e2e)
                                        └── vendor/stratawp/core   (PHP, loaded by functions.php)
```

## The repository

All packages live in one repository, [JonImmsWordpressDev/strataWP](https://github.com/JonImmsWordpressDev/strataWP):

| Folder                             | Contents                                                                                                          |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `packages/`                        | The packages above. `packages/core` is mirrored to the read-only `stratawp-core` repository that Packagist reads. |
| `examples/`                        | The basic, advanced and store example themes. The CLI's templates are generated from them.                        |
| `plugins/strata-advanced-content/` | The companion plugin with the advanced theme's content types                                                      |
| `docs/`                            | Detailed references: design tokens, fonts, deployment, quality gates                                              |

Each package has its own `CHANGELOG.md`. The root [CHANGELOG.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/CHANGELOG.md) links them all.
