# Troubleshooting

Start here when something goes wrong. First, run this in your theme folder:

```bash
pnpm stratawp doctor
```

It checks your Node and pnpm versions, the theme's headers, StrataWP core, `theme.json`, the build, WP-CLI and your deploy config, and says what to fix.

## Installing

### `ERR_PNPM_IGNORED_BUILDS` during install

pnpm 11 and later refuse packages that run install scripts unless the theme lists them. New themes ship a `pnpm-workspace.yaml` that does this. An older theme needs one: copy it from [Upgrading from 2.x](Upgrading-from-2.x#step-2-add-pnpm-workspaceyaml).

### "Unsupported engine" or Node errors

StrataWP needs Node 22.12 or later. Check with `node -v`, and install a newer LTS from [nodejs.org](https://nodejs.org/).

### `command not found: stratawp`

The CLI is installed inside each theme, not globally. Run it through pnpm from the theme folder:

```bash
pnpm install
pnpm stratawp --help
```

### Headless setup fails with `ENOENT … -frontend/package.json`

In `create-stratawp` 3.0.1, choosing **Headless** fails when the installer runs through `npx`:

```
✖ Failed to create theme
[Error: ENOENT: no such file or directory, open '…/my-theme-frontend/package.json']
```

The standard site type is not affected. Until a fix is released, see [Headless](Headless) for the workaround.

## WordPress and the dev server

### The theme is not in Appearance → Themes

The theme is not linked into WordPress. Link it (use your own themes path):

```bash
ln -s "$(pwd)" /path/to/wordpress/wp-content/themes/my-theme
```

Run this from inside the theme folder.

### The page does not update when I save

Check these in order:

1. **Is `pnpm dev` running?** It must stay open in a terminal.
2. **Is the site local?** WordPress only uses the dev server when `WP_ENVIRONMENT_TYPE` is `local`. Add `define( 'WP_ENVIRONMENT_TYPE', 'local' );` to `wp-config.php` if your setup does not set it. Local and wp-env do.
3. **Is there a `dist/hot` file?** `pnpm dev` writes it at start and removes it on exit. If it is missing while the server runs, restart `pnpm dev`.
4. **Is the theme the active one?** And is it the copy you are editing (check the link in `wp-content/themes`)?

### `Port 3000 is already in use`

Another program has the port. Stop it, or use another port:

```bash
pnpm dev --port 3001
```

WordPress follows the new port automatically through `dist/hot`.

### `[stratawp] server.cors is true …`

Your `vite.config.ts` still has `cors: true` from StrataWP 2.x. Remove it. See [Upgrading from 2.x](Upgrading-from-2.x#step-6-fix-viteconfigts).

### Warnings you can ignore

These appear in a new theme and do no harm:

- `Failed to resolve dependency: @wordpress/data, present in client 'optimizeDeps.include'` when `pnpm dev` starts.
- `(!) The public directory feature may not work correctly. outDir … and publicDir … are not separate folders.` when you build a second time.

### The site shows a fatal error about `ConditionalStyles`

The class was removed in 3.0. Delete `use StrataWP\Components\ConditionalStyles;` and `new ConditionalStyles(),` from `functions.php`.

## Blocks

### My new block is not in the inserter

1. Make sure `pnpm dev` is running, or run `pnpm build`. Blocks are registered from `dist/blocks/`, not `src/`.
2. Look in the dev server terminal for `✗ Block build failed` or `Failed to parse block.json`.
3. Reload the editor. The block is listed under the `category` in its `block.json`.

### `Block "…" already exists`

`block:new` never overwrites a block. Pick another name, or add `--force` to replace it.

### The block shows "This block has encountered an error" or "unexpected content"

For a **static** block (`save.tsx`), changing the saved markup breaks blocks already in posts. Add a [block deprecation](https://developer.wordpress.org/block-editor/reference-guides/block-api/block-deprecation/), or use a dynamic block (`render.php`), which has no saved markup to break.

## Checks

### `pnpm review` reports errors

Each finding names a rule (such as `THEME-015`), the file and the line. Fix it and run the review again. For example, THEME-015 means a block name or attribute in a template, part or pattern is wrong.

### The build fails on colour contrast in CI

A colour pair in your design tokens is below WCAG AA. The message names the pair and its ratio. Fix the colours in `tokens/color.json`. To report it as a warning instead, set `STRATAWP_CONTRAST=warn` in the CI job.

### `pnpm test:e2e` says the site "is not reachable"

The tests use `http://localhost:8888` unless you set `WP_BASE_URL`. Start your site, then:

```bash
WP_BASE_URL=http://my-site.local pnpm test:e2e
```

### "Could not start Chromium" or "Executable doesn't exist"

Install the test browser once:

```bash
pnpm exec playwright install chromium
```

## Deploying

### `doctor` warns about deploy config permissions or plain-text secrets

Make the file readable by you only:

```bash
chmod 600 ~/.stratawp/deploy-config.json
```

Move passwords into `.env` and reference them as `${NAME}`. See [Building and Deploying](Building-and-Deploying#step-1-set-up-an-environment).

### The connection is refused with a host key fingerprint

StrataWP checks SSH host keys like `ssh` does. For a new server, run `pnpm stratawp deploy:setup` for that environment and trust the key, after comparing the fingerprint with the one your host publishes. If the key **changed**, confirm with your host, then remove the old entry with `ssh-keygen -R <host>`.

### A deploy uploads too few files

The server was changed outside StrataWP, so the record of the last deploy is out of date. Upload everything once:

```bash
pnpm stratawp deploy production --fresh
```

### The live site ignores a template I deployed

The site has its own copy of that template from the Site Editor, and that copy wins. Find it with:

```bash
pnpm stratawp bake:plan production
```

Then follow [Site Editor and Bake](Site-Editor-and-Bake).

## Still stuck?

[Open an issue](https://github.com/JonImmsWordpressDev/strataWP/issues) with the command you ran, its full output, and the output of `pnpm stratawp doctor`.
