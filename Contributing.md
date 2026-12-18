# Contributing

This page is for working on StrataWP itself. To build a theme, start at [Getting Started](Getting-Started) instead.

The full guide is [CONTRIBUTING.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/CONTRIBUTING.md) in the repository. This is the short version.

## Set up the repository

You need Node 22.12 or later and pnpm 12.

```bash
git clone https://github.com/JonImmsWordpressDev/strataWP.git
cd strataWP
pnpm install
pnpm build
```

## Make a change

1. Create a branch.
2. Make your change in the source: `packages/*/src`, `examples/`, or `plugins/`.
3. Run the checks:

   ```bash
   pnpm lint
   pnpm format:check
   pnpm typecheck
   pnpm test
   pnpm review
   ```

   `pnpm ai:check` runs all five. `pnpm review` must report 0 errors and 0 warnings for every example and template.

4. If you changed a published package, add a changeset that describes it:

   ```bash
   pnpm changeset
   ```

5. Open a pull request.

## Things to know

- **Use pnpm only.** Not npm or yarn.
- **The theme templates come from `examples/`.** Edit the example theme, then run `pnpm --filter @stratawp/cli sync:templates`. CI fails when a template differs from its example.
- **Core is mirrored.** `packages/core` is published to the read-only `stratawp-core` repository on every release tag, and Packagist reads it from there.
- **Browser tests need wp-env.** Start it with `pnpm exec wp-env start`. Then `pnpm test:e2e` runs the accessibility tests and `pnpm test:smoke` the smoke tests.
- **AI agents** start at [AGENTS.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/AGENTS.md), and `CLAUDE.md` is the detailed map of the repository.

## Releases

Maintainers release with [Changesets](https://github.com/changesets/changesets). Pushing a `v*` tag publishes the npm packages (through npm trusted publishing) and the core mirror.
