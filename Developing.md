# Developing

This page shows the everyday work in a StrataWP theme: styles, scripts, blocks, patterns, template parts, templates, design tokens and PHP components.

Run every command from your theme folder. Keep `pnpm dev` running in its own terminal while you work.

## The dev loop

1. Start the dev server: `pnpm dev`.
2. Edit a file and save.
3. The browser updates by itself.

| You edit                                        | What happens                                          |
| ----------------------------------------------- | ----------------------------------------------------- |
| `src/scss/*`, `src/js/main.ts`                  | Styles and scripts update in place, without a reload. |
| `src/blocks/*`                                  | The blocks rebuild, then the page reloads.            |
| PHP files, `templates/`, `parts/`, `theme.json` | The page reloads.                                     |
| `tokens/*.json`                                 | `theme.json` is regenerated, then the page reloads.   |

WordPress uses the dev server only when the site is local (`WP_ENVIRONMENT_TYPE` is `local`) and `pnpm dev` is running. Otherwise it uses the files in `dist/` from your last `pnpm build`. See [Getting Started](Getting-Started#4-tell-wordpress-it-is-a-local-site).

## Styles and scripts

| File                                 | Loaded on                                                 | Notes                                                                                                                |
| ------------------------------------ | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `src/js/main.ts`                     | The front end                                             | Loaded as a JavaScript module, so you can `import` npm packages and use `import()`. It imports `src/scss/main.scss`. |
| `src/js/editor.ts`                   | The block editor only                                     | It imports `src/scss/editor.scss`.                                                                                   |
| `src/scss/*.scss`                    | Through the two files above                               | Split into partials such as `_base.scss` and `_typography.scss`.                                                     |
| `assets/css/blocks/core/<block>.css` | Only on pages that use that core block, in the editor too | For example `navigation.css` styles `core/navigation`.                                                               |

To style a core block, create a file named after it. This one loads only where a Quote block appears:

```bash
mkdir -p assets/css/blocks/core
printf '.wp-block-quote {\n  border-inline-start-width: 4px;\n}\n' > assets/css/blocks/core/quote.css
```

## Blocks

A block lives in `src/blocks/<name>/`. StrataWP finds every `block.json` there, builds the block into `dist/blocks/<name>/` and registers it with WordPress. You never register blocks by hand.

By default a new block is **dynamic**: the editor UI is TypeScript (`edit.tsx`), and the page output comes from PHP (`render.php`). Dynamic blocks are easy to change later, because WordPress renders them fresh on every page view.

### Example: a testimonial block

This builds a block with a quote and a name.

**Step 1. Create the block.**

```bash
pnpm stratawp block:new testimonial
```

You should see:

```
✔ Block "testimonial" created!

📁 Files created:
  src/blocks/testimonial/block.json
  src/blocks/testimonial/index.tsx
  src/blocks/testimonial/edit.tsx
  src/blocks/testimonial/render.php
  src/blocks/testimonial/style.css
```

The block's name is `my-theme/testimonial`. The part before the slash comes from the `Text Domain` in `style.css`.

**Step 2. Describe the block in `block.json`.** The `attributes` are the values the block saves.

```json
{
  "$schema": "https://schemas.wp.org/trunk/block.json",
  "apiVersion": 3,
  "name": "my-theme/testimonial",
  "title": "Testimonial",
  "category": "text",
  "icon": "format-quote",
  "description": "A customer quote with the person's name.",
  "supports": {
    "html": false,
    "align": true
  },
  "attributes": {
    "quote": { "type": "string", "default": "" },
    "author": { "type": "string", "default": "" }
  },
  "editorScript": "file:./index.tsx",
  "render": "file:./render.php",
  "style": "file:./style.css"
}
```

**Step 3. Build the editor UI in `edit.tsx`.**

```tsx
import { useBlockProps, RichText } from '@wordpress/block-editor'
import { __ } from '@wordpress/i18n'
import type { BlockEditProps } from '@wordpress/blocks'
// Generated from block.json by the Vite plugin when the dev server or a build runs.
import type { TestimonialAttributes } from './block-attributes'

export default function Edit({ attributes, setAttributes }: BlockEditProps<TestimonialAttributes>) {
  const blockProps = useBlockProps()

  return (
    <figure {...blockProps}>
      <RichText
        tagName="blockquote"
        value={attributes.quote}
        onChange={(quote) => setAttributes({ quote })}
        placeholder={__('What did they say?', 'my-theme')}
      />
      <RichText
        tagName="figcaption"
        value={attributes.author}
        onChange={(author) => setAttributes({ author })}
        placeholder={__('Who said it?', 'my-theme')}
      />
    </figure>
  )
}
```

You do not write `block-attributes.ts`. The Vite plugin writes it from `block.json`, so the attribute types always match.

**Step 4. Write the page output in `render.php`.** WordPress passes the saved values in `$attributes`. Escape everything you print.

```php
<?php
/**
 * Testimonial block: front-end output.
 *
 * @package MyTheme
 * @var array $attributes Block attributes from block.json.
 */

$quote  = $attributes['quote'] ?? '';
$author = $attributes['author'] ?? '';

if ( '' === $quote ) {
	return;
}
?>
<figure <?php echo get_block_wrapper_attributes(); // phpcs:ignore WordPress.Security.EscapeOutput.OutputNotEscaped ?>>
	<blockquote><?php echo wp_kses_post( $quote ); ?></blockquote>
	<?php if ( $author ) : ?>
		<figcaption><?php echo wp_kses_post( $author ); ?></figcaption>
	<?php endif; ?>
</figure>
```

**Step 5. Style it in `style.css`.** This file loads in the editor and on the front end.

```css
.wp-block-my-theme-testimonial {
  margin: 0;
  padding: 1.5rem;
  border-inline-start: 4px solid currentcolor;
}

.wp-block-my-theme-testimonial blockquote {
  margin: 0 0 0.75rem;
  font-size: 1.25rem;
}

.wp-block-my-theme-testimonial figcaption {
  font-weight: 600;
}
```

**Step 6. Try it.**

1. With `pnpm dev` running, save the files. You should see `⚒️  Blocks rebuilt, reloading...` in the dev server terminal.
2. In WordPress, edit a page and add the **Testimonial** block.
3. Type a quote and a name, save, and view the page.

**Step 7. Check it.**

```bash
pnpm test
pnpm review
```

`pnpm test` checks that every block has `apiVersion` 3, a valid name, and a `render` or `save`. `pnpm review` should end with `0 errors, 0 warnings, 0 infos`.

### Other kinds of block

| Command                                         | What you get                                                                                                                                                                                                                     |
| ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm stratawp block:new notice --static`       | A **static** block: `save.tsx` writes the HTML into the post, and there is no `render.php`. Use it for content that never needs PHP. Changing its markup later needs a block deprecation.                                        |
| `pnpm stratawp block:new faq --interactive`     | A dynamic block with a `view.ts` store for the WordPress [Interactivity API](https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/) (`viewScriptModule`), and `data-wp-*` directives in `render.php`. |
| `pnpm stratawp block:new slider --view-script`  | A dynamic block with a classic front-end script, `view.ts` (`viewScript`).                                                                                                                                                       |
| `pnpm stratawp block:new card --js`             | The same block in plain JavaScript (`index.js`, `edit.jsx`) instead of TypeScript.                                                                                                                                               |
| `pnpm stratawp block:new card --category media` | Sets the block's inserter category.                                                                                                                                                                                              |

`--interactive` cannot be combined with `--static` or `--view-script`.

`block:new` never overwrites a block. If the folder exists, it writes nothing and exits with code 1. Add `--force` to replace it.

## Patterns

A pattern is a ready-made group of blocks that editors insert from the block inserter. Each one is a PHP file in `patterns/`.

**Step 1. Create `patterns/testimonial-section.php`:**

```php
<?php
/**
 * Title: Testimonial section
 * Slug: my-theme/testimonial-section
 * Categories: testimonials
 * Description: A heading and a customer quote.
 */
?>
<!-- wp:group {"align":"wide","layout":{"type":"constrained"}} -->
<div class="wp-block-group alignwide">
	<!-- wp:heading {"textAlign":"center"} -->
	<h2 class="wp-block-heading has-text-align-center"><?php echo esc_html__( 'What our customers say', 'my-theme' ); ?></h2>
	<!-- /wp:heading -->

	<!-- wp:my-theme/testimonial {"quote":"StrataWP saved us a week.","author":"Sam Lee"} /-->
</div>
<!-- /wp:group -->
```

**Step 2. Insert it.** In the editor, open the inserter, choose **Patterns**, then **Testimonials**.

Tips for patterns:

- Build with native blocks (`wp:group`, `wp:heading`, `wp:paragraph`, `wp:image`). They stay editable and look right in the editor. Use `wp:html` only for markup no block can produce.
- Never put a plain HTML comment (`<!-- note -->`) between blocks. The editor turns it into a Classic block. Use `<?php /* note */ ?>` instead.
- The `Slug` must start with your theme's text domain, such as `my-theme/`. `pnpm review` checks this, and checks every block name and attribute in the file.
- A pattern is copied into the page when it is inserted. Editing the file later does not change pages that already use it.
- By default editors only see your theme's patterns. To bring back the WordPress core patterns, add this to `functions.php`:

  ```php
  add_filter( 'stratawp_theme_patterns_only', '__return_false' );
  ```

## Template parts

A template part is a reusable piece of a page, such as a header or footer. It lives in `parts/` and is registered in `theme.json`.

```bash
pnpm stratawp part:new announcement --type=header
```

You should see:

```
✔ Created parts/announcement.html
...
  Registered in theme.json templateParts
  Next: Use in templates with <!-- wp:template-part {"slug":"announcement"} /-->
```

`--type` sets the area: `header` and `footer` go in those areas; `sidebar`, `content` and `custom` go in the general area. To show the part, add the line the command printed to a template.

## Templates

A template is a whole-page layout in `templates/`. WordPress picks one by its file name, following the [template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/):

| File                                      | Used for                                             |
| ----------------------------------------- | ---------------------------------------------------- |
| `front-page.html`                         | The front page                                       |
| `index.html`                              | The posts page, and the fallback for everything else |
| `single.html`                             | One post                                             |
| `page.html`                               | One page                                             |
| `page-about.html`                         | Only the page with the slug `about`                  |
| `archive.html`, `search.html`, `404.html` | Archives, search results, not found                  |

Create one with:

```bash
pnpm stratawp template:new page-about --type=page
```

You should see `✔ Created templates/page-about.html`. It has the header, the page title and content, and the footer. Edit it to add blocks.

To make a template that editors **choose** from the Template panel instead, give it any name (for example `pnpm stratawp template:new landing`), then add it to `customTemplates` in `theme.json`:

```json
"customTemplates": [
  { "name": "landing", "title": "Landing", "postTypes": ["page"] }
]
```

## Design tokens and `theme.json`

`theme.json` sets the colours, fonts and spacing editors can pick. In the basic template, six of its lists come from **design tokens** in `tokens/`:

| Token file               | Fills in `theme.json`                              |
| ------------------------ | -------------------------------------------------- |
| `tokens/color.json`      | `settings.color.palette`                           |
| `tokens/gradient.json`   | `settings.color.gradients`                         |
| `tokens/shadow.json`     | `settings.shadow.presets`                          |
| `tokens/typography.json` | `settings.typography.fontSizes` and `fontFamilies` |
| `tokens/spacing.json`    | `settings.spacing.spacingSizes`                    |

The files use the W3C design tokens format, which tools like Tokens Studio can open. Edit those lists in the token files, not in `theme.json`: the next build overwrites them. Everything else in `theme.json` is yours to edit.

**Example: change the primary colour.**

1. In `tokens/color.json`, change the `primary` value:

   ```json
   "primary": {
     "$value": "#1d4ed8",
     "$description": "Primary"
   },
   ```

2. Regenerate `theme.json`. With `pnpm dev` running this happens when you save. Otherwise run:

   ```bash
   pnpm stratawp tokens
   ```

   You should see:

   ```
     updated settings.color.palette
   Wrote theme.json, dist/tokens.css from tokens/ (5 files).
   ```

3. Check that `theme.json` matches the tokens (useful in CI):

   ```bash
   pnpm stratawp tokens --check
   ```

   You should see `theme.json matches tokens/ (5 files).`

The token tools also check colour contrast. The colour pairs listed under `contrastPairs` in `tokens/color.json`, and the text and background colours in `theme.json` `styles`, must meet WCAG AA. Below AA you get a warning locally, and a failed build in CI and in `stratawp bundle`. Set `STRATAWP_CONTRAST=warn` to turn that into a warning.

A theme without a `tokens/` folder works too: edit `theme.json` directly. The full token reference is [docs/design-tokens.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/design-tokens.md).

## PHP components

Theme PHP code lives in **components**: small classes that each set up one feature. StrataWP's own features (assets, blocks, fonts, accessibility, performance) are components too, listed in `functions.php`.

**Step 1. Create a component.**

```bash
pnpm stratawp component:new Analytics --type=feature
```

You should see:

```
✔ Created inc/Components/Analytics.php
...
  Namespace: MyTheme\Components
  Next: Register in functions.php: new MyTheme\Components\Analytics(),
```

**Step 2. Add your code.** The class has a `get_slug()` and an `initialize()` method. Hook into WordPress from `initialize()`:

```php
public function initialize(): void {
	add_action( 'wp_head', array( $this, 'print_tag' ) );
}

public function print_tag(): void {
	echo "<!-- analytics tag here -->\n";
}
```

**Step 3. Register it.** In `functions.php`, add it to the list passed to `new Theme(...)`:

```php
$theme = new Theme(
	array(
		new Setup(),
		new Assets(),
		// ...the other components...
		new \MyTheme\Components\Analytics(),
	)
);
```

Classes in `inc/` load automatically. The namespace comes from your theme slug (`my-theme` becomes `MyTheme\`).

## More topics

- **Fonts:** self-hosting fonts and the Google Fonts mode, in [docs/fonts.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/fonts.md).
- **Images:** the build makes AVIF and WebP copies of images in `src/images`, and core serves them in a `<picture>`. See [docs/quality-gates.md](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/quality-gates.md#avif-and-webp).
- **Tailwind or UnoCSS:** `pnpm stratawp design-system:setup tailwind` (or `unocss`) adds one to an existing theme.
- **Component explorer:** browse your blocks, patterns, templates and parts with `pnpm add -D @stratawp/explorer`, then `pnpm stratawp explorer`.
