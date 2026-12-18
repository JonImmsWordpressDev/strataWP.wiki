# StrataWP

StrataWP is a framework for building WordPress **block themes**. A block theme is a theme made of blocks, templates and a `theme.json` file, which people can edit in the WordPress Site Editor.

With StrataWP you:

- create a working theme with one command;
- write custom blocks in TypeScript, with live reload while you work;
- check the theme against the WordPress.org guidelines;
- build a production zip, or deploy straight to a server.

These docs are for StrataWP **3.0.1**.

## Where to start

**New to StrataWP?** Read these in order:

1. [Getting Started](Getting-Started): install the tools, create a theme and see it in WordPress.
2. [Developing](Developing): make blocks, patterns, template parts and templates.
3. [Testing and Quality](Testing-and-Quality): check your theme before you ship it.
4. [Building and Deploying](Building-and-Deploying): get the theme onto a live site.

**Coming from StrataWP 2.x?** Start with [Upgrading from 2.x](Upgrading-from-2.x).

**Stuck?** See [Troubleshooting](Troubleshooting), or run `pnpm stratawp doctor` in your theme folder.

## All pages

| Page                                               | What it covers                                                                        |
| -------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Getting Started](Getting-Started)                 | Requirements, creating a theme, linking it to WordPress, folder tour                  |
| [Developing](Developing)                           | Dev server, styles, blocks, patterns, parts, templates, design tokens, PHP components |
| [Testing and Quality](Testing-and-Quality)         | Unit tests, theme review, Stylelint, browser tests, `doctor`                          |
| [Site Editor and Bake](Site-Editor-and-Bake)       | Bring Site Editor changes back into your theme files                                  |
| [Building and Deploying](Building-and-Deploying)   | Production builds, zips, `stratawp deploy`, rollback, theme updates                   |
| [Database Sync](Database-Sync)                     | Copy a database between your computer and a server                                    |
| [Upgrading from 2.x](Upgrading-from-2.x)           | Move a 2.x theme to 3.0, step by step                                                 |
| [CLI Reference](CLI-Reference)                     | Every `stratawp` command and its flags                                                |
| [Troubleshooting](Troubleshooting)                 | Common problems and how to fix them                                                   |
| [Packages](Packages)                               | What each StrataWP package does, and current versions                                 |
| [Headless](Headless)                               | Use WordPress as the CMS behind a Next.js site                                        |
| [AI-Assisted Development](AI-Assisted-Development) | Working with AI coding agents in a StrataWP theme                                     |
| [Contributing](Contributing)                       | Work on StrataWP itself                                                               |

## Words used in these docs

- **Block theme:** a WordPress theme built from blocks, HTML templates and `theme.json`. It works with the Site Editor. StrataWP only makes block themes.
- **Site Editor:** the WordPress screen (**Appearance → Editor**) where people edit templates, template parts and styles.
- **Template:** a whole-page layout, such as the single post page. Stored in `templates/*.html`.
- **Template part:** a reusable piece of a template, such as the header. Stored in `parts/*.html`.
- **Pattern:** a ready-made group of blocks that editors can insert. Stored in `patterns/*.php`.
- **`theme.json`:** the file that sets the theme's colours, fonts, spacing and editor options.
- **Dev server:** a local program (Vite) that rebuilds your code and reloads the browser when you save.
- **CLI:** the `stratawp` command you run in a terminal.
