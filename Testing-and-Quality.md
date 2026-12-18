# Testing and Quality

A new theme comes with checks that run on your computer and in CI. This page explains each one, from fastest to slowest.

| Command                | What it checks                                   | Needs a running site? |
| ---------------------- | ------------------------------------------------ | --------------------- |
| `pnpm stratawp doctor` | Your tools and theme setup                       | No                    |
| `pnpm test`            | Unit tests for your blocks                       | No                    |
| `pnpm review`          | The WordPress.org theme guidelines (approximate) | No                    |
| `pnpm lint:css`        | Stylesheet rules                                 | No                    |
| `pnpm ai:check`        | A build, then the review                         | No                    |
| `pnpm test:e2e`        | Smoke tests in a real browser                    | Yes                   |
| Accessibility specs    | WCAG 2.1 A and AA with axe                       | Yes                   |
| `pnpm test:visual`     | Screenshots against saved baselines              | Yes                   |

## Check your setup: `doctor`

Run this first when something seems wrong.

```bash
pnpm stratawp doctor
```

You should see a line per check and a summary:

```
✔ Node.js version: 25.1.0 satisfies >=22.12 (StrataWP minimum)
✔ pnpm version: 12.29.0 satisfies >=12 (StrataWP minimum)
✔ style.css headers: Requires PHP 8.1, Requires at least 6.7
✔ StrataWP core: vendor/stratawp/core/autoload.php found
✔ theme.json: valid against the bundled theme.json schema
✔ Production build: dist/.vite/manifest.json found
! WP-CLI: wp was not found or failed: bake and sync need WP-CLI
✔ Sync config: no .stratawp-sync.json

7 passed, 1 warnings, 0 failed
```

A `!` is a warning: you can carry on. A `✖` is a failure, and `doctor` exits with code 1. It also warns about plain-text passwords in your deploy config. Add `--json` for machine-readable output.

## Unit tests: `pnpm test`

```bash
pnpm test
```

You should see:

```
 ✓ __tests__/example-block.test.tsx (8 tests) 26ms

 Test Files  1 passed (1)
      Tests  8 passed (8)
```

The tests run with [Vitest](https://vitest.dev/) in a simulated browser. The example test in `__tests__/example-block.test.tsx` does two things:

- It checks every block in `src/blocks/`: `apiVersion` 3, a valid name, and a `render` or `save`. Add a block and it is tested too, so the count goes up.
- It renders the example blocks' editor components and checks what they show.

To test your own block's editor UI, add a file next to it in `__tests__/`. `@stratawp/testing/vitest` gives you `renderBlockEdit`, `renderBlockSave`, `fireEvent` and WordPress mocks. Copy the patterns in the example test.

`pnpm test` exists in the **basic** template. Advanced and store have every other script on this page but no `test` yet. The minimal template has only `dev`, `build` and `preview`; run the review there with `pnpm stratawp theme:review`.

## Theme review: `pnpm review`

```bash
pnpm review
```

You should see:

```
StrataWP theme review: /path/to/my-theme
Theme type: block (detected)
Core blocks: @wordpress/block-library 10.2.1 (snapshot)

No findings.

0 errors, 0 warnings, 0 infos
```

The review is a set of static checks based on the WordPress.org theme guidelines. It looks at `style.css`, `readme.txt`, the screenshot, escaping, and the block markup in `templates/`, `parts/` and `patterns/`. A misspelled block name or a bad attribute in a template is an error.

- **Errors** make the command fail. Fix them.
- **Warnings** are advice, but a new theme has none, so treat a new one as something to fix.
- Passing is not a guarantee that WordPress.org will accept the theme.

`pnpm review` is the same as `pnpm stratawp theme:review`. Add `--strict` to fail on warnings too (good for CI), or `--json` for a report a script can read.

Before you publish, replace `screenshot.png` with your own 1200 × 900 image.

## Stylesheet rules: `pnpm lint:css`

```bash
pnpm lint:css
```

This runs [Stylelint](https://stylelint.io/) on `src/` with the StrataWP preset. It limits nesting depth and selector specificity, and checks custom property names. No output means no problems.

## The combined gate: `pnpm ai:check`

```bash
pnpm ai:check
```

This builds the theme, then runs the review. It is the check AI coding agents run before they say a change is done, and it works well as a pre-commit or CI step.

## Browser tests

These open your local site in a real browser with [Playwright](https://playwright.dev/). Your WordPress site must be running, with the theme active.

**Step 1. Install the browser once.**

```bash
pnpm exec playwright install chromium
```

**Step 2. Point the tests at your site.** They use `http://localhost:8888` (wp-env's address) unless you set `WP_BASE_URL`.

**Step 3. Run the smoke tests.**

```bash
WP_BASE_URL=http://my-site.local pnpm test:e2e
```

The smoke tests check that pages load, the layout holds, navigation works and assets load. In CI (`CI` set) they run in Chromium, Firefox and WebKit; locally, Chromium only.

If the site is not running you see:

```
Error: StrataWP smoke tests: http://my-site.local is not reachable (fetch failed). Start WordPress first (for example: pnpm exec wp-env start) or set WP_BASE_URL.
```

**Step 4. Run the accessibility tests.**

```bash
WP_BASE_URL=http://my-site.local pnpm exec playwright test --config playwright.a11y.config.ts
```

These run [axe](https://github.com/dequelabs/axe-core) on the front end and fail on any WCAG 2.1 A or AA problem.

## Visual tests (optional)

`pnpm test:visual` takes screenshots and compares them with saved baseline images. It fails when a page changes by more than 1% of its pixels.

Fonts render a little differently on each machine, so record the baselines on the machine that will compare them, usually your CI runner. Until baselines exist, the first run fails. The [visual checks guide](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/ai-tooling.md#screenshots-and-visual-checks) explains how to record them.

## Screenshots

To look at your theme at desktop and phone widths, capture screenshots of a running site:

```bash
pnpm stratawp screenshots --base-url http://my-site.local --routes /,/blog --widths 1280,390
```

The images go to `.stratawp/screenshots/`. By default it captures the front page and a 404 page at 1280 and 390 pixels wide.

## In CI

A simple GitHub Actions job for a theme:

```yaml
name: Theme checks
on: [push, pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 12
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm test
      - run: pnpm lint:css
      - run: pnpm build
      - run: pnpm stratawp theme:review --strict
      - run: pnpm stratawp tokens --check
```

In CI, a colour contrast problem in your design tokens fails `pnpm build`. See [Developing](Developing#design-tokens-and-themejson).
