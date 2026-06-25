# Blocks, Patterns & Design Systems

How to build StrataWP's visual layer: scaffold a custom Gutenberg block, author block patterns, and wire up a Tailwind or UnoCSS design system that maps to WordPress presets.

This page covers the three jobs you do most when shaping how a theme looks: creating **blocks** (interactive, editable units), **patterns** (pre-arranged groups of blocks), and a **design system** (the tokens that keep everything consistent). Every command and file below is taken from the StrataWP source and the bundled `basic-theme` example.

> **Note**
> New to the framework? Start with [Installation & Quick Start](Installation-and-Quick-Start) and skim [Core Concepts](Core-Concepts) first. For the full command list, see the [CLI Reference](CLI-Reference).

## Prerequisites

- A theme created with `npx create-stratawp my-theme` (see [Installation & Quick Start](Installation-and-Quick-Start)).
- Node.js 18+, PHP 8.1+, WordPress 6.7+, and a local WordPress site linked to your theme.
- The dev server running in a separate terminal:

  ```bash
  pnpm dev
  ```

  Keep this terminal open while you work — it powers Hot Module Replacement (HMR) for JS/CSS and PHP hot reload, and it regenerates per-block type definitions on build.

> **Tip**
> All `stratawp …` commands below work from your theme's root. If `stratawp` isn't on your `PATH`, prefix it with `npx` (for example `npx stratawp block:new …`).

---

## 1. Create a custom Gutenberg block

StrataWP blocks live in `src/blocks/<block-name>/`. The `@stratawp/vite-plugin` auto-discovers every `block.json` under `src/blocks/**`, generates the PHP registration for you, and emits a WordPress-compatible asset manifest — so you never hand-write `register_block_type()` calls.

Every block StrataWP generates is **server-rendered**: its front-end markup is produced from PHP at request time via `render.php` (declared as `render` in `block.json`). The generator ships no static `save` component, so block output stays updatable after insertion and can depend on PHP data.

### Step 1 — Generate the block

From your theme root, run:

```bash
stratawp block:new hero --category=design
```

**Options** (from the CLI command definition):

| Option | Values | Default |
| --- | --- | --- |
| `--category` | any block category (e.g. `common`, `design`, `widgets`) | `common` |
| `--styleFramework` | `none` \| `tailwind` \| `unocss` | `none` |

**Expected output** — a new folder with a small, focused file set:

```
src/blocks/hero/
├── block.json    # Block metadata (the source of truth)
├── edit.tsx      # React editor component
├── render.php    # Server-side front-end render
└── style.css     # Front-end + editor styles
```

> **Note**
> `block-attributes.ts` is **not** written by the generator — it is generated **from** `block.json` by `@stratawp/vite-plugin` on the next `pnpm dev`/`pnpm build`. Its header reads "AUTO-GENERATED … do not edit." Edit attributes in `block.json`; the types regenerate on build. The committed copy is verified by the `contracts:types:check` drift gate, so editor types and runtime metadata can never silently diverge.

### Step 2 — Understand the file set

**`block.json`** — the canonical metadata. Note `apiVersion: 3`, a namespaced `name`, and the three `file:` pointers that tie the folder together. The example below is abbreviated; the real `hero/block.json` also carries `description` and `keywords` and a fuller attribute list:

```json
{
  "$schema": "https://schemas.wp.org/trunk/block.json",
  "apiVersion": 3,
  "name": "strata-basic/hero",
  "title": "Hero Section",
  "category": "design",
  "icon": "cover-image",
  "supports": { "align": ["wide", "full"], "html": false },
  "attributes": {
    "title": { "type": "string", "default": "Welcome to StrataWP" },
    "overlayOpacity": { "type": "number", "default": 0.5 }
  },
  "editorScript": "file:./edit.tsx",
  "render": "file:./render.php",
  "style": "file:./style.css"
}
```

**`block-attributes.ts`** — the generated interface that gives you full type safety in the editor:

```ts
export interface HeroAttributes {
  backgroundImage?: string
  buttonText: string
  buttonUrl: string
  description: string
  overlayOpacity: number
  title: string
}
```

**`edit.tsx`** — the editor experience. It imports the generated type and uses standard `@wordpress/*` packages:

```tsx
import { useBlockProps, RichText, InspectorControls } from '@wordpress/block-editor'
import type { BlockEditProps } from '@wordpress/blocks'
import type { HeroAttributes } from './block-attributes'

export default function Edit({ attributes, setAttributes }: BlockEditProps<HeroAttributes>) {
  const blockProps = useBlockProps({ className: 'wp-block-strata-basic-hero' })
  return (
    <div {...blockProps}>
      <RichText
        tagName="h1"
        className="hero-title"
        value={attributes.title}
        onChange={(title) => setAttributes({ title })}
        placeholder="Hero Title..."
      />
    </div>
  )
}
```

**`render.php`** — the front-end output. It reads `$attributes`, escapes everything, and uses `get_block_wrapper_attributes()`:

```php
<?php
$block_title = $attributes['title'] ?? 'Welcome to StrataWP';
$wrapper_attributes = get_block_wrapper_attributes( array(
    'class' => 'wp-block-strata-basic-hero',
) );
?>
<div <?php echo $wrapper_attributes; ?>>
    <h1 class="hero-title"><?php echo esc_html( $block_title ); ?></h1>
</div>
```

> **Warning**
> Always escape dynamic output in `render.php` (`esc_html()`, `esc_url()`, `esc_attr()`). The example blocks do this consistently — follow that pattern.

**`style.css`** — plain CSS scoped to the block's generated class (`.wp-block-strata-basic-hero`). For design-token-driven styling, reference WordPress preset variables (see [section 3](#3-set-up-a-design-system)).

### Step 3 — How auto-registration finds it

You don't register the block manually. With `pnpm dev` (or on `pnpm build`):

1. `@stratawp/vite-plugin` scans `src/blocks/**/block.json`.
2. It generates the PHP `register_block_type()` calls and a WordPress asset manifest (file hashes, CSS dependencies, WP script deps such as `wp-element`/`wp-blocks`, and version strings).
3. The `core` framework's **Blocks** component picks up that generated registration at runtime.
4. The vite-plugin regenerates `block-attributes.ts` from `block.json`.

The net effect: drop a valid `block.json` into a folder under `src/blocks/`, and the block is registered. See [Architecture & Packages](Architecture-and-Packages) for how the vite-plugin and `core` Blocks component fit together.

### Step 4 — The dev loop

1. Make sure `pnpm dev` is running.
2. Open your local WordPress site's block editor and insert your block (search its `title`, e.g. "Hero Section").
3. Edit `edit.tsx`, `style.css`, or `render.php` and save — HMR updates JS/CSS instantly; PHP changes hot-reload without a manual refresh.
4. Change an attribute in `block.json` and rebuild so the types and registration regenerate:

   ```bash
   pnpm build
   ```

5. Before committing, run the quality gates:

   ```bash
   pnpm type-check
   pnpm lint
   ```

> **Tip**
> Browse all of a theme's blocks, components, patterns, and templates in one place with the component explorer — `stratawp explorer`. See [Explore your blocks visually](#explore-your-blocks-visually) below and [Architecture & Packages](Architecture-and-Packages).

**If this fails:**

- *Block doesn't appear in the inserter* — confirm `block.json` is valid JSON and the `name` is namespaced (`vendor/block`). Restart `pnpm dev` so the plugin re-scans `src/blocks/**`.
- *Type errors after editing attributes* — rebuild (`pnpm build`) to regenerate `block-attributes.ts`; don't hand-edit that file.

---

## 2. Add and author block patterns

Patterns are pre-built arrangements of native blocks that authors insert from the editor. They live in `patterns/` as `.php` files with a docblock header. The bundled `basic-theme` ships **50** of them — a great reference library at `examples/basic-theme/patterns/`.

> **Note**
> Authoring guidance — prefer **native blocks** (`wp:paragraph`, `wp:heading`, `wp:group`, `wp:buttons`, etc.) so patterns render WYSIWYG in the editor and stay editable. Reach for `wp:html` only for markup the rich-text editor would otherwise strip.

### Step 1 — Generate a pattern

```bash
stratawp pattern:new hero-banner --category=featured
```

**Expected output:** a new file `patterns/hero-banner.php`.

### Step 2 — Author the pattern

Open `patterns/hero-banner.php`. The header docblock registers it with WordPress; the body is block markup. Here is a real, compact example adapted from the example theme (`examples/basic-theme/patterns/cta-button.php`):

```php
<?php
/**
 * Title: Call-to-action with text, button.
 * Slug: strata-basic/cta-button
 * Categories: call-to-action
 */
?>
<!-- wp:group {"align":"wide","layout":{"type":"flex","justifyContent":"space-between"}} -->
<div class="wp-block-group alignwide">
    <!-- wp:paragraph {"fontSize":"large"} -->
    <p class="has-large-font-size"><?php echo esc_html__( 'Build sophisticated WordPress sites.', 'strata-basic' ); ?></p>
    <!-- /wp:paragraph -->
    <!-- wp:buttons -->
    <div class="wp-block-buttons">
        <!-- wp:button -->
        <div class="wp-block-button"><a class="wp-block-button__link wp-element-button"><?php echo esc_html__( 'Get Started', 'strata-basic' ); ?></a></div>
        <!-- /wp:button -->
    </div>
    <!-- /wp:buttons -->
</div>
<!-- /wp:group -->
```

**Header fields:**

| Field | Purpose |
| --- | --- |
| `Title` | Display name in the pattern inserter |
| `Slug` | Unique `vendor/name` identifier |
| `Categories` | Inserter grouping (e.g. `featured`, `call-to-action`, `header`, `footer`, `posts`) |
| `Description` | Optional summary shown on hover |

> **Tip**
> Because patterns are PHP, you can localize text with `esc_html__( …, 'text-domain' )` and inject runtime values like `get_template_directory_uri()` for asset paths — both used throughout the example patterns.

### Step 3 — Use it and keep existing pages in sync

1. With `pnpm dev` running, open the editor and insert your pattern from the inserter (filter by its category).
2. A pattern is a **template**: once inserted, its evaluated HTML is copied into the page's content. Editing the pattern PHP later does **not** retroactively update pages that already used it — re-insert the pattern (or rebuild that page's content) to pick up changes.

**If this fails:**

- *Pattern not listed* — verify the docblock has a valid `Title` and a unique `Slug`, and that the file is directly inside `patterns/`.
- *Editor shows a "Convert to blocks" / Classic-block fallback* — the markup confused the parser. Avoid bare `<!-- … -->` HTML comments between block delimiters; use `<?php /* … */ ?>` for section notes.

> **Note**
> Explore the example libraries for ready-to-adapt patterns across all three starters — see [Example Themes](Example-Themes). The `store-theme` adds e-commerce patterns (product grids, store CTAs); the `advanced-theme` and `basic-theme` share the Frost pattern set.

---

## 3. Set up a design system

A design system gives you Tailwind CSS or UnoCSS **and** wires its tokens to WordPress's `theme.json` presets, so a single source of truth drives both utility classes and the native block UI (color palette, spacing scale, typography).

### Step 1 — Run the setup command

Pick one framework:

```bash
# Tailwind CSS
stratawp design-system:setup tailwind

# UnoCSS
stratawp design-system:setup unocss
```

The accepted frameworks are exactly `tailwind` and `unocss`; any other value exits with an error.

**What it does:** installs the chosen framework, writes its config file, wires it into `vite.config.ts`, and creates a `design-system.css` entry — syncing utility tokens with `theme.json` so WordPress preset **colors, spacing, and typography** map to your utility classes.

> **Tip**
> You can also opt a single block into utilities at generation time with `stratawp block:new <name> --styleFramework=tailwind` (or `unocss`).

### Step 2 — Understand the `theme.json` preset mapping

WordPress turns each `theme.json` preset into a CSS custom property of the form `--wp--preset--<category>--<slug>`. A `primary` color, for example, becomes `var(--wp--preset--color--primary)`. This is the bridge between your design system and native blocks.

Define presets in `theme.json`:

```json
{
  "settings": {
    "color": {
      "palette": [
        { "slug": "primary", "color": "#0000ff", "name": "Primary" }
      ]
    }
  }
}
```

Then reference the generated variable anywhere — block CSS, patterns, or templates:

```css
.my-element {
  color: var(--wp--preset--color--primary);
}
```

The example theme uses exactly this convention throughout `theme.json` and its patterns (e.g. `var(--wp--preset--color--contrast)`, `var:preset|spacing|large`). Keeping your Tailwind/UnoCSS tokens aligned to these slugs means a color picked in the editor and a utility class resolve to the same value.

| Preset category | `theme.json` location | Generated variable |
| --- | --- | --- |
| Color | `settings.color.palette[].slug` | `--wp--preset--color--<slug>` |
| Spacing | `settings.spacing.spacingSizes[].slug` | `--wp--preset--spacing--<slug>` |
| Typography (font size) | `settings.typography.fontSizes[].slug` | `--wp--preset--font-size--<slug>` |

**If this fails:**

- *Utilities don't reflect editor colors* — confirm the preset `slug`s in `theme.json` match the token names in your framework config, then rebuild (`pnpm build`).
- *Styles missing on the front end* — ensure the framework's stylesheet is imported in your entry and the build completed without errors; check that `pnpm dev`/`pnpm build` finished cleanly.

> **Note**
> The setup wizard during `create-stratawp` also offers a CSS-framework choice up front (vanilla, Tailwind, UnoCSS, Panda). Running `design-system:setup` later is the supported path to add or switch frameworks in an existing theme.

---

## Custom typography & Google Fonts

StrataWP supports three font-loading modes — **Google Fonts API** (default), **Self-Hosted** (recommended for performance and GDPR), and **Disabled** (full manual control). Self-hosting uses `@fontsource` packages, bundles fonts into your build, and eliminates external requests (and the related Lighthouse "network dependency tree" warning).

A quick self-hosted setup looks like:

```bash
pnpm add @fontsource/spectral @fontsource/manrope @fontsource/fira-code
```

…then import the font CSS in `src/scss/_fonts.scss`, declare your CSS variables, add the families to `theme.json`, and select **Self-Hosted** under **Settings → StrataWP Typography** (or force it via the `stratawp_font_loading_mode` filter).

For the complete, step-by-step font guide — including loading-mode trade-offs, programmatic control, and template helpers — see the canonical doc: [docs/fonts.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/fonts.md).

---

## Explore your blocks visually

Once you have blocks and patterns, browse them in the interactive component explorer (a Storybook-style tool tailored to WordPress):

```bash
stratawp explorer
```

It launches on `http://localhost:3000` by default (override with `--port`/`--host`, or pass `--no-open` to skip launching a browser), auto-discovers your blocks, components, patterns, templates, and template parts, and provides live preview with multiple device viewports, real-time attribute controls, and source viewing. `stratawp storybook` is an alias for the same command. See [Architecture & Packages](Architecture-and-Packages) for the explorer's API.

---

## Where to go next

| Goal | Page |
| --- | --- |
| Understand components, hooks, and the runtime | [Core Concepts](Core-Concepts) |
| See where every file lives | [Project Structure](Project-Structure) |
| Full command list and flags | [CLI Reference](CLI-Reference) |
| Compare the three starter themes | [Example Themes](Example-Themes) |
| Test blocks and patterns | [Testing & Quality](Testing-and-Quality) |
| Generate blocks/patterns from an AI agent | [AI, Agent Skills & MCP](AI-Agent-Skills-and-MCP) |

---

> **Note**
> The block-development snippet in the bundled cheat sheet shows an older file layout (`index.tsx`, `save.tsx`, `style.scss`). That snippet is stale: the generator ships **no** static `save` component and emits `edit.tsx`, `render.php`, and `style.css` (plus the build-time `block-attributes.ts`). The layout documented above is the verified, current one — follow it.