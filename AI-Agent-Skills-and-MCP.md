# AI, Agent Skills & MCP

StrataWP ships AI-native: a curated set of WordPress agent skills that teach assistants the right workflows, plus an MCP server that lets an agent generate directly against your theme.

This is a key differentiator. StrataWP gives AI assistants two complementary capabilities:

1. **Agent Skills** — portable instruction bundles (workflows, guardrails, references, inspection scripts) that teach an assistant *how* to do WordPress tasks correctly.
2. **The `@stratawp/mcp` server** — a Model Context Protocol server that exposes StrataWP's scaffolding generators as **tools** and your theme's live component catalog as **resources**, so an agent can both reason about and directly generate against a theme.

> **Note**
> Agent Skills and MCP are independent and can be used separately. Skills work with any assistant that can read your theme's `.claude/skills/` directory; the MCP server works with any MCP-capable client.

Related pages: [Blocks, Patterns & Design Systems](Blocks-Patterns-and-Design-Systems) · [CLI Reference](CLI-Reference) · [Architecture & Packages](Architecture-and-Packages) · [Headless WordPress](Headless-WordPress)

---

## Part 1 — WordPress Agent Skills

StrataWP includes a curated set of WordPress-specific skills sourced from the official [WordPress/agent-skills](https://github.com/WordPress/agent-skills/) project. They provide structured workflows, best practices, and safety guardrails for WordPress development, pre-tuned to StrataWP's Vite/TypeScript/FSE conventions.

Canonical docs (in-repo):

- [Agent Skills — Overview](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/agent-skills/README.md)
- [Getting Started](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/agent-skills/getting-started.md)
- [Cheat Sheet](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/agent-skills/cheat-sheet.md)
- [Use Cases](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/agent-skills/use-cases.md)

### What is an agent skill?

Each skill is a portable instruction bundle that teaches an AI assistant how to perform a specific WordPress task correctly. Every skill includes:

| Part | What it provides |
| --- | --- |
| **Procedures** | Step-by-step workflows with verification checkpoints |
| **Guardrails** | Safety rules and constraints to prevent mistakes |
| **References** | Deep-dive documentation on specific topics |
| **Scripts** | Deterministic inspection tools for project analysis |

### Available skills

| Skill | When to use |
| --- | --- |
| `wordpress-router` | Starting any WordPress task — routes to the correct workflow |
| `wp-project-triage` | Analyzing a repo to understand its structure |
| `wp-block-development` | Creating or modifying Gutenberg blocks |
| `wp-block-themes` | Working with FSE themes, `theme.json`, templates |
| `wp-interactivity-api` | Adding interactive behavior to blocks |
| `wp-rest-api` | Building or debugging REST endpoints |
| `wp-performance` | Profiling and optimizing WordPress |
| `wp-plugin-development` | Building WordPress plugins |
| `wp-wpcli-and-ops` | WP-CLI operations and automation |
| `wp-phpstan` | Static analysis configuration |

`wordpress-router` is the entry point: it runs `wp-project-triage` to classify the repo, identifies the project type (plugin / theme / block theme / full site), and routes to the appropriate domain skill for the task.

### Skill directory layout

Skills live in your theme's `.claude/skills/` directory. Each skill is a folder with a `SKILL.md`, optional `references/`, and optional `scripts/`:

```
.claude/skills/
├── wordpress-router/
│   ├── SKILL.md
│   └── references/
│       └── decision-tree.md
├── wp-project-triage/
│   ├── SKILL.md
│   ├── references/
│   │   └── triage.schema.json
│   └── scripts/
│       └── detect_wp_project.mjs
├── wp-block-development/
│   ├── SKILL.md
│   ├── references/
│   └── scripts/
│       └── list_blocks.mjs
└── ... (other skills)
```

---

### Getting started with skills

**Prerequisites**

- A StrataWP theme (created with `npx create-stratawp` — see [Installation & Quick Start](Installation-and-Quick-Start))
- An assistant with access to the theme's `.claude/skills/` directory
- Node.js 18+ (to run the inspection scripts)
- Optional: WP-CLI for the performance and operations skills

#### Step 1 — Verify the skills are available

```bash
ls .claude/skills/
```

Expected output:

```
wordpress-router/
wp-block-development/
wp-block-themes/
wp-interactivity-api/
wp-performance/
wp-phpstan/
wp-plugin-development/
wp-project-triage/
wp-rest-api/
wp-wpcli-and-ops/
```

> **Warning**
> If the directory is missing, you are likely outside the theme root. `cd` into your theme directory before continuing — the assistant only sees skills that exist in the working tree.

#### Step 2 — Run project triage

Before starting any work, run the triage script to classify the project:

```bash
node .claude/skills/wp-project-triage/scripts/detect_wp_project.mjs
```

This outputs JSON describing your project:

```json
{
  "project": {
    "kind": ["block-theme"],
    "root": "/path/to/theme"
  },
  "signals": {
    "hasThemeJson": true,
    "hasBlockJson": true,
    "usesInteractivityApi": false
  },
  "tooling": {
    "hasComposer": true,
    "hasNodePackages": true,
    "usesWordPressScripts": false,
    "usesVite": true
  },
  "tests": {
    "hasPhpUnit": false,
    "hasPlaywright": true
  }
}
```

**If this fails:** confirm Node.js 18+ with `node --version` (it should report `18.x` or higher).

#### Step 3 — Understand the workflow pattern

Every skill follows the same five-step loop:

```
1. TRIAGE   → Understand the project structure
2. ROUTE    → Select the right skill for the task
3. PREPARE  → Read relevant references
4. EXECUTE  → Follow the skill's procedure
5. VERIFY   → Run the skill's verification steps
```

#### Step 4 — Invoke skills naturally

With an assistant that can read `.claude/skills/`, just describe what you want — the assistant selects the appropriate skill:

| Prompt | Skill used |
| --- | --- |
| "Create a new hero block with a title and background image" | `wp-block-development` |
| "Add a sidebar template part for the blog" | `wp-block-themes` |
| "The site is loading slowly, help me profile it" | `wp-performance` |
| "Set up a REST endpoint for custom testimonials" | `wp-rest-api` |

You can also reference a skill explicitly:

- "Using the `wp-block-development` skill, create a testimonial block"
- "Follow `wp-performance` procedures to profile the homepage"

> **Tip**
> Each skill has deep-dive docs under `.claude/skills/<skill-name>/references/`, plus its primary `SKILL.md`. Point the assistant at a specific reference when you need a precise answer.

---

### Skill cheat sheet — key commands

These are the most common inspection commands, drawn from the [Cheat Sheet](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/agent-skills/cheat-sheet.md).

**Triage and inspection**

```bash
# Analyze project structure
node .claude/skills/wp-project-triage/scripts/detect_wp_project.mjs

# Check WP-CLI availability (for performance/ops skills)
node .claude/skills/wp-wpcli-and-ops/scripts/wpcli_inspect.mjs --path=/path/to/wp

# Inspect PHPStan setup
node .claude/skills/wp-phpstan/scripts/phpstan_inspect.mjs
```

**Performance profiling (requires WP-CLI)**

```bash
# Stage profiling (where time goes)
wp profile stage --url=https://site.test/

# Hook profiling (slow hooks)
wp profile hook --url=https://site.test/ --spotlight

# Doctor checks
wp doctor check autoload-options-size
```

Install the WP-CLI profiling and doctor commands first if they are missing:

```bash
wp package install wp-cli/profile-command
wp package install wp-cli/doctor-command
```

---

### Top use-cases

The [Use Cases](https://github.com/JonImmsWordpressDev/strataWP/blob/main/docs/agent-skills/use-cases.md) doc walks through complete, real-world scenarios. Highlights:

| Use case | Skills involved |
| --- | --- |
| **Building a portfolio theme** — triage, `theme.json`, FSE templates, a custom gallery block | `wp-project-triage`, `wp-block-themes`, `wp-block-development` |
| **Creating an interactive FAQ block** — accordion with progressive enhancement | `wp-block-development`, `wp-interactivity-api` |
| **Headless WordPress with REST API** — custom post types and endpoints for a Next.js front-end | `wp-rest-api`, `wp-project-triage` |
| **Performance audit & optimization** — profile, find the slow stage, fix autoload bloat and N+1 queries | `wp-performance`, `wp-wpcli-and-ops` |
| **Migrating classic → block theme** — build `theme.json`, convert templates to block markup | `wp-block-themes`, `wp-project-triage` |
| **Plugin development for a theme** — companion plugin with CPTs, settings page, security | `wp-plugin-development`, `wp-rest-api` |
| **Setting up static analysis** — PHPStan with WordPress stubs and a baseline | `wp-phpstan` |
| **Database migration between environments** — safe `search-replace`, or StrataWP sync | `wp-wpcli-and-ops` |

> **Tip**
> These skills compose cleanly with StrataWP's own tooling. For example, the block-development use case starts with `stratawp block:new <name>` to scaffold the structure, then the skill drives the implementation. See [CLI Reference](CLI-Reference) for the full scaffolding command set.

### How skills integrate with StrataWP

The skills are pre-tuned to StrataWP's stack:

- **Vite build system** — skills detect `vite.config.ts` and adapt their workflows accordingly.
- **TypeScript** — block and component generation uses TypeScript.
- **FSE-first** — `wp-block-themes` aligns with StrataWP's template system.
- **Component architecture** — `wp-plugin-development` patterns match StrataWP's PHP components (see [Core Concepts](Core-Concepts)).

> **Note**
> Skills are sourced from [WordPress/agent-skills](https://github.com/WordPress/agent-skills/) under the WordPress project, and target WordPress 6.9+ with PHP 7.2.24+.

---

## Part 2 — The `@stratawp/mcp` Server

`@stratawp/mcp` is a [Model Context Protocol](https://modelcontextprotocol.io/) server that exposes StrataWP's framework capabilities to AI agents. Where skills teach an assistant *how* to work, the MCP server lets an agent *act* — scaffolding blocks, components, templates, and parts directly, reading your theme's live component catalog, and running read-only checks (theme review, screenshots, bake plan).

| | |
| --- | --- |
| **Package** | `@stratawp/mcp` |
| **Version** | `0.1.10` |
| **Binary** | `stratawp-mcp` |
| **Transport** | stdio (JSON-RPC over stdin/stdout) |
| **Built on** | `@modelcontextprotocol/sdk`, with `zod` schemas |
| **Wraps** | `@stratawp/cli` generators (tools) and `@stratawp/explorer` discovery (resources) |

The server announces itself to MCP clients as name `@stratawp/mcp`.

### What the server exposes

#### Tools — four scaffolding generators

Each tool wraps a pure `@stratawp/cli/generators` core. The generator produces in-memory files; the MCP layer writes each one under the caller-provided absolute `targetDir`.

| Tool | What it generates | Output location |
| --- | --- | --- |
| `scaffold_block` | A dynamic Gutenberg block (`block.json`, `edit.tsx`, `render.php`, `style.css`) | `src/blocks/<slug>` |
| `scaffold_component` | A PHP component class implementing `ComponentInterface` | `inc/Components/<Name>.php` |
| `scaffold_template` | A Full Site Editing block template | `templates/<slug>.html` |
| `scaffold_part` | A reusable FSE template part in native blocks, registered in `theme.json` | `parts/<slug>.html` |

> **Note**
> All StrataWP blocks are dynamic — they render on the front end via a server-side `render.php` callback. There is no static/`save.js` variant.

Each tool returns both machine-readable `structuredContent` (the `written` file list and generator `messages`) and a human-readable text summary, so clients that don't read structured output still get useful feedback.

**Tool input schemas (zod-typed):**

| Tool | Required inputs | Optional / defaulted inputs |
| --- | --- | --- |
| `scaffold_block` | `targetDir`, `name`, `namespace` | `category` (default `common`), `styleFramework` (`none` \| `tailwind` \| `unocss`, default `none`) |
| `scaffold_component` | `targetDir`, `name`, `type` (`service` \| `feature` \| `integration` \| `custom`), `namespace` | — |
| `scaffold_template` | `targetDir`, `name`, `type` (`page` \| `single` \| `archive` \| `404` \| `home` \| `search` \| `custom`), `themeSlug` | `description` |
| `scaffold_part` | `targetDir`, `name`, `type` (`header` \| `footer` \| `sidebar` \| `content` \| `custom`) | — |

> **Note**
> `targetDir` is the absolute path to the theme directory to write files into. The server's tool layer is the only place that touches the filesystem (`mkdir -p`, then `writeFile`).

#### Tools — read-only checks

These tools read a theme or a site and write nothing.

| Tool | What it does | Inputs |
| --- | --- | --- |
| `review_theme` | Runs the theme review and returns findings with rule IDs, files and lines. | `themeDir`; optional `type`, `strict` |
| `detect_theme_type` | Says whether a theme is block, classic or hybrid, and whether that was detected or set. | `themeDir` |
| `capture_screenshots` | Captures viewport screenshots of a running site. | `baseUrl`; optional `routes`, `widths` |
| `bake_plan` | Reports where a **local** site's Site Editor copies differ from the theme files, like `stratawp bake:plan --json`. It never opens an SSH session; for remote sites, run `stratawp bake:plan <env>` yourself. | `themeDir`, `environment` (a `type: "local"` environment); optional `only` |

#### Resources — your theme's live component catalog

Resources are read-only and backed by `ComponentDiscovery` from `@stratawp/explorer`. By default, discovery runs from the directory the server was launched in (`process.cwd()`), so launching it from inside a theme reflects that theme's components.

| Resource URI | Returns |
| --- | --- |
| `stratawp://components` | The full catalog — all blocks, React components, patterns, FSE templates, and template parts in the active theme (JSON) |
| `stratawp://components/{id}` | Metadata for a single component, addressed by its id (JSON) |
| `stratawp://components/{id}/source` | The raw source file for a component (text). For block components, this surfaces the canonical `block.json` |

### Contract stability

The package ships a contract snapshot at [`packages/mcp/contracts/tools.snapshot.json`](https://github.com/JonImmsWordpressDev/strataWP/blob/main/packages/mcp/contracts/tools.snapshot.json), capturing the exact tool surface (names, descriptions, and JSON-Schema inputs/outputs) so changes to the agent-facing API are detectable.

---

### Connecting the MCP server

The server speaks JSON-RPC over **stdio**. Most MCP clients launch it as a subprocess and communicate over the process's standard input/output.

**Prerequisites**

- Node.js 18.18 or higher
- An MCP-capable client (any assistant or IDE that supports the Model Context Protocol)
- A StrataWP theme directory (so the resource catalog has something to discover)

#### Step 1 — Make the server available

The `@stratawp/mcp` package provides the `stratawp-mcp` binary. Run it from within your theme directory so component discovery resolves against that theme.

> **Warning**
> `stdout` is the MCP JSON-RPC channel — the server never prints diagnostics there. All status output (for example, `stratawp-mcp: server connected over stdio`) goes to `stderr`. If you wrap the binary, do not let anything else write to its stdout.

#### Step 2 — Register the server with your MCP client

MCP clients typically take a command and arguments. Configure the client to launch `stratawp-mcp` with its working directory set to your theme root. A representative client config looks like:

```json
{
  "mcpServers": {
    "stratawp": {
      "command": "stratawp-mcp",
      "cwd": "/absolute/path/to/your-theme"
    }
  }
}
```

> **Note**
> The exact config key and file location depend on your MCP client. Consult your client's documentation for where its server registry lives; the values above (a `command` to launch and the theme directory as the working directory) are what StrataWP's server needs.

#### Step 3 — Verify the connection

Once the client connects, it should be able to:

1. **List tools** — and see `scaffold_block`, `scaffold_component`, `scaffold_template`, and `scaffold_part`.
2. **List resources** — and see the `stratawp://components` catalog plus per-component entries.
3. **Read** `stratawp://components` — and get back JSON describing the theme's discovered components.

**If the catalog comes back empty:** confirm the server's working directory is the theme root (where blocks, patterns, and templates live). Discovery errors are logged to stderr and return an empty array rather than crashing the server.

#### Step 4 — Generate against the theme

With the server connected, an agent can call a tool to scaffold directly. For example, calling `scaffold_block` with `targetDir` set to your theme path, `name: "Hero"`, and `namespace: "strata-basic"` writes `block.json`, `edit.tsx`, `render.php`, and `style.css` under `src/blocks/hero`, then returns the list of written files.

> **Tip**
> The MCP tools mirror the `stratawp` CLI generators, so output is identical whether an agent scaffolds via MCP or you run the equivalent command yourself. See [CLI Reference](CLI-Reference) for the CLI side (`stratawp block:new`, `component:new`, `template:new`, `part:new`).

---

## Skills + MCP together

The two systems are designed to complement each other:

- **Skills** give the agent step-by-step workflows, guardrails, and inspection scripts — the *judgment* layer.
- **MCP** gives the agent direct, contract-stable access to StrataWP's generators and component catalog — the *action* layer.

A typical flow: an assistant uses `wp-project-triage` to classify the theme, routes through `wordpress-router` to `wp-block-development`, then calls the MCP `scaffold_block` tool to create the block and reads `stratawp://components` to confirm it registered.

## See also

- [CLI Reference](CLI-Reference) — the `stratawp` generators that back the MCP tools
- [Blocks, Patterns & Design Systems](Blocks-Patterns-and-Design-Systems) — what gets scaffolded
- [Architecture & Packages](Architecture-and-Packages) — `@stratawp/cli`, `@stratawp/explorer`, and the core framework
- [Headless WordPress](Headless-WordPress) — REST-first front-ends referenced in the use-cases
- [Core Concepts](Core-Concepts) — the `ComponentInterface` model that `scaffold_component` targets