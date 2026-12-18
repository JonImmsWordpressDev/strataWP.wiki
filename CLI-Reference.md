# CLI Reference

Every `stratawp` command in `@stratawp/cli` 3.0.1, with its flags.

Run commands from your theme folder, through pnpm:

```bash
pnpm stratawp <command> [options]
```

Add `--help` to any command for its own help, for example `pnpm stratawp block:new --help`.

## `create-stratawp`

Creates a new theme. Run it in a projects folder.

```bash
npx create-stratawp@latest [slug] [options]
```

| Flag                   | What it does                                                                    |
| ---------------------- | ------------------------------------------------------------------------------- |
| `-y`, `--yes`          | Use defaults for anything not given; ask nothing (and do not link to WordPress) |
| `--name <name>`        | Theme name (default "My Awesome Theme")                                         |
| `--slug <slug>`        | Theme slug and folder name (default: from the name)                             |
| `--description <text>` | Description                                                                     |
| `--author <name>`      | Author name                                                                     |
| `--site-type <type>`   | `standard` or `headless` (default `standard`)                                   |
| `--template <name>`    | `basic`, `advanced`, `store` or `minimal` (default `basic`)                     |
| `--css <framework>`    | `vanilla`, `tailwind` or `unocss`, minimal template only (default `unocss`)     |
| `--skip-install`       | Do not run `pnpm install`                                                       |

## Develop

| Command                           | What it does                                                                                                                 |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `dev`                             | Starts the Vite dev server. `-p, --port <port>` (default 3000), `-H, --host <host>` (default localhost). Same as `pnpm dev`. |
| `build`                           | Builds the theme for production into `dist/`. `--analyze` shows bundle sizes. Same as `pnpm build`.                          |
| `block:new <name>`                | Creates a block in `src/blocks/<name>/`. Dynamic TypeScript block by default.                                                |
| `part:new <name>`                 | Creates `parts/<name>.html` and registers it in `theme.json`.                                                                |
| `template:new <name>`             | Creates `templates/<name>.html`.                                                                                             |
| `component:new <name>`            | Creates a PHP component in `inc/Components/`.                                                                                |
| `tokens`                          | Generates `theme.json` presets and `dist/tokens.css` from `tokens/*.json`, with contrast checks.                             |
| `design-system:setup <framework>` | Adds `tailwind` or `unocss` to the theme.                                                                                    |
| `explorer`                        | Opens a browser view of the theme's blocks, patterns, templates and parts. Needs `pnpm add -D @stratawp/explorer`.           |
| `icons:setup`                     | Sets up an icon font folder from a Flaticon zip.                                                                             |
| `icons:update`                    | Updates the icon font from a new Flaticon zip.                                                                               |
| `icons:list`                      | Lists the available icon names.                                                                                              |

### `block:new <name>` flags

| Flag                           | What it does                                                              |
| ------------------------------ | ------------------------------------------------------------------------- |
| `--static`                     | Static block: `save.tsx` writes the markup into the post; no `render.php` |
| `--interactive`                | Adds a `view.ts` Interactivity API store (`viewScriptModule`)             |
| `--view-script`                | Adds a classic front-end script, `view.ts` (`viewScript`)                 |
| `--js`                         | Plain JavaScript (`index.js`, `edit.jsx`) instead of TypeScript           |
| `--category <category>`        | Inserter category (default `common`)                                      |
| `--styleFramework <framework>` | `none`, `tailwind` or `unocss` (default `none`)                           |
| `--force`                      | Replace a block that already exists                                       |

`--interactive` cannot be combined with `--static` or `--view-script`.

### Other generator flags

| Command                       | Flag                                     | What it does                                                                      |
| ----------------------------- | ---------------------------------------- | --------------------------------------------------------------------------------- |
| `part:new`                    | `-t, --type <type>`                      | `header`, `footer`, `sidebar`, `content` or `custom` (default `custom`)           |
| `template:new`                | `-t, --type <type>`                      | `page`, `single`, `archive`, `404`, `home`, `search` or `custom` (default `page`) |
| `template:new`                | `--description <text>`                   | Template description                                                              |
| `component:new`               | `-t, --type <type>`                      | `service`, `feature`, `integration` or `custom` (default `custom`)                |
| `component:new`               | `--namespace <namespace>`                | PHP namespace (default: from the theme)                                           |
| `explorer`                    | `-p, --port <port>`, `-H, --host <host>` | Port (default 3000) and host                                                      |
| `explorer`                    | `--no-open`                              | Do not open the browser                                                           |
| `icons:setup`, `icons:update` | `--zip <path>`                           | Path to the Flaticon zip                                                          |

### `tokens` flags

| Flag                  | What it does                                                |
| --------------------- | ----------------------------------------------------------- |
| `--check`             | Write nothing; exit 1 when `theme.json` is out of date      |
| `--strict`            | Also exit 1 on warnings (contrast, WordPress default slugs) |
| `--tokens <dir>`      | Token folder (default `tokens`)                             |
| `--theme-json <file>` | `theme.json` to update (default `theme.json`)               |
| `--css <file>`        | CSS custom properties file (default `dist/tokens.css`)      |
| `--no-css`            | Do not write the CSS file                                   |

## Check

| Command              | What it does                                                                                                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `doctor`             | Checks your tools and theme setup. `--json` for machine-readable output. Exits 1 on a failure.                                                                                                        |
| `theme:review [dir]` | Reviews the theme against the WordPress.org guidelines (approximate). `--strict` fails on warnings, `--json` prints JSON, `--type <type>` sets `block`, `classic` or `hybrid`. Same as `pnpm review`. |
| `screenshots`        | Captures screenshots of a running site. `--routes <list>`, `--widths <list>`, `--out <dir>` (default `.stratawp/screenshots`), `--base-url <url>`.                                                    |
| `critical`           | Extracts above-the-fold CSS into `dist/critical/critical.css` after a build. `--url <url>` (repeat for more pages), `--dist <dir>`, `--out <file>`.                                                   |
| `update`             | Checks for and applies StrataWP package updates. `-c, --check` only checks; `-f, --force` skips prompts.                                                                                              |

## Ship

| Command                                 | What it does                                                                                                                                                                                  |
| --------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bundle`                                | Builds the theme and copies only the files WordPress needs into `bundle/<slug>/`. `--zip` also writes `bundle/<slug>.zip`; `-o, --out <dir>` changes the folder; `--no-build` reuses `dist/`. |
| `deploy:setup`                          | Sets up a deployment environment (asks questions).                                                                                                                                            |
| `deploy:list`                           | Lists the configured environments.                                                                                                                                                            |
| `deploy:test <environment>`             | Tests the connection.                                                                                                                                                                         |
| `deploy <environment>`                  | Builds and uploads the theme.                                                                                                                                                                 |
| `rollback <environment> [snapshot]`     | Restores an SSH environment's theme from a server backup. `--force` skips the confirmation (protected environments still ask).                                                                |
| `rollback:list`                         | Lists local deploy snapshots. `-e, --environment <env>`, `-n, --limit <number>` (default 10). Alias `rollback:ls`.                                                                            |
| `rollback:diff <snapshot1> <snapshot2>` | Compares two snapshots.                                                                                                                                                                       |
| `rollback:mark-stable <snapshot>`       | Marks a snapshot as known-good, so cleanup keeps it.                                                                                                                                          |

### `deploy <environment>` flags

| Flag            | What it does                                                                        |
| --------------- | ----------------------------------------------------------------------------------- |
| `--dry-run`     | Show what would be deployed                                                         |
| `--force`       | No confirmation prompt                                                              |
| `--fresh`       | Upload every file, ignoring the record of the last deploy                           |
| `--no-build`    | Skip the build                                                                      |
| `--no-backup`   | Skip the backup                                                                     |
| `--verbose`     | Debug output                                                                        |
| `--clear-baked` | After a successful deploy, clear the Site Editor copies bake queued, without asking |

## Site Editor and database

| Command                             | What it does                                                                                                        |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `bake:plan <environment>`           | Shows where Site Editor templates, parts, synced patterns and Global Styles differ from the theme files. Read-only. |
| `bake <environment>`                | Writes the Site Editor changes you choose into the theme files. Never writes to the site.                           |
| `bake:clear <environment>`          | Moves the database copies bake queued to the trash, and resets Global Styles.                                       |
| `sync:db:pull <environment>`        | Copies a server's database to your computer.                                                                        |
| `sync:db:push <environment>`        | Copies your database to a server, after backing the server up.                                                      |
| `sync:templates <environment>`      | Copies Site Editor templates from your local database to a server over SSH.                                         |
| `sync:templates:list <environment>` | Lists Site Editor templates on your computer and the server.                                                        |

### Bake flags

| Flag                 | On                   | What it does                                                |
| -------------------- | -------------------- | ----------------------------------------------------------- |
| `--only <kinds>`     | `bake:plan`, `bake`  | Comma-separated: `templates`, `parts`, `patterns`, `styles` |
| `--theme <slug>`     | all three            | Theme slug on the site (default: the folder name)           |
| `--json`             | `bake:plan`          | Print the plan as JSON                                      |
| `--dry-run`          | `bake`, `bake:clear` | Show what would happen, change nothing                      |
| `--yes-to-safe`      | `bake`               | Apply every safe item without asking                        |
| `--accept-suggested` | `bake`               | Accept suggested answers without asking                     |
| `--force`            | `bake`               | Write even when files have uncommitted changes              |
| `--yes`              | `bake:clear`         | Clear without asking                                        |
| `--verbose`          | `bake:clear`         | Also print the Global Styles record before it is reset      |

### Database sync flags

| Flag                    | On                                               | What it does                                                          |
| ----------------------- | ------------------------------------------------ | --------------------------------------------------------------------- |
| `--tables <tables>`     | `sync:db:pull`, `sync:db:push`                   | Only these tables (comma-separated)                                   |
| `--no-url-replace`      | `sync:db:pull`, `sync:db:push`                   | Do not replace the site address                                       |
| `--dry-run`             | `sync:db:pull`, `sync:db:push`, `sync:templates` | Show what would happen                                                |
| `--force`               | `sync:db:push`                                   | Skip the confirmation (protected environments still ask for the name) |
| `-t, --template <name>` | `sync:templates`                                 | One template, by slug                                                 |
| `--all`                 | `sync:templates`                                 | All templates                                                         |
| `--wp-path <path>`      | `sync:templates`, `sync:templates:list`          | Local WordPress folder                                                |
| `--wp-cli <path>`       | `sync:templates`, `sync:templates:list`          | Local WP-CLI command                                                  |
| `--verbose`             | `sync:templates`                                 | More output                                                           |

## Theme scripts

A theme made from the basic template also has these `package.json` scripts. Advanced and store have all but `test`; minimal has only `dev`, `build` and `preview`.

| Script             | What it does                                |
| ------------------ | ------------------------------------------- |
| `pnpm dev`         | Dev server                                  |
| `pnpm build`       | Production build                            |
| `pnpm preview`     | Vite's preview server                       |
| `pnpm test`        | Unit tests (Vitest)                         |
| `pnpm review`      | Theme review                                |
| `pnpm lint:css`    | Stylelint                                   |
| `pnpm ai:check`    | Build, then review                          |
| `pnpm ai:setup`    | Write instruction files for AI coding tools |
| `pnpm test:e2e`    | Browser smoke tests against a running site  |
| `pnpm test:visual` | Visual compare against saved baselines      |
