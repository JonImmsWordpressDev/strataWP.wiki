# AI-Assisted Development

Every StrataWP theme comes ready for AI coding agents such as Claude Code, Cursor, GitHub Copilot, Gemini CLI, Codex and Windsurf. The agent reads a set of instructions in the theme, so it follows StrataWP's rules instead of guessing.

## What is in the theme

| File                          | What it is for                                                                                                                                            |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AGENTS.md`                   | The rules every agent reads first: edit source files only, use pnpm, use the generators, plan before big changes, run the checks before saying it is done |
| `.ai/developer-directions.md` | **Your** standing instructions: brand rules, preferences, files not to touch. Fill this in.                                                               |
| `.ai/PROJECT_RULES.md`        | Notes the agent keeps about your theme's conventions and decisions                                                                                        |
| `.ai/plans/`                  | Short feature specs the agent writes for you to approve before it codes                                                                                   |
| `.ai/skills/`                 | Step-by-step recipes for StrataWP tasks                                                                                                                   |
| `.aiignore`                   | Folders agents should not read, such as `dist/` and `node_modules/`                                                                                       |

## Set up your agent

**Step 1. Write the instruction file for your tool.** Codex (and other tools that read `AGENTS.md`) need nothing. For Claude Code, Cursor, GitHub Copilot, Gemini CLI and Windsurf, run:

```bash
pnpm ai:setup
```

Pick your tool from the list. It writes a small file the tool reads by itself, such as `CLAUDE.md`, `.cursor/rules/theme.mdc` or `.github/copilot-instructions.md`. Use `pnpm ai:setup --all` to write them all.

**Step 2. Let the agent onboard.** Open the theme folder in your agent and say:

> Read AGENTS.md and complete your onboarding.

It reads the rules and your directions, notes the theme type, and records that it is done. Later sessions skip this.

**Step 3. Ask for something small.** For example:

> Add a testimonial block with a quote, a name and a photo.

For anything bigger than a small fix, the agent asks questions and writes a plan in `.ai/plans/` first. Approve the plan, then it builds.

**Step 4. Check the result.**

```bash
pnpm ai:check
```

This builds the theme and runs the review. It should end with `0 errors`. Then look at the change in your browser.

## Give the agent StrataWP tools (MCP)

[MCP](https://modelcontextprotocol.io/) lets an agent call tools instead of guessing. `@stratawp/mcp` gives it the StrataWP generators (blocks, components, templates, parts), the theme's component catalog, and read-only tools: theme review, theme type detection, screenshots of a running site, and `bake_plan` for local sites.

Add it to your tool's MCP config (for Claude Code, `.mcp.json` in the theme folder):

```json
{
  "mcpServers": {
    "stratawp": {
      "command": "npx",
      "args": ["-y", "@stratawp/mcp"]
    }
  }
}
```

## Tips

- Small requests work better than big ones.
- Fill in `.ai/developer-directions.md` once, instead of repeating yourself in every chat.
- Do not accept work until `pnpm ai:check` passes.
- If an agent edits `dist/` or `vendor/stratawp/core/`, or uses npm, it has ignored `AGENTS.md`. Ask it to read it again.
