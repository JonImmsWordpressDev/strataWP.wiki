# Example Themes

> Three reference themes ship inside the StrataWP monorepo — **Basic**, **Advanced**, and **Store**. Each is a complete Block Theme (FSE) you can run locally, study, or fork as a starting point.

StrataWP bundles three reference themes under [`examples/`](https://github.com/JonImmsWordpressDev/strataWP/tree/main/examples). All three share the same modern foundation — the [Frost](https://frostwp.com/) design system (by WP Engine, GPL), TypeScript + Vite with Hot Module Replacement (HMR) and PHP hot reload, `theme.json` v3 global styles, and WCAG 2.1 accessibility — and differ in scope and audience.

For framework background see [Core Concepts](Core-Concepts); to scaffold your *own* theme from scratch instead of copying an example, see [Installation & Quick Start](Installation-and-Quick-Start).

## Which one should I start from?

| Theme | Best for | Templates | Patterns | Extra requirement |
|---|---|---|---|---|
| **Basic** | Blogs, business sites, portfolios, learning StrataWP | 9 | 50+ | None |
| **Advanced** | Complex sites, agencies, production use | 9 | 50+ | None |
| **Store** | E-commerce / WooCommerce sites | 13 | 50+ | WooCommerce 8.0+ |

> **Tip**
> If you are new to StrataWP, start with **Basic** — it is the leanest, fully-featured reference. Reach for **Advanced** when you need Custom Post Types and richer layout tooling, and **Store** only when you are building a WooCommerce shop.

## Prerequisites (all themes)

Before running any example, make sure you have:

- **PHP** 8.1 or higher
- **WordPress** 6.7 or higher
- **Node.js** 18 or higher
- **Composer**
- **pnpm** (recommended) or npm
- A local WordPress install (Local, MAMP, Docker, etc.)
- The **Store** theme additionally requires the **WooCommerce** plugin (8.0+)

The examples are part of the monorepo, so you install dependencies **once at the repo root**, then run the individual theme. The steps below assume you have cloned the repository and symlinked (or installed) the theme into your WordPress `wp-content/themes/` directory. Full per-theme installation instructions live in each theme's README, linked in its section.

---

## Basic Theme

A professional Block Theme (FSE) on the Frost design system, designed to showcase the framework with minimal moving parts.

**Read the full README:** [examples/basic-theme/README.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/basic-theme/README.md)

### Who it's for

Blogs, business sites, portfolios, and developers learning StrataWP.

### Headline features

- Frost design system with **50+ patterns** and light/dark mode variants
- Custom typography control (recommended pairings *or* any Google Font, with font-weight selection 100–900) under **Settings → StrataWP Typography**
- Full Site Editing via the visual Site Editor and `theme.json` v3 global styles
- TypeScript + Vite with HMR and PHP hot reload
- Modular SCSS architecture and custom Gutenberg blocks
- WCAG 2.1 compliant (ARIA labels, keyboard navigation, 48px touch targets)

### What's included

| Area | Contents |
|---|---|
| **Templates (9)** | Home, Index (blog), Single, Page, Archive, Search, 404, Blank (no header/footer), No Title |
| **Template parts** | Header, Footer (each references a pattern) |
| **Patterns (50+)** | Headers, footers (default/mega/stacked/three-columns), heroes, CTAs, content boxes, portfolio, posts (grid/list), testimonials, pricing tables, team, and complete page patterns — many with dark variants |
| **Blocks** | Custom Gutenberg blocks under `src/blocks/` |

### Run it locally

> **Prerequisites:** repo cloned, dependencies installed at the root (`composer install && pnpm install`), and the theme symlinked/installed and activated in WordPress. See the [theme README](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/basic-theme/README.md#installation) for the symlink setup.

1. From the repository root, change into the theme directory:

   ```bash
   cd examples/basic-theme
   ```

2. Start the dev server with HMR (it serves on **http://localhost:3000**):

   ```bash
   pnpm dev
   ```

3. Visit your local WordPress site in the browser. With the theme active, edits to SCSS, TypeScript, and PHP hot-reload automatically.

To produce optimized assets instead, run:

```bash
pnpm build
```

> **If `pnpm dev` fails:** confirm you ran `pnpm install` at the repo **root** (the examples share the workspace), and that you are inside `examples/basic-theme`. If port 3000 is taken, run `pnpm dev --port 3001`. See [FAQ & Troubleshooting](FAQ-and-Troubleshooting).

---

## Advanced Theme

The same Frost / Vite / TypeScript foundation as Basic, extended with Custom Post Types and richer layout tooling for complex, production sites.

**Read the full README:** [examples/advanced-theme/README.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/advanced-theme/README.md)

### Who it's for

Complex sites, agencies, and production use.

### Headline features

- Everything in the Basic theme — Frost design system, **50+ patterns**, light/dark variants, fluid typography
- **Four Custom Post Types** — Portfolio, Team, Testimonials, and Case Studies — registered in [`inc/Components/CustomPostTypes.php`](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/advanced-theme/inc/Components/CustomPostTypes.php)
- Custom blocks including **Portfolio Grid** and **Team Members** (under `src/blocks/`)
- An **Advanced Layouts** component and a **Meta Boxes** system (`inc/Components/AdvancedLayouts.php`, `inc/Components/MetaBoxes.php`)
- TypeScript + Vite with HMR and PHP hot reload
- Full Site Editing via `theme.json` v3, custom typography control, modular SCSS
- WCAG 2.1 compliant

### What's included

| Area | Contents |
|---|---|
| **Templates (9)** | Home, Index (blog), Single, Page, Archive, Search, 404, Blank, No Title |
| **Template parts** | Header, Footer |
| **Patterns (50+)** | Same Frost pattern library as Basic (headers, footers, heroes, CTAs, content, testimonials, pricing, team, page patterns), many with dark variants |
| **Blocks** | Custom Gutenberg blocks under `src/blocks/`, including `portfolio-grid` and `team-members` |
| **Components** | Custom Post Types, Advanced Layouts, and Meta Boxes under `inc/Components/` |

### Run it locally

> **Prerequisites:** same as the Basic theme — repo cloned, root dependencies installed, theme symlinked/installed and activated. See the [theme README](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/advanced-theme/README.md#installation).

1. Change into the theme directory:

   ```bash
   cd examples/advanced-theme
   ```

2. Start the dev server:

   ```bash
   pnpm dev
   ```

3. Open your local WordPress site. HMR and PHP hot reload are active.

Build production assets with:

```bash
pnpm build
```

---

## Store Theme

An e-commerce Block Theme (FSE) on the Frost design system with WooCommerce integration.

**Read the full README:** [examples/store-theme/README.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/store-theme/README.md)

### Who it's for

Product-based businesses, digital goods, and WooCommerce sites.

### Headline features

- Full WooCommerce compatibility with custom styling — shop/product archive, single product, cart, and checkout templates
- **50+ patterns**: the Frost library plus store-specific `product-*` and `shop-*` patterns (product grids, featured products, product categories, shopping cart, checkout flow, product CTAs)
- Store blocks including **Featured Products** and **Product Categories** (under `src/blocks/`)
- Product-showcase features: galleries with thumbnails, related products, upsells/cross-sells, reviews and ratings, stock indicators, and sale badges
- WooCommerce-specific SCSS (`src/scss/_woocommerce.scss`)
- TypeScript + Vite with HMR and PHP hot reload; `theme.json` v3 global styles
- WCAG 2.1 compliant, including a screen-reader-optimized checkout flow

### What's included

| Area | Contents |
|---|---|
| **Templates (13)** | Home, Archive Product (shop), Single Product, Page Cart, Page Checkout, Index (blog), Single post, Page, Archive, Search, 404, Blank, No Title |
| **Template parts** | Header (with cart icon), Footer |
| **Patterns (50+)** | Frost patterns plus `product-*` and `shop-*` store patterns |
| **Blocks** | Custom Gutenberg blocks under `src/blocks/`, including `featured-products` and `product-categories` |
| **Store styles** | `src/scss/_woocommerce.scss` |

> **Note**
> WooCommerce product/category and checkout pages render through WooCommerce's own template hierarchy and shortcodes; the cart and checkout pages in this theme are provided as `page-cart.html` and `page-checkout.html`.

### Run it locally

> **Warning**
> The Store theme **requires the WooCommerce plugin (8.0+)**. Install and activate it before activating the theme, or the WooCommerce pages will not render.

1. Install WooCommerce (via WP-CLI, or **Plugins → Add New** in the admin):

   ```bash
   wp plugin install woocommerce --activate
   ```

2. With the theme symlinked/installed and activated (see the [theme README](https://github.com/JonImmsWordpressDev/strataWP/blob/main/examples/store-theme/README.md#installation)), change into the theme directory:

   ```bash
   cd examples/store-theme
   ```

3. Start the dev server:

   ```bash
   pnpm dev
   ```

4. Open your local WordPress site. Then run the **WooCommerce → Home** setup wizard and verify the Cart and Checkout pages under **WooCommerce → Settings → Advanced**.

Build production assets with:

```bash
pnpm build
```

> **Note**
> The Store theme's README documents recommended companion plugins (WooCommerce Blocks, an SEO plugin such as Yoast SEO or Rank Math, and a payment gateway). See [Blocks, Patterns & Design Systems](Blocks-Patterns-and-Design-Systems) for how these blocks and patterns are structured.

---

## Next steps

- **Build your own theme:** [Installation & Quick Start](Installation-and-Quick-Start)
- **Understand the architecture:** [Core Concepts](Core-Concepts) and [Architecture & Packages](Architecture-and-Packages)
- **Generate blocks, patterns, and templates:** [CLI Reference](CLI-Reference) and [Blocks, Patterns & Design Systems](Blocks-Patterns-and-Design-Systems)
- **Browse components interactively:** the StrataWP component explorer, covered in [Architecture & Packages](Architecture-and-Packages)