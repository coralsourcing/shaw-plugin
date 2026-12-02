# Shaw Plugin & MCP Server (`shaw.ai`)

Give **Claude**, **Claude Code**, **Claude Desktop**, **ChatGPT**, **Codex**, and **Cursor** live access to **Shaw (`shaw.ai`)**: search **45,000+ live HTML, CSS, and JS pages** across **10,000+ real brands** (websites, apps, and **4,500+ lifecycle emails**), inspect extracted **Brand DNA** tokens (palette, fonts, CSS variables) for free, unlock verified production HTML/CSS via MCP, or import emails straight into Klaviyo.

- **Workspace MCP (Authenticated, OAuth 2.1 + PKCE):** `https://shaw.ai/mcp`
- **Docs MCP (Public, read-only documentation):** `https://shaw.ai/docs/mcp`

## Install in Claude Code (30 seconds)

### Option A (Recommended — Remote MCP only, zero download)

```sh
claude mcp add --transport http --scope user shaw https://shaw.ai/mcp
```

Then start Claude Code, run `/mcp`, select `shaw` -> **Authenticate**, and approve OAuth 2.1 in your browser on `https://shaw.ai/app/connect`.

### Option B (MCP + bundled skills)

Clone the public plugin repository and launch Claude Code with `--plugin-dir`:

```sh
git clone https://github.com/coralsourcing/shaw-plugin.git
claude --plugin-dir ./shaw-plugin
```

## What's inside

- `.claude-plugin/plugin.json` — Claude Code `/plugin` manifest
- `.codex-plugin/plugin.json` — OpenAI Codex / ChatGPT plugin manifest
- `.mcp.json` — Remote Streamable HTTP MCP server (`https://shaw.ai/mcp`)
- `skills/shaw/SKILL.md` — Agent workflow skill for LOC-metered pay-as-you-go credits, Brand Kit alignment, template code discovery/unlocking, and direct Klaviyo email import

## Connect in Claude.ai, ChatGPT, Codex & Cursor

### Claude.ai (Web & Desktop)

1. Open **Settings → Connectors → Add custom connector**.
2. Enter URL: `https://shaw.ai/mcp`.
3. Click **Connect** and approve permissions at `https://shaw.ai/app/connect`.

### ChatGPT (Apps / Custom Connectors)

1. Enable Developer Mode / Connectors in ChatGPT settings and choose **Add custom MCP server**.
2. Set the server URL to `https://shaw.ai/mcp` and authentication to **OAuth**.
3. Sign in to Shaw when redirected to approve permissions.

### OpenAI Codex CLI

Add the remote MCP endpoint directly and authorize via OAuth in Codex:

```sh
codex mcp add shaw --url https://shaw.ai/mcp
```

Or pass `--plugin-dir ./shaw-plugin` after cloning `https://github.com/coralsourcing/shaw-plugin.git`.

### Cursor

Add `"shaw": { "url": "https://shaw.ai/mcp" }` in `~/.cursor/mcp.json` and sign in via browser OAuth (or pass a scoped personal API key from `https://shaw.ai/app/developers`).

## Pay-As-You-Go Credits (`LOC`-Metered)

Browsing templates, inspecting **Brand DNA**, and configuring your **Brand Kit** are **free (`$0`)**. Every template page displays its approximate HTML + linked CSS lines of code (`LOC`) and credit cost before you spend credits:

- **Website & App pages:** `1 credit = 1 LOC` per unlocked page (`5,000 credits` minimum, `15,000 credits` cap per page)
- **Emails:** `max(2,500, ceil(LOC))` credits (starting at `2,500 credits`)
- **Free Starter:** `5,000` one-time starter credits (`$0`, no card required)
- **Pay-as-you-go credit packs (never expire):**
  - `15,000 credits` — `$15`
  - `60,000 credits` — `$50`
  - `150,000 credits` — `$100`
  - Custom packs from `$5` to `$2,500`, plus optional inline **Auto Top-Up** (`https://shaw.ai/credits`)

Once a template page version is unlocked for your organization, re-fetching code via MCP or re-importing to Klaviyo costs **0 extra credits forever**. Templates larger than your remaining balance show **"You need more credits"** (`402 INSUFFICIENT_CREDITS`) until you add a credit pack at `https://shaw.ai/credits` or `https://shaw.ai/app/account`.

- Full documentation: <https://shaw.ai/plugin> and <https://shaw.ai/docs/developers/mcp>
- Open self-serve signup: <https://shaw.ai/login>
- Contact & support: <mailto:jeremy@shaw.ai> and <https://shaw.ai/support>
