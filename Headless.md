# Headless

In a **headless** site, WordPress only stores and edits content. A separate front end, here a [Next.js](https://nextjs.org/) app, fetches the content over the REST API and renders the public site.

Choose headless only if you need a JavaScript front end. For most sites, a standard block theme is simpler and faster to build.

## What you get

`create-stratawp` with the **Headless** site type makes two folders side by side:

| Folder               | What it is                                                                                                                                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `my-theme/`          | The WordPress theme (basic or advanced template), used as the CMS. It includes the `Headless` component, which handles draft previews and publish webhooks.                                                         |
| `my-theme-frontend/` | A Next.js app built on `@stratawp/headless`. It renders pages and posts, shows draft previews, rebuilds pages when content is published, serves `sitemap.xml` and `robots.txt`, and uses the theme's design tokens. |

## Create a headless site

```bash
npx create-stratawp@latest my-theme --site-type headless
```

You should see `🌐 Headless frontend:` in the next steps. (This needs `create-stratawp` 3.0.2 or later; 3.0.1 could not create the frontend when run through `npx`.)

## Run it

1. Start the theme as usual (see [Getting Started](Getting-Started)), activate it, and build it once with `pnpm build` so `dist/tokens.css` exists.
2. Set up the front end:

   ```bash
   cd my-theme-frontend
   cp .env.example .env.local
   ```

   In `.env.local`, set `WORDPRESS_URL` to your local site and choose a long random shared secret.

3. In the WordPress site's `wp-config.php`, point the theme at the front end, with the same secret:

   ```php
   define( 'STRATAWP_HEADLESS_FRONTEND_URL', 'http://localhost:3001' );
   define( 'STRATAWP_HEADLESS_SECRET', 'the same long random string as in .env.local' );
   ```

4. Copy the design tokens and start the app:

   ```bash
   pnpm tokens
   pnpm dev -p 3001
   ```

5. Open `http://localhost:3001`. You should see your posts.

Draft previews also need a WordPress application password. The front end's own `README.md` explains that, and how to map blocks to your own React components.

## Use the client in another app

`@stratawp/headless` works in any React or Node app:

```bash
pnpm add @stratawp/headless
```

It has a typed REST API client (`WordPressClient`), React hooks (`usePosts`, `usePost`, `usePages`, `useCategories`) and Next.js helpers. See the [package README](https://github.com/JonImmsWordpressDev/strataWP/blob/main/packages/headless/README.md).
