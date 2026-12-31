# Spork (`spork.run`)

One REST API, CLI, and hosted OAuth 2.1 MCP server for 8 everyday web, browser, image, and audio tasks — behind a single credit wallet (`$0.005` per standard call, 1,000 free trial credits on signup, no card required, 0 credits charged on failure).

- **Website & Docs:** [spork.run](https://spork.run) · [API Reference](https://spork.run/docs) · [OpenAPI 3.1](https://api.spork.run/openapi.json) · [`llms.txt`](https://spork.run/llms.txt)
- **Hosted Remote MCP:** `https://mcp.spork.run/mcp` (OAuth 2.1 + spend caps) · `https://mcp.spork.run/try` (keyless sandbox, 10 free calls/week)
- **Free Online Tools:** [HTML to PDF](https://spork.run/convert/html-to-pdf) · [URL to Markdown](https://spork.run/convert/url-to-markdown) · [Website Screenshot](https://spork.run/convert/website-screenshot) · [Audio to Text & SRT](https://spork.run/convert/audio-to-text) · [Image Converters & Background Removal](https://spork.run/convert)

## 8 Tools, One Credit Wallet

| Tool | Endpoint | What it does |
| :--- | :--- | :--- |
| **Website Screenshot** | `POST /v1/screenshot` | Desktop, mobile, full-page, selector capture, banner blocking |
| **HTML / URL to PDF** | `POST /v1/pdf` | Print-ready Chromium PDFs with headers, footers, margins, and CSS (`store: false` binary) |
| **URL & Doc to Markdown** | `POST /v1/markdown` | JS-rendered webpages plus PDF, DOCX, XLSX, and CSV to clean Markdown |
| **URL to JSON** | `POST /v1/extract` | Schema-validated structured JSON extraction from live webpages |
| **Background Removal** | `POST /v1/bg-remove` | BiRefNet cutouts with transparent PNG, solid color, or backdrop |
| **Image Transform & Upscale** | `POST /v1/image` | Resize, crop, AVIF/WebP/PNG/JPEG conversion, watermark, Real-ESRGAN upscale |
| **Audio Transcription** | `POST /v1/transcribe` | Whisper transcription to JSON, text, SRT, or VTT (zero retention) |
| **Image Generation** | `POST /v1/generate` | Text-to-image generation powered by FLUX.2 |

## Official SDKs & CLI

All SDKs are zero-dependency (or minimal stdlib-first) and stay in sync with [`openapi.json`](https://api.spork.run/openapi.json).

| Language / Tool | Package | Docs | Repo |
| :--- | :--- | :--- | :--- |
| **TypeScript / JS** | [`@spork-run/sdk`](https://www.npmjs.com/package/@spork-run/sdk) · [JSR](https://jsr.io/@spork-run/sdk) | [spork.run/sdk/typescript](https://spork.run/sdk/typescript) | [spork-js](https://github.com/spork-run/spork-js) |
| **Python** | [`spork-run`](https://pypi.org/project/spork-run/) | [spork.run/sdk/python](https://spork.run/sdk/python) | [spork-python](https://github.com/spork-run/spork-python) |
| **Go** | [`github.com/spork-run/spork-go`](https://pkg.go.dev/github.com/spork-run/spork-go) | [spork.run/sdk/go](https://spork.run/sdk/go) | [spork-go](https://github.com/spork-run/spork-go) |
| **PHP** | [`spork-run/spork-php`](https://packagist.org/packages/spork-run/spork-php) | [spork.run/sdk/php](https://spork.run/sdk/php) | [spork-php](https://github.com/spork-run/spork-php) |
| **Ruby** | [`spork-run`](https://rubygems.org/gems/spork-run) | [spork.run/sdk/ruby](https://spork.run/sdk/ruby) | [spork-ruby](https://github.com/spork-run/spork-ruby) |
| **Rust** | [`spork-run`](https://crates.io/crates/spork-run) | [spork.run/sdk/rust](https://spork.run/sdk/rust) | [spork-rust](https://github.com/spork-run/spork-rust) |
| **.NET / C#** | [`Spork.Run`](https://www.nuget.org/packages/Spork.Run) | [spork.run/sdk/dotnet](https://spork.run/sdk/dotnet) | [spork-dotnet](https://github.com/spork-run/spork-dotnet) |
| **CLI & Container** | [`@spork-run/cli`](https://www.npmjs.com/package/@spork-run/cli) · [Homebrew](https://github.com/spork-run/homebrew-tap) · [`ghcr.io/spork-run/cli`](https://github.com/spork-run/spork-cli/pkgs/container/cli) | [spork.run/sdk/cli](https://spork.run/sdk/cli) | [spork-cli](https://github.com/spork-run/spork-cli) |

## GitHub Actions, Starters & Integrations

- **GitHub Marketplace Actions (Node 24, zero deps):**
  - [Spork Website Screenshot](https://github.com/marketplace/actions/spork-website-screenshot) ([`screenshot-action`](https://github.com/spork-run/screenshot-action))
  - [Spork HTML to PDF](https://github.com/marketplace/actions/spork-html-to-pdf) ([`html-to-pdf-action`](https://github.com/spork-run/html-to-pdf-action))
  - [Spork Web & Media Tools](https://github.com/marketplace/actions/spork-web-media-tools) ([`spork-action`](https://github.com/spork-run/spork-action))
  - Setup & workflow examples: [spork.run/automations/github-actions](https://spork.run/automations/github-actions)
- **Starter Templates:**
  - [Next.js / Vercel HTML-to-PDF Starter](https://github.com/spork-run/vercel-html-to-pdf-starter) — [Live Demo](https://vercel-html-to-pdf-starter.vercel.app) (zero Puppeteer 250 MB OOMs)
  - [Cloudflare Workers PDF & Screenshot Starter](https://github.com/spork-run/cloudflare-pdf-starter)
- **AI Agents & IDEs:**
  - [Spork Plugin & Skills Bundle](https://github.com/spork-run/spork-plugin) (`npx skills add spork-run/spork-plugin`) · [ChatGPT Plugins](https://chatgpt.com/plugins/plugin_asdk_app_6b27387b52ac819188ffe1867d09f9e1) · [Claude Connectors](https://claude.ai/directory/spork) · [Perplexity Computer](https://www.perplexity.ai/plugins/connectors/spork) · [Hermes Marketplace](https://hermesagent.com/marketplace/spork)
  - [VS Code Extension (`Spork.spork-mcp`)](https://marketplace.visualstudio.com/items?itemName=Spork.spork-mcp) ([source](https://github.com/spork-run/vscode-spork)) · [Zed Extension (`zed-spork`)](https://github.com/spork-run/zed-spork)
- **Workflow Automation:** [n8n Verified Community Node (`n8n-nodes-spork`)](https://www.npmjs.com/package/n8n-nodes-spork) ([source](https://github.com/spork-run/n8n-nodes-spork)) · [Zapier (`zapier-spork`)](https://github.com/spork-run/zapier-spork)