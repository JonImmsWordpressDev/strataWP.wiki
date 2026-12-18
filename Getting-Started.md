# Getting Started

This page takes you from an empty folder to a StrataWP theme running in WordPress. It takes about ten minutes.

## 1. Check your tools

You need these on your computer:

| Tool                   | Version                | Check with           |
| ---------------------- | ---------------------- | -------------------- |
| Node.js                | 22.12 or later         | `node -v`            |
| pnpm                   | 12 recommended         | `pnpm -v`            |
| PHP                    | 8.1 or later           | `php -v`             |
| A local WordPress site | WordPress 6.7 or later | Open it in a browser |

Run the checks in a terminal:

```bash
node -v
pnpm -v
```

You should see `v22.12.0` or higher, and `12.x.x`.

- **No Node.js, or an old one?** Install the LTS version from [nodejs.org](https://nodejs.org/), then open a new terminal.
- **No pnpm?** Run `npm install -g pnpm`. Themes install with pnpm 11 too, but `stratawp doctor` checks for 12.
- **No local WordPress?** [Local](https://localwp.com/) is the easiest choice and includes PHP. MAMP, [wp-env](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/) and Docker also work.

[Composer](https://getcomposer.org/) is optional. You only need it to update StrataWP's PHP core with `composer update` (see [Packages](Packages#stratawpcore)).

## 2. Create a theme

Go to a folder where you keep projects. Do **not** use your WordPress `wp-content/themes` folder: StrataWP links the theme into WordPress for you.

```bash
mkdir -p ~/Projects
cd ~/Projects
npx create-stratawp@latest my-theme
```

It asks a few questions. If you are unsure, pick the first answer.

| Question                                     | What to pick                                                                           |
| -------------------------------------------- | -------------------------------------------------------------------------------------- |
| Theme name, slug, description, author        | Your theme's details. The slug is the folder name.                                     |
| Standard WordPress site or headless?         | **Standard**. Headless is for a separate Next.js front end (see [Headless](Headless)). |
| Starting template                            | **Basic** for most sites. See [Which template?](#which-template) below.                |
| CSS framework                                | Asked for the **Minimal** template only: UnoCSS, Tailwind or plain CSS.                |
| Link this theme to a WordPress installation? | **Yes**, then pick your local site.                                                    |

It copies the template, installs the packages with `pnpm install`, then offers to link the theme. You should see:

```
✔ Theme created successfully!

✓ Linked theme to my-site
...
📦 Next steps:

  cd my-theme
  pnpm dev
```

### Create a theme without questions

Pass flags and `--yes` to skip the questions. `--yes` takes the defaults for anything you leave out, and does not link the theme to WordPress.

```bash
npx create-stratawp@latest my-theme --yes --name "My Theme" --template basic
```

Run `npx create-stratawp@latest --help` for every flag: `--name`, `--slug`, `--description`, `--author`, `--site-type`, `--template`, `--css`, `--skip-install` and `--yes`. Without `--author`, the theme's author is your `git config user.name`, or `Your Name` if git has none.

### Which template?

| Template     | Pick it when                                                  | What you get                                                                                                                                                                                                                           |
| ------------ | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **basic**    | You want a general site or blog. The best place to start.     | 9 templates, about 50 patterns, light and dark sections, design tokens, 2 example blocks                                                                                                                                               |
| **advanced** | You want portfolio, team, testimonial and case-study content. | Extra layouts and blocks, including an Interactivity API example. The content types come from the `strata-advanced-content` plugin, which the installer offers to copy into your site.                                                 |
| **store**    | You run WooCommerce.                                          | Shop, product, cart and checkout templates, plus product blocks                                                                                                                                                                        |
| **minimal**  | You want an empty theme and your own design.                  | A bare theme set up with UnoCSS, Tailwind or plain CSS. It does not include StrataWP core, so it has no dev-server link, components, review or test scripts. WordPress loads the built files: run `pnpm build --watch` while you work. |

## 3. Link the theme to WordPress

If the installer linked the theme, skip this step.

The installer finds sites made with Local and MAMP. For any other setup, make the link yourself. Replace the second path with your site's themes folder:

```bash
ln -s "$(pwd)/my-theme" /path/to/wordpress/wp-content/themes/my-theme
```

You should now see `my-theme` inside `wp-content/themes`.

## 4. Tell WordPress it is a local site

StrataWP only loads files from the dev server when WordPress runs in a **local environment**. Local and wp-env set this for you.

For other setups, open `wp-config.php` and add this line above `/* That's all, stop editing! */`:

```php
define( 'WP_ENVIRONMENT_TYPE', 'local' );
```

Without it, the theme still works, but it uses the last production build instead of the dev server.

## 5. Start the dev server

```bash
cd my-theme
pnpm dev
```

You should see:

```
  VITE v7.3.8  ready in 837 ms

  ➜  Local:   http://localhost:3000/

  ⚡ StrataWP Dev Server Ready!

  WordPress integration active
  Block auto-discovery enabled
  PHP HMR watching for changes
```

Leave this terminal open. Open a second terminal for other commands.

While it runs, the dev server writes its address to `dist/hot`. WordPress reads that file and loads your scripts and styles from `http://localhost:3000`. When you stop the server (Ctrl+C), the file is removed and WordPress goes back to the built files in `dist/`.

## 6. Activate the theme

1. Open your site's admin, for example `http://my-site.local/wp-admin`.
2. Go to **Appearance → Themes**.
3. Find **My Theme** and click **Activate**.
4. Visit the site.

You should see the theme's front page.

## 7. Make a change

1. Open `src/scss/_base.scss`.
2. Change a colour or a size and save.

The browser updates by itself. Edits to PHP files, templates, parts and `theme.json` reload the page too.

## 8. Build for production

```bash
pnpm build
```

You should see `✓ built in …` and `✓ Compiled 2 block(s) into dist/blocks`. The built files go to `dist/`. See [Building and Deploying](Building-and-Deploying) for what to do with them.

## A tour of the theme folder

This is the basic template. Advanced and store have the same shape without `tokens/` and `__tests__/`. Minimal is much smaller.

```
my-theme/
├── functions.php        Theme entry point: loads StrataWP core and lists the theme's components
├── style.css            Theme name, version and requirements (WordPress reads this)
├── theme.json           Colours, fonts, spacing and editor settings
├── tokens/              Design tokens: the source of theme.json's colours, fonts and spacing
├── templates/           Page layouts (front-page.html, single.html, index.html ...)
├── parts/               Template parts (header.html, footer.html)
├── patterns/            Block patterns (*.php)
├── styles/              Style variations
├── src/
│   ├── blocks/          Your custom blocks, one folder each
│   ├── js/main.ts       Front-end script
│   ├── js/editor.ts     Block editor script
│   └── scss/            Styles
├── assets/              Fonts, images and per-block CSS for core blocks
├── inc/                 Your PHP classes (namespace from the slug: my-theme becomes MyTheme\)
├── vendor/stratawp/core StrataWP's PHP core, shipped inside the theme
├── __tests__/           Unit tests (pnpm test)
├── e2e/                 Browser tests: smoke, accessibility and visual
├── vite.config.ts       Build settings
├── composer.json        Requires stratawp/core from Packagist
├── pnpm-workspace.yaml  pnpm settings (which packages may run install scripts)
├── AGENTS.md and .ai/   Instructions for AI coding agents
└── dist/                Build output. Do not edit; it is rebuilt every time.
```

Files you edit most: `src/`, `templates/`, `parts/`, `patterns/`, `tokens/` and `theme.json`.

## The `stratawp` command

Every theme has the StrataWP CLI as a dev dependency, pinned to the version that created the theme. Run it through pnpm from the theme folder:

```bash
pnpm stratawp --help
```

You should see the list of commands, starting with `dev`, `build` and `bundle`. You do not need to install anything globally. [CLI Reference](CLI-Reference) lists every command.

## Next steps

- [Developing](Developing): build your first block, pattern and template.
- [Testing and Quality](Testing-and-Quality): run `pnpm test` and `pnpm review`.
