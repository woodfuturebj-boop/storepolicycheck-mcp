# Read-Only MCP Server for Shopify GMC Audit (No Admin Write Access, No Credentials) — `storepolicycheck-mcp`

[![storepolicycheck-mcp MCP server](https://glama.ai/mcp/servers/woodfuturebj-boop/storepolicycheck-mcp/badges/score.svg)](https://glama.ai/mcp/servers/woodfuturebj-boop/storepolicycheck-mcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-1c1d1f.svg)](./LICENSE)
[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-Live_Extension-1e6a3b)](https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb)

**Read-Only MCP Server for Shopify Google Merchant Center (GMC) Audits (No Admin Write Access, Zero API Keys)** — built for Claude Desktop, Claude Code, Cursor, Windsurf, Cline, and MCP-compatible AI agents.

`storepolicycheck-mcp` inspects **public Shopify storefront pages only** via [StorePolicyCheck](https://storepolicycheck.com) (`https://storepolicycheck.com` · 中文版 [`https://storepolicycheck.com/zh`](https://storepolicycheck.com/zh)) — catching cross-page shipping & refund policy contradictions, `?variant=` JSON-LD `Offer` price mismatches, `/cart/add.js` hidden fees, shared virtual-office addresses, `robots.txt` blocks, and undersized product photos under Google's **January 31, 2027 500×500 px** rule with **zero Shopify Admin OAuth tokens and zero Google Merchant Center API credentials**.

- **Glama MCP Directory**: [https://glama.ai/mcp/servers/woodfuturebj-boop/storepolicycheck-mcp](https://glama.ai/mcp/servers/woodfuturebj-boop/storepolicycheck-mcp)
- **Live Google Chrome Web Store Extension**: [https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb](https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb)
- **GMC Misrepresentation Appeal Change-Log Generator**: [https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator](https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator)

---

## Quick Setup (Zero API Keys Required)

### Option 1: Zero-Install Remote Streamable HTTP (`https://storepolicycheck.com/api/mcp`)

Connect any Streamable HTTP MCP client directly with zero local Node.js setup:

```json
{
  "mcpServers": {
    "storepolicycheck": {
      "type": "streamable-http",
      "url": "https://storepolicycheck.com/api/mcp"
    }
  }
}
```

Or add in one command with Claude Code:

```bash
claude mcp add --transport http storepolicycheck https://storepolicycheck.com/api/mcp
```

### Option 2: Local `stdio` via `npx` (Full 7-Tool Suite — Claude Desktop / Cursor / Windsurf)

Add to `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "storepolicycheck": {
      "command": "npx",
      "args": ["-y", "github:woodfuturebj-boop/storepolicycheck-mcp"]
    }
  }
}
```

For ChatGPT Actions or REST/OpenAPI agents, import the live OpenAPI 3.1 specification: `https://storepolicycheck.com/openapi.json`

---

## Included Read-Only Tools

1. **`audit_shopify_store_gmc`** — Full 22-rule Shopify pre-review audit across US, UK, EU, CA & AU. Returns 5-state counts, verbatim preview conflict quotes, `lockedHardConflictsCount`, and `unlockFixAndAppealKitUrl` (`?utm_source=storepolicycheck-mcp`).
2. **`check_shopify_500x500_images`** — Full-catalog sweep (up to 5,000 public SKUs) for Google's **January 31, 2027 500×500 px** minimum product image & aspect-ratio specification (`https://support.google.com/merchants/answer/16989427`).
3. **`check_shopify_variant_jsonld_price`** — Compares visible `?variant=` buy-box price against `ProductGroup`/`Offer` structured data and fingerprints bundle/subscription/currency overrides (Kaching Bundles, WideBundle, Recharge, Seal, Bold, Transcy).
4. **`check_shopify_entity_email_and_cart_trust`** — Audits DNS MX support email deliverability, ICANN RDAP domain age vs. founding claims, shared virtual-office addresses (`30 N Gould St`, `8 The Green`, `71-75 Shelton St`), and `/cart/add.js` sneak fees.
5. **`check_shopify_gmc_catalog_hygiene`** — Scans public Shopify SKUs for GMC title promotional spam (`FREE SHIPPING`, `ALL-CAPS`), perpetual strikethrough sales, `0g` weights, and GTIN hygiene.
6. **`check_gmc_feed_vs_storefront`** — Compares exported GMC TSV, CSV, or XML feeds against live public Shopify storefront prices, stock states, and handles.
7. **`test_shopify_robots_txt`** — Evaluates Shopify `robots.txt` per RFC 9309 for `Googlebot`, `Storebot-Google`, `Googlebot-Image`, and AI crawlers.

---

## Why Read-Only? (`StorePolicyCheck MCP` vs. Admin OAuth Alternatives)

| MCP Server | Credentials & Write Access | What It Inspects | License & Pricing |
| :--- | :--- | :--- | :--- |
| **`storepolicycheck-mcp`** ([storepolicycheck.com/mcp](https://storepolicycheck.com/mcp)) | **Zero credentials · 100% read-only** (no Shopify Admin write access, no GMC API OAuth) | Public storefront HTML, `/policies/*`, `/products.json` (up to 5,000 SKUs), `?variant=` JSON-LD & `/cart/add.js` — matching Google's external crawlers across **22 rules** | **MIT Open-Source · Free MCP tools** (`$0` if clean; optional `$29` one-time Pass — no recurring subscription) |
| **ShopMCP** (`shop-mcp.app`) | Requires private Shopify Admin API token (often includes read/write store scopes) | Private Shopify Admin catalog/order CRUD prompts (does not diff public `/policies/*` quotes) | Commercial developer / SaaS tiers |
| **GMC Guard** (`gmcguard.ai`) | Requires private Google Merchant Center API OAuth connection | Private Merchant Center account/product status via Google API | Commercial SaaS plans |

Full 8-tool public pricing & permission matrix: **[https://storepolicycheck.com/compare/shopify-gmc-audit-tools](https://storepolicycheck.com/compare/shopify-gmc-audit-tools)**

---

## Plans & Honest Scope Boundary

- **Free Store Check (`$0` if clean)**: All standalone diagnostic MCP tools + 22-rule storefront audit preview with verbatim conflict proof (`$0` when zero confirmed public conflicts exist).
- **Single-Store Fix & Appeal Kit Pass (`$29` one-time per store, no auto-renewing subscription)**: Unlocks all `lockedHardConflictsCount` conflict cards, ready-to-paste Shopify policy & Liquid fixes, a timestamped English **GMC Re-Review Appeal Change-Log** (plus 3PL overseas warehouse disclosure & 90-second verification video outline), and **5 live verification re-checks** within 14 days.
- **Appeal Change-Log Generator**: [https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator](https://storepolicycheck.com/tools/gmc-misrepresentation-appeal-letter-generator)
- **Official Chrome Extension**: [https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb](https://chromewebstore.google.com/detail/nnmaddhdpgckcdnocdlkhbnfhjghmadb)
- *Honest Scope Boundary*: StorePolicyCheck is independent diagnostic software not affiliated with Google LLC or Shopify Inc. It inspects public storefront data only, cannot view private Google Merchant Center identity/billing reviews, and does not guarantee account reinstatement.
