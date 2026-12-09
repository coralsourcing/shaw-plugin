# Shaw Plugin & MCP Server (`shaw.ai`)

**Stop burning tokens asking AI agents to "copy this."**

We spent **500B+ tokens** cloning **100k+ live brand pages** (websites, product apps, and **4,500+ lifecycle emails**) across **10,000+ real brands** into clean, inspectable HTML and CSS. Connect **Claude**, **Claude Code**, **ChatGPT**, **Codex CLI**, **Cursor**, **Windsurf**, or **VS Code Copilot** over OAuth 2.1 MCP to search brands, read extracted **Brand DNA** (colors, typography, CSS tokens) free, pull verified production HTML/CSS, or push emails directly into **Klaviyo**.

- **Workspace MCP (Authenticated, OAuth 2.1 + PKCE):** `https://shaw.ai/mcp`
- **Docs MCP (Public, read-only documentation):** `https://shaw.ai/docs/mcp`
- **Plugin Overview & Tools Reference:** <https://shaw.ai/plugin>
- **Free Browser Tools & Directories:** [Brand DNA Extractor](https://shaw.ai/tools/brand-dna-extractor) · [Font Directory](https://shaw.ai/fonts) · [Color Palettes](https://shaw.ai/colors) · [Claude Code Cloning Guide](https://shaw.ai/learn/how-to-clone-a-website-with-claude-code)

---

## Install in 30 Seconds

### Claude Code CLI

**Option A (Recommended — Remote MCP only, zero download):**

```sh
claude mcp add --transport http --scope user shaw https://shaw.ai/mcp
```

Then start Claude Code, run `/mcp`, choose `shaw` -> **Authenticate**, and approve OAuth 2.1 at `https://shaw.ai/app/connect`.

**Option B (Remote MCP + bundled workflow skills):**

```sh
git clone https://github.com/coralsourcing/shaw-plugin.git
claude --plugin-dir ./shaw-plugin
```

### Claude.ai (Web & Desktop)

1. Open **Settings → Connectors → Add custom connector**.
2. Enter URL: `https://shaw.ai/mcp`.
3. Click **Connect** and approve permissions at `https://shaw.ai/app/connect`.

### ChatGPT (Apps / Custom Connectors)

1. Enable Developer Mode / Connectors in ChatGPT settings and select **Add custom MCP server**.
2. Enter `https://shaw.ai/mcp` with **OAuth** authentication.
3. Sign in to Shaw when redirected to approve permissions.

### OpenAI Codex CLI

```sh
codex mcp add shaw --url https://shaw.ai/mcp
```

Or pass `--plugin-dir ./shaw-plugin` after cloning `https://github.com/coralsourcing/shaw-plugin.git`.

### Cursor

Add to `~/.cursor/mcp.json` and sign in via browser OAuth (or pass a scoped personal API key from `https://shaw.ai/app/developers`):

```json
{
  "mcpServers": {
    "shaw": {
      "url": "https://shaw.ai/mcp"
    }
  }
}
```

### Windsurf & VS Code Copilot

Point your remote Streamable HTTP MCP configuration (`mcpServers` / `.vscode/mcp.json`) at:

```json
{
  "servers": {
    "shaw": {
      "type": "http",
      "url": "https://shaw.ai/mcp"
    }
  }
}
```

---

## Why Use Shaw MCP Instead of Screenshots or Blind Prompting?

| Tool                         | Starting Source                                  | Output Format                                            | Hosting Lock-In                   | Direct Klaviyo / Shopify               | Pricing (Dec 2026)                                                               |
| :--------------------------- | :----------------------------------------------- | :------------------------------------------------------- | :-------------------------------- | :------------------------------------- | :------------------------------------------------------------------------------- |
| **Shaw MCP (`shaw.ai/mcp`)** | 100k+ pre-cloned real pages (no runtime copying) | Clean HTML, linked CSS, tokens -> Next.js/React/Tailwind | **None — host wherever you want** | 1-click Klaviyo drafts + Shopify Pages | **$0** browse & DNA · **5,000 free starter credits** · `$15+` non-expiring packs |
| **Mobbin**                   | Static screenshots                               | PNGs / Figma copy                                        | Manual rebuild                    | No                                     | Monthly/annual subscription                                                      |
| **Firecrawl / Playwright**   | Live raw runtime DOM                             | Raw scrape per prompt (burns tokens)                     | Host yourself                     | No                                     | Per-crawl credits + LLM tokens                                                   |
| **Lovable / v0**             | Prompt synthesis from zero                       | Generic generated React                                  | Tied to builder workflow          | No                                     | Monthly subscription / usage credits                                             |

Choose **Mobbin** if you primarily research native iOS/Android mobile UX flows in Figma, or **Playwright MCP** when you need end-to-end automated browser QA.

---

## Available MCP Tools (11 Tools)

- **Organization & Credits (`org:read`):** `get_me`, `get_credits_balance`
- **Template Code Library (`pages:read`):** `search_templates`, `get_template`, `list_brands`, `get_template_notes`, `use_template` (`confirmed: true`, `reason`)
- **Brand Kit (`pages:read`, `pages:write`):** `get_brand_kit`, `update_brand_kit`, `import_brand_kit`
- **Klaviyo Import (`pages:write`):** `publish_template_to_klaviyo` (`confirmed: true`, `reason`)

## Example Agent Prompts

1. **Search real SaaS or beauty websites before writing a single line of CSS:**
   > _"Use Shaw `search_templates` to find 5 minimal-white skincare websites and show me their extracted Brand DNA fonts and hex codes."_
2. **Pull verified HTML/CSS for an existing Brand Kit:**
   > _"Read my `get_brand_kit`, inspect template `tpl_...` via `get_template`, and ask me before calling `use_template` to translate the hero and pricing bands into Tailwind v4 React components."_
3. **Inspect a brand's lifecycle email & import into Klaviyo:**
   > _"Search Shaw emails for skincare welcome campaigns, compare typography and layout structure, and confirm before running `publish_template_to_klaviyo`."_
4. **Sync Brand DNA from your existing domain:**
   > _"Import our domain `https://example.com` using `import_brand_kit` so every page we unlock maps cleanly to our hex palette and fonts."_

---

## What's Inside This Repository

- `.claude-plugin/plugin.json` — Claude Code `/plugin` manifest
- `.codex-plugin/plugin.json` — OpenAI Codex / ChatGPT plugin manifest
- `.mcp.json` — Remote Streamable HTTP MCP endpoint (`https://shaw.ai/mcp`)
- `server.json` & `smithery.yaml` — MCP registry & Smithery discovery metadata
- `skills/shaw/SKILL.md` — Agent skill for pay-as-you-go LOC credits, Brand Kit alignment, `use_template`, and `publish_template_to_klaviyo`

---

## Pay-As-You-Go Credits (`LOC`-Metered)

Browsing templates, inspecting **Brand DNA**, calling `search_templates` / `get_template`, and configuring your **Brand Kit** are **free (`$0`)**. Credits are spent only when unlocking template code (`use_template`) or importing an email into Klaviyo (`publish_template_to_klaviyo`):

- **Free Starter:** `5,000` one-time starter credits (`$0`, no card required)
- **Website & App pages:** `1 credit = 1 LOC` per unlocked page (`5,000 credits` minimum, `15,000 credits` cap per page)
- **Emails:** `max(2,500, ceil(LOC))` credits (starting at `2,500 credits`)
- **Credit packs (never expire):**
  - `15,000 credits` — `$15`
  - `60,000 credits` — `$50`
  - `150,000 credits` — `$100`
  - Custom packs (`$5–$2,500`) and optional Auto Top-Up at `https://shaw.ai/credits`

Once unlocked for your organization, re-fetching code via MCP or re-importing to Klaviyo costs **0 extra credits forever**. Templates larger than your remaining balance show **"You need more credits"** (`402 INSUFFICIENT_CREDITS`) until you add a credit pack at `https://shaw.ai/credits` or `https://shaw.ai/app/account`.

- Full setup & docs: <https://shaw.ai/plugin> and <https://shaw.ai/docs/developers/mcp>
- Open self-serve signup: <https://shaw.ai/login>
- Support: <mailto:support@shaw.ai> and <https://shaw.ai/support>

## 2026 Benchmarks & Guides

- [Top 5 MCP Servers for UI Design & Brand Code (2026)](https://shaw.ai/compare/best-mcp-servers-for-ui-design-and-frontend-code)
- [Top 5 Mobbin Alternatives With Real HTML & CSS (2026)](https://shaw.ai/compare/best-mobbin-alternatives-with-real-code)
- [Top 5 Free Website Color, Font & CSS Extractors (2026)](https://shaw.ai/compare/best-free-brand-dna-and-design-token-extractors)
- [Top 5 Ecommerce Email Libraries for Klaviyo (2026)](https://shaw.ai/compare/best-ecommerce-email-libraries-for-klaviyo)
