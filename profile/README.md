<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="72"></a>
</p>

<h3 align="center">List once. Sell everywhere.</h3>

<p align="center">
  Crossly is the crosslisting platform for resellers: crosspost to eBay, Poshmark, Mercari, Depop, Vinted, Whatnot, Grailed, Etsy, Shopify and more,
  auto-delist the moment something sells, and run the whole store from one inventory.
</p>

<p align="center">
  <a href="https://crossly.net">Website</a> ·
  <a href="https://crossly.net/register">Create a free account</a> ·
  <a href="https://crossly.net/docs">API docs</a> ·
  <a href="https://crossly.net/guides">Guides</a> ·
  <a href="https://crossly.net/openapi/seller.json">OpenAPI (seller)</a> ·
  <a href="https://crossly.net/openapi/buyer.json">OpenAPI (buyer)</a> ·
  <a href="https://crossly.net/status">Status</a>
</p>

---

Two APIs, one account. The **seller API** runs a store: inventory, listings, crossposting, orders and automations. The **buyer API** is for shoppers: cart, orders, wishlists, offers and cashback. Every repo below is MIT-licensed unless it says otherwise.

### Start here

| Repo | What it is |
|---|---|
| [**crossly-sdk**](https://github.com/crossly-dev/crossly-sdk) | Official TypeScript SDK, seller (`@crossly/sdk`) and buyer (`@crossly/buyer-sdk`) clients. Zero runtime dependencies. |
| [**crossly-cli**](https://github.com/crossly-dev/crossly-cli) | The `crossly` and `crossly-buyer` command lines: one command for every endpoint. |
| [**crossly-mcp**](https://github.com/crossly-dev/crossly-mcp) | MCP servers that give Claude, Cursor or any AI agent the Crossly APIs as tools. |
| [**crossly-openapi**](https://github.com/crossly-dev/crossly-openapi) | The OpenAPI 3 specs for both APIs, versioned daily with a changelog. |
| [**crossly-docs**](https://github.com/crossly-dev/crossly-docs) | Every guide and API page as Markdown, synced from crossly.net. |
| [**create-crossly-app**](https://github.com/crossly-dev/create-crossly-app) | `npx create-crossly-app`: storefront, webhook receiver and bot starters. |

### SDKs in 12 more languages

Generated from the OpenAPI specs, released automatically when they change, with signed provenance. Each repo holds a seller and a buyer client. Guide: [crossly.net/docs/api-sdks](https://crossly.net/docs/api-sdks).

[Python](https://github.com/crossly-dev/crossly-python) ·
[Go](https://github.com/crossly-dev/crossly-go) ·
[Ruby](https://github.com/crossly-dev/crossly-ruby) ·
[PHP](https://github.com/crossly-dev/crossly-php) ·
[Java](https://github.com/crossly-dev/crossly-java) ·
[Kotlin](https://github.com/crossly-dev/crossly-kotlin) ·
[C# / .NET](https://github.com/crossly-dev/crossly-csharp) ·
[Rust](https://github.com/crossly-dev/crossly-rust) ·
[Swift](https://github.com/crossly-dev/crossly-swift) ·
[Dart / Flutter](https://github.com/crossly-dev/crossly-dart) ·
[Elixir](https://github.com/crossly-dev/crossly-elixir) ·
[TypeScript for Deno, Bun and Workers](https://github.com/crossly-dev/crossly-typescript-fetch)

### AI agents and editors

| Repo | What it is |
|---|---|
| [**crossly-mcp**](https://github.com/crossly-dev/crossly-mcp) | Model Context Protocol servers (seller and buyer). Guide: [crossly.net/docs/mcp-agent](https://crossly.net/docs/mcp-agent). |
| [**crossly-skills**](https://github.com/crossly-dev/crossly-skills) | Claude Code plugin marketplace of Agent Skills for building on Crossly. |
| [**crossly-ai-rules**](https://github.com/crossly-dev/crossly-ai-rules) | AGENTS.md plus Cursor, Copilot, Windsurf, Cline, Gemini CLI, Zed and Aider rules for the Crossly API. |
| [**crossly-gemini**](https://github.com/crossly-dev/crossly-gemini) | Crossly extension for Gemini CLI. |
| [**crossly-kiro**](https://github.com/crossly-dev/crossly-kiro) | Crossly power for Kiro. |
| [**crossly-vscode**](https://github.com/crossly-dev/crossly-vscode) | VS Code extension: automation recipe validation, hover docs, snippets. |
| [**crossly-raycast**](https://github.com/crossly-dev/crossly-raycast) | Raycast extension: search, crosspost, track sales and answer offers. |

### Webhooks, testing and developer tools

| Repo | What it is |
|---|---|
| [**crossly-webhooks-js**](https://github.com/crossly-dev/crossly-webhooks-js) | One-line webhook receivers for Express, Fastify, Hono, Next.js and Koa. |
| [**crossly-playground**](https://github.com/crossly-dev/crossly-playground) | Browser-only tools: sign and verify webhooks, inspect tokens, build OAuth PKCE URLs. |
| [**crossly-mock**](https://github.com/crossly-dev/crossly-mock) | Mock Crossly API server (Prism, Docker) for tests without a real store. |
| [**crossly-postman**](https://github.com/crossly-dev/crossly-postman) | Postman collections for both APIs, auth pre-wired. |
| [**crossly-action**](https://github.com/crossly-dev/crossly-action) | GitHub Action: publish on merge, export nightly, check status. |
| [**homebrew-tap**](https://github.com/crossly-dev/homebrew-tap) | Homebrew tap, Scoop bucket and winget manifests for single-binary CLIs. |

### Your storefront, anywhere

The embeddable storefront: your live inventory, with checkout on Crossly. Reference: [crossly.net/docs/ref-embeds](https://crossly.net/docs/ref-embeds).

| Repo | What it is |
|---|---|
| [**crossly-embed**](https://github.com/crossly-dev/crossly-embed) | Custom elements for any website. One script tag, no build step. |
| [**crossly-react**](https://github.com/crossly-dev/crossly-react) · [**crossly-next**](https://github.com/crossly-dev/crossly-next) | React components; Next.js App Router components and server helpers. |
| [**crossly-vue**](https://github.com/crossly-dev/crossly-vue) · [**crossly-nuxt**](https://github.com/crossly-dev/crossly-nuxt) | Vue 3 components; Nuxt module. |
| [**crossly-svelte**](https://github.com/crossly-dev/crossly-svelte) · [**crossly-angular**](https://github.com/crossly-dev/crossly-angular) | Svelte 5 components; Angular standalone components. |
| [**crossly-react-native**](https://github.com/crossly-dev/crossly-react-native) | React Native and Expo components. |
| [**crossly-wordpress**](https://github.com/crossly-dev/crossly-wordpress) | WordPress block and shortcodes. |
| [**crossly-emdash**](https://github.com/crossly-dev/crossly-emdash) | EmDash plugin. |

### No-code automation and spreadsheets

| Repo | What it is |
|---|---|
| [**crossly-zapier**](https://github.com/crossly-dev/crossly-zapier) | Zapier integration: instant triggers and actions. |
| [**crossly-make**](https://github.com/crossly-dev/crossly-make) | Make.com custom app. |
| [**crossly-n8n**](https://github.com/crossly-dev/crossly-n8n) | n8n community nodes. |
| [**crossly-pipedream**](https://github.com/crossly-dev/crossly-pipedream) | Pipedream sources and actions. |
| [**crossly-activepieces**](https://github.com/crossly-dev/crossly-activepieces) | Activepieces piece. |
| [**crossly-sheets**](https://github.com/crossly-dev/crossly-sheets) | Google Sheets add-on: pull, bulk-edit and push inventory. |
| [**crossly-airtable**](https://github.com/crossly-dev/crossly-airtable) | Airtable extension. |
| [**crossly-recipes**](https://github.com/crossly-dev/crossly-recipes) | 44 ready-to-import automation recipes, validated against the live catalog. |
| [**crossly-automations**](https://github.com/crossly-dev/crossly-automations) | Community automation recipes, per marketplace. Contributions welcome. |

### Buyer API and apps

| Repo | What it is |
|---|---|
| [**crossly-buyer-tools**](https://github.com/crossly-dev/crossly-buyer-tools) | Restock and price monitors, auto-checkout, catalog sync and a deal scanner on the buyer API. |
| [**crossly-releases**](https://github.com/crossly-dev/crossly-releases) | Desktop app installers and auto-update artifacts. Downloads: [crossly.net/downloads](https://crossly.net/downloads). |

<details>
<summary>Archived repos</summary>

- `crossly-buyer-sdk`, `crossly-buyer-cli`, `crossly-buyer-mcp`: moved into the `buyer/` folder of [crossly-sdk](https://github.com/crossly-dev/crossly-sdk/tree/main/buyer), [crossly-cli](https://github.com/crossly-dev/crossly-cli/tree/main/buyer) and [crossly-mcp](https://github.com/crossly-dev/crossly-mcp/tree/main/buyer). The npm package names are unchanged.
- `crossly-sdk-gen`: retired. Each language SDK now regenerates and releases from its own `crossly-<language>` repo.

</details>

---

<p align="center">
  Found a bug? Open an issue in that repo (<a href="https://github.com/crossly-dev/.github/blob/main/CONTRIBUTING.md">contributing</a> · <a href="https://github.com/crossly-dev/.github/blob/main/SUPPORT.md">support</a> · <a href="https://github.com/crossly-dev/.github/blob/main/CODE_OF_CONDUCT.md">code of conduct</a>). Security issue? See our <a href="https://github.com/crossly-dev/.github/blob/main/SECURITY.md">security policy</a>.
</p>
