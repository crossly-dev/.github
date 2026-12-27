<p align="center">
  <a href="https://crossly.net"><img src="https://crossly.net/logo.png" alt="Crossly" height="72"></a>
</p>

<h3 align="center">List once. Sell everywhere.</h3>

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly" height="28"></a><br>
  <a href="https://www.npmjs.com/package/@crossly/sdk"><img src="https://img.shields.io/npm/v/@crossly/sdk?label=%40crossly%2Fsdk" alt="@crossly/sdk on npm" height="20"></a>
  <a href="https://pypi.org/project/langchain-crossly/"><img src="https://img.shields.io/pypi/v/langchain-crossly?label=langchain-crossly" alt="langchain-crossly on PyPI" height="20"></a>
  <a href="https://www.npmjs.com/package/create-crossly-app"><img src="https://img.shields.io/npm/v/create-crossly-app?label=create-crossly-app" alt="create-crossly-app on npm" height="20"></a>
  <a href="https://github.com/crossly-dev/crossly-sdk/blob/main/LICENSE"><img src="https://img.shields.io/github/license/crossly-dev/crossly-sdk" alt="License" height="20"></a>
</p>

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

Two APIs, one account. The **seller API** runs a store: inventory, listings, crossposting, orders and automations. The **buyer API** is for shoppers: cart, orders, wishlists, offers and cashback. Every repo below is MIT-licensed unless it says otherwise. Published packages are listed on the org's [Packages](https://github.com/orgs/crossly-dev/packages) page.

### Install

```bash
npm i @crossly/sdk              # TypeScript SDK (seller API)
pip install langchain-crossly   # LangChain tools
npx create-crossly-app          # starter apps
```

MCP server for any AI agent: `https://crossly.net/mcp` (OAuth sign-in). Guide: [crossly.net/docs/mcp-agent](https://crossly.net/docs/mcp-agent).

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

### AI agents and coding assistants

The Crossly MCP servers (seller and buyer) are `crossly-mcp`, listed under Start here. Guide: [crossly.net/docs/mcp-agent](https://crossly.net/docs/mcp-agent).

| Repo | What it is |
|---|---|
| [**crossly-claude-plugin**](https://github.com/crossly-dev/crossly-claude-plugin) | Claude Code plugin: crosspost, daily sales report, offers and stock fixes through the hosted MCP server. |
| [**crossly-skills**](https://github.com/crossly-dev/crossly-skills) | Claude Code plugin marketplace of Agent Skills for building on Crossly. |
| [**crossly-cursor-plugin**](https://github.com/crossly-dev/crossly-cursor-plugin) | Crossly plugin for Cursor. |
| [**crossly-opencode**](https://github.com/crossly-dev/crossly-opencode) | Crossly for OpenCode: hosted MCP server, skills and commands. |
| [**crossly-gemini**](https://github.com/crossly-dev/crossly-gemini) | Crossly extension for Gemini CLI. |
| [**crossly-kiro**](https://github.com/crossly-dev/crossly-kiro) | Crossly power for Kiro. |
| [**crossly-zed**](https://github.com/crossly-dev/crossly-zed) | The Crossly MCP server in Zed's Agent Panel. |
| [**crossly-ai-rules**](https://github.com/crossly-dev/crossly-ai-rules) | AGENTS.md plus Cursor, Copilot, Windsurf, Cline, Gemini CLI, Zed and Aider rules for the Crossly API. |
| [**crossly-hf-space**](https://github.com/crossly-dev/crossly-hf-space) | Hugging Face Space: a read-only Crossly MCP server built with Gradio. |

### AI frameworks

| Repo | What it is |
|---|---|
| [**langchain-crossly**](https://github.com/crossly-dev/langchain-crossly) | LangChain tools (Python). |
| [**langchain-crossly-js**](https://github.com/crossly-dev/langchain-crossly-js) | LangChain.js tools (`@crossly/langchain`). |
| [**llama-index-tools-crossly**](https://github.com/crossly-dev/llama-index-tools-crossly) | LlamaIndex tool spec. |
| [**crewai-crossly**](https://github.com/crossly-dev/crewai-crossly) | CrewAI tools. |
| [**crossly-ai-sdk**](https://github.com/crossly-dev/crossly-ai-sdk) | Vercel AI SDK tools. |
| [**crossly-dify**](https://github.com/crossly-dev/crossly-dify) | Dify plugin. |

### Editors and IDEs

Check Crossly automation recipes and workflow files as you type: schema validation, did-you-mean fixes, hover docs and snippets. Guide: [crossly.net/docs/api-automation](https://crossly.net/docs/api-automation).

| Repo | What it is |
|---|---|
| [**crossly-vscode**](https://github.com/crossly-dev/crossly-vscode) | VS Code extension. |
| [**crossly-jetbrains**](https://github.com/crossly-dev/crossly-jetbrains) | IntelliJ IDEA, WebStorm, PyCharm and other JetBrains IDEs. |
| [**crossly-visualstudio**](https://github.com/crossly-dev/crossly-visualstudio) | Visual Studio 2022 and 2026, plus the MCP server for Copilot. |
| [**crossly-eclipse**](https://github.com/crossly-dev/crossly-eclipse) | Eclipse IDE plugin. |
| [**crossly-sublime**](https://github.com/crossly-dev/crossly-sublime) | Sublime Text 4 package. |
| [**crossly.nvim**](https://github.com/crossly-dev/crossly.nvim) | Neovim plugin. |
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
| [**.github**](https://github.com/crossly-dev/.github) | Community health files and the Crossly badges for every repo. |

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

### No-code automation, spreadsheets and apps

| Repo | What it is |
|---|---|
| [**crossly-zapier**](https://github.com/crossly-dev/crossly-zapier) | Zapier integration: instant triggers and actions. |
| [**crossly-make**](https://github.com/crossly-dev/crossly-make) | Make.com custom app. |
| [**crossly-n8n**](https://github.com/crossly-dev/crossly-n8n) | n8n community nodes. |
| [**crossly-pipedream**](https://github.com/crossly-dev/crossly-pipedream) | Pipedream sources and actions. |
| [**crossly-activepieces**](https://github.com/crossly-dev/crossly-activepieces) | Activepieces piece. |
| [**crossly-sheets**](https://github.com/crossly-dev/crossly-sheets) | Google Sheets add-on: pull, bulk-edit and push inventory. |
| [**crossly-airtable**](https://github.com/crossly-dev/crossly-airtable) | Airtable extension. |
| [**crossly-power-platform**](https://github.com/crossly-dev/crossly-power-platform) | Power Automate, Power Apps, Logic Apps and Copilot Studio connector. |
| [**crossly-stripe-app**](https://github.com/crossly-dev/crossly-stripe-app) | Stripe app: record your Stripe sales in Crossly and delist everywhere else. |
| [**crossly-recipes**](https://github.com/crossly-dev/crossly-recipes) | 44 ready-to-import automation recipes, validated against the live catalog. |
| [**crossly-automations**](https://github.com/crossly-dev/crossly-automations) | Community automation recipes, per marketplace. Contributions welcome. |

### Buyer API, partners and the desktop app

| Repo | What it is |
|---|---|
| [**crossly-buyer-tools**](https://github.com/crossly-dev/crossly-buyer-tools) | Restock and price monitors, auto-checkout, catalog sync and a deal scanner on the buyer API. |
| [**crossly-releases**](https://github.com/crossly-dev/crossly-releases) | Desktop app installers and auto-update artifacts. Downloads: [crossly.net/downloads](https://crossly.net/downloads). |
| [**crossly-connect-react-native**](https://github.com/crossly-dev/crossly-connect-react-native) · [**crossly-connect-flutter**](https://github.com/crossly-dev/crossly-connect-flutter) | Crossly Connect SDKs for partner apps ([crossly.net/partners](https://crossly.net/partners)). |
| [**crossly-connect-android**](https://github.com/crossly-dev/crossly-connect-android) · [**crossly-connect-ios**](https://github.com/crossly-dev/crossly-connect-ios) | Crossly Connect SDKs for native partner apps. |

<details>
<summary>Archived repos</summary>

- `crossly-buyer-sdk` and `crossly-buyer-cli` (archived) and `crossly-buyer-mcp` (removed): moved into the `buyer/` folder of [crossly-sdk](https://github.com/crossly-dev/crossly-sdk/tree/main/buyer), [crossly-cli](https://github.com/crossly-dev/crossly-cli/tree/main/buyer) and [crossly-mcp](https://github.com/crossly-dev/crossly-mcp/tree/main/buyer). The npm package names are unchanged.
- `crossly-sdk-gen`: retired. Each language SDK now regenerates and releases from its own `crossly-<language>` repo.

</details>

---

<p align="center">
  Found a bug? Open an issue in that repo (<a href="https://github.com/crossly-dev/.github/blob/main/CONTRIBUTING.md">contributing</a> · <a href="https://github.com/crossly-dev/.github/blob/main/SUPPORT.md">support</a> · <a href="https://github.com/crossly-dev/.github/blob/main/CODE_OF_CONDUCT.md">code of conduct</a>). Security issue? See our <a href="https://github.com/crossly-dev/.github/blob/main/SECURITY.md">security policy</a>.
</p>

---

<p align="center">
  <a href="https://crossly.net"><img src="https://raw.githubusercontent.com/crossly-dev/.github/main/badges/crossly.svg" alt="Crossly"></a>
</p>
<p align="center">
  <b>Crossly</b>: list once, sell everywhere.<br>
  <a href="https://crossly.net">Website</a> · <a href="https://crossly.net/docs">API docs</a> · <a href="https://github.com/crossly-dev/crossly-sdk">SDK</a> · <a href="https://github.com/crossly-dev/crossly-cli">CLI</a> · <a href="https://github.com/crossly-dev/crossly-mcp">MCP</a> · <a href="https://github.com/crossly-dev">All repos</a>
</p>
