# UCP Ecosystem [![GitHub Stars](https://img.shields.io/github/stars/Full-Vibe/ucp-ecosystem?style=flat&logo=github)](https://github.com/Full-Vibe/ucp-ecosystem/stargazers) [![GitHub Last Commit](https://img.shields.io/github/last-commit/Full-Vibe/ucp-ecosystem?style=flat)](https://github.com/Full-Vibe/ucp-ecosystem/commits) [![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Full-Vibe/ucp-ecosystem/pulls)

> The open registry of [Universal Commerce Protocol (UCP)](https://ucp.dev) tools, merchants, platforms, and resources.

**This data powers [ucplist.ai](https://ucplist.ai)** — the most comprehensive UCP directory on the web.

---

## Contents

- [Platforms](#️-platforms)
- [Payment Handlers](#-payment-handlers)
- [Developer Tools](#-developer-tools)
- [Merchants](#-merchants)
- [Agent Integrations](#-agent-integrations)
- [Structured Data](#structured-data)
- [Contributing](#contributing)

---

## 🏗️ Platforms

- **[Shopify](https://www.shopify.com)** — Leading e-commerce platform with native UCP checkout support for millions of merchants worldwide.
- **[Google Shopping](https://shopping.google.com)** — Google's shopping platform with UCP integration for AI-agent-driven product discovery and purchase.
- **[Etsy](https://www.etsy.com)** — Handmade and vintage marketplace with UCP integration for unique product discovery by AI shopping agents.
- **[Wayfair](https://www.wayfair.com)** — Home goods and furniture retailer supporting UCP for agent-assisted shopping of large-format items.
- **[Target](https://www.target.com)** — Major US retailer with UCP-enabled checkout supporting AI-driven product discovery and same-day delivery.
- **[Walmart](https://www.walmart.com)** — World's largest retailer with UCP checkout enabling AI-assisted shopping across millions of SKUs.
- **[Salesforce Agentforce Commerce](https://www.salesforce.com/news/stories/google-universal-commerce-protocol-support-announcement/)** — Salesforce announced native UCP support for Agentforce Commerce merchants, enabling AI-driven shopping journeys across Google AI surfaces. *(announced March 2026)*
- **[Commerce Inc (BigCommerce)](https://www.commerce.com)** — Eligible BigCommerce stores can now offer UCP-powered direct checkout in Google Search AI Mode and Gemini. [Announcement](https://investors.bigcommerce.com/news-releases/news-release-details/commerce-enables-bigcommerce-merchants-integrate-ucp-across/). *(Available December 2026)*
- **[Amazon](https://www.amazon.com)** — World's largest e-commerce marketplace and UCP Tech Council member (joined April 2026), bringing hundreds of millions of shoppers and sellers into the agentic commerce ecosystem. *(Tech Council April 2026)*
- **[Google Universal Cart](https://shopping.google.com)** — Google's cross-merchant shopping cart, available in the US across Search and the Gemini app with UCP-powered checkout. *(US launch October 2026)*
- **[YouTube Ads UCP Checkout](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/)** — Google is rolling out UCP-powered Google Pay checkout in YouTube ads on mobile and connected TV in the US. *(Announced December 10, 2026)*

- **[WooCommerce](https://woocommerce.com)** — WooCommerce 11.4 adds opt-in UCP shopping so AI assistants can search catalogs, build carts, apply coupons, and start checkout.

## 💳 Payment Handlers

- **[Stripe](https://stripe.com)** — Payment infrastructure provider with first-class UCP payment token exchange and checkout integration.
- **[Adyen](https://www.adyen.com)** — Global payment platform supporting UCP transactions across 150+ currencies and local payment methods.
- **[Visa](https://www.visa.com)** — Global payment network enabling secure UCP payment token exchange across its worldwide card network.
- **[Mastercard](https://www.mastercard.com)** — Payment network with UCP-compatible tokenized payment capabilities for secure agent-driven transactions.
- **[American Express](https://www.americanexpress.com)** — Premium payment network supporting UCP token exchange with enhanced purchase protections for agent-driven commerce.
- **[PayPal](https://www.paypal.com)** — Digital payments platform with UCP checkout and payment token exchange for seamless agent-assisted purchases.
- **[Square](https://squareup.com)** — Commerce and payments platform bringing UCP-aligned local food ordering to Square sellers through ChatGPT, Claude, and future AI channels. *(Announced July 2026)*
- **[Worldline](https://worldline.com)** — Worldline reported UCP availability for its e-commerce merchants in its [October 27 quarterly update](https://www.globenewswire.com/news-release/2026/10/27/3389497/0/en/worldline-q3-2026-revenue-north-star-2030-execution-delivering-tangible-progress-across-all-businesses.html). No public merchant endpoint was verified. *(Added October 2026)*
- **[Worldpay](https://www.worldpay.com)** — Global payment technology company supporting UCP transactions with broad acquiring and processing capabilities.
- **[Ant International](https://www.antgroup.com)** — Global payments and wallet network listed as a UCP ecosystem endorser, bringing Alipay+ and cross-border payment reach to agentic commerce.
- **[Nexi Group](https://www.nexigroup.com)** — European payment network collaborating with Google Cloud to drive UCP-powered agentic commerce across Europe.
- **[Splitit](https://www.splitit.com)** — Card-linked installment payments platform backing UCP to enable flexible pay-over-time options in agentic commerce flows. *(Added 2026-03-05)*
- **[Affirm](https://www.affirm.com)** — Buy now, pay later platform integrated with Google Pay and UCP for installment financing at checkout within AI-assisted commerce flows. *(Announced Google Marketing Live, May 2026)*
- **[Klarna](https://www.klarna.com)** — Global BNPL leader integrated with Google Pay and UCP, enabling flexible pay-over-time options in agentic checkout flows. *(Announced Google Marketing Live, May 2026)*

## 🔧 Developer Tools

- **[UCP Conformance Action](https://github.com/saschawitaseck/ucp-conformance-action)** — Unofficial GitHub Action that runs the official UCP conformance suite against a test server and gates CI on failures. *(Added December 2026)*
- **[Qoliber UCP Catalog](https://github.com/qoliber/ucp)** — Open-source Magento module for UCP catalog discovery, search, lookup, and product detail over REST; no checkout or payments. *(Added December 2026)*
- **[Qoliber UCP MCP](https://github.com/qoliber/ucp-mcp)** — Optional MCP transport for the Qoliber Magento UCP catalog, exposing search, lookup, and product-detail tools. *(Added December 2026)*
- **[ucp-ap2-go](https://github.com/abcubed3/ucp-ap2-go)** — Go SDK for UCP client and merchant flows with AP2 verification, REST/MCP transports, and checkout examples. *(Added December 2026)*
- **[ucp-ruby](https://github.com/rociiu/ucp-ruby)** — Independent Ruby SDK with generated protocol models, offline schema validation, and an experimental REST runtime. Not an official UCP SDK. *(Added December 2026)*

- **[UCP Python SDK (Official)](https://github.com/Universal-Commerce-Protocol/python-sdk)** — The official Python library for UCP with Pydantic models, maintained by the UCP organization.
- **[UCP Specification](https://github.com/Universal-Commerce-Protocol/ucp)** — Official Universal Commerce Protocol specification and documentation repository maintained by the UCP organization.
- **[UCP JavaScript SDK (Official)](https://github.com/Universal-Commerce-Protocol/js-sdk)** — Official generated TypeScript types and Zod schemas for validating UCP payloads.
- **[UCP Schema](https://github.com/Universal-Commerce-Protocol/ucp-schema)** — Official CLI and library for composing, resolving, linting, and validating UCP JSON Schema payloads.
- **[UCP Conformance Test Suite](https://github.com/Universal-Commerce-Protocol/conformance)** — Official integration tests for validating a running merchant server against configured UCP scenarios.
- **[UCP Samples Repository](https://github.com/Universal-Commerce-Protocol/samples)** — Official sample implementations for UCP services and transports.
- **[UCPStore](https://ucpstore.dev)** — Service that transforms existing e-commerce stores (Shopify, WooCommerce, BigCommerce) into UCP-compatible endpoints.
- **[Shopify Agentic Commerce with UCP](https://shopify.dev/docs/agents)** — Shopify's official agentic commerce documentation and UCP CLI flow for searching catalogs, building carts, creating checkouts, and tracking orders.
- **[UCP Checker](https://ucpchecker.com)** — Unofficial industry-standard validator that lints live UCP manifests for schema compliance and tests API latency.
- **[UCP Lighthouse](https://ucp.rest)** — Schema validator for UCP and community payloads, ensuring AI-era agentic commerce readiness.
- **[UCP Doctor](https://doctor.awesomeucp.com)** — Diagnostic tool for validating UCP implementations with detailed compliance reports.
- **[UCP Merchants](https://merchants.awesomeucp.com)** — Directory of verified UCP-enabled merchants compatible with AI shopping agents. *(Added 2026-05-06)*
- **[UCP.tools](https://ucptools.dev)** — Free UCP profile validator and generator checking Schema.org compliance and product feed quality.
- **[UCPHub Readiness Checker](https://checker.ucphub.ai)** — Free API-first UCP readiness checker that grades storefronts A-F and validates UCP documents against current schemas. *(Added August 2026)*
- **[Magento 2 UCP Module](https://github.com/magebitcom/magento2-universal-commerce-module)** — Universal Commerce Protocol implementation for Magento 2 and Adobe Commerce.
- **[UCP Go SDK](https://github.com/dhananjay2021/ucp-go-sdk)** — Community Go SDK for the Universal Commerce Protocol.
- **[ucp-go Schema SDK](https://github.com/chaz8081/ucp-go)** — Schema-generated Go SDK for UCP 2026-04-08 with built-in validation and zero runtime dependencies. *(Added August 2026)*
- **[MCPG UCP Payment Plugin](https://github.com/mcpg-dev/mcpg-plugin-payment-ucp)** — MCPG gateway plugin that gates purchasing tools behind merchant-discovered UCP checkout and completed payment. *(Added August 2026)*
- **[UCP Printing Press CLI](https://github.com/mvanhorn/printing-press-library/tree/main/library/commerce/ucp)** — Agent-native Go CLI for checking UCP merchant manifests and interacting with merchants over REST or MCP. *(Added August 2026)*
- **[QWED UCP](https://github.com/QWED-AI/qwed-ucp)** — Verification tool for UCP transactions that catches AI math errors before payment.
- **[Mastercard Verifiable Intent](https://www.mastercard.com/us/en/news-and-trends/stories/2026/verifiable-intent.html)** — Open-source trust framework creating tamper-resistant records of AI agent authorizations, aligned with UCP and AP2 standards. *(Added 2026-03-05)*
- **[Google Ask Advisor](https://ads.google.com)** — Google's conversational AI assistant embedded into Merchant Center, Ads, and Analytics; helps brands optimize for AI-driven search and UCP-powered shopping surfaces. *(Announced Google Marketing Live 2026, May 20)*
- **[Google UCP Merchant Guide](https://developers.google.com/merchant/ucp)** — Google's official merchant guide for implementing UCP to enable direct buying from AI Mode in Search and Gemini.
- **[Google Direct Offers](https://ads.google.com)** — UCP-integrated Google ad format that lets merchants surface exclusive promotions with native one-tap checkout in Search and YouTube Shopping campaigns. *(Announced Google Marketing Live 2026, May 20)*
- **[UCP Cart Capability](https://ucp.dev/draft/specification/cart/)** — New optional UCP spec capability (March 2026) enabling AI agents to add multiple items to a shopping cart in one operation, matching how human shoppers behave.
- **[UCP Catalog Capability](https://ucp.dev/draft/specification/catalog/)** — New optional UCP spec capability (March 2026) allowing AI agents to retrieve real-time product details from retailer catalogs, including variants, inventory, and pricing.
- **[Shopify UCP CLI](https://github.com/Shopify/ucp-cli)** — Official Shopify command-line shopping skill for AI agents, with product search, cart, checkout handoff, and order tracking commands. *(Added June 2026)*
- **[VirtoCommerce UCP Module](https://github.com/VirtoCommerce/vc-module-ucp)** — VirtoCommerce module repository for adding Universal Commerce Protocol support to VirtoCommerce storefronts. *(Added June 2026)*
- **[Agentic Commerce Skills](https://github.com/fxp/agentic-commerce-skills)** — Agent skill library mapping UCP checkout, identity, fulfillment, discount, order, and AP2 workflows into reusable SKILL.md files. *(Added June 2026)*
- **[NVIDIA Retail Agentic Commerce Blueprint](https://github.com/NVIDIA-AI-Blueprints/Retail-Agentic-Commerce)** — NVIDIA AI Blueprint reference implementation for ACP and UCP merchant-controlled checkout, delegated payments, Apps SDK MCP, and agent orchestration. *(Added June 2026)*
- **[UCP + AP2 Reference Suite](https://github.com/victordov/ucp-demo)** — TypeScript demo suite implementing UCP 2026-04-08 and AP2 across shopping agent, merchant, credentials provider, and PSP services. *(Added June 2026)*
- **[Google UCP Developer Docs](https://developers.google.com/pay/api/universal-commerce-protocol/overview)** — Official Google Pay developer documentation for Universal Commerce Protocol integration and implementation concepts. *(Added June 2026)*
- **[TYPO3 UCP Integration](https://github.com/dirnbauer/typo3-ucp-integration)** — Open-source TYPO3 v14 extension that publishes a UCP merchant manifest, catalog, simulated checkout, and agent checkout UI. *(Added June 2026)*
- **[Fondouk PrestaShop Module](https://fondouk.dev)** — Open-source PrestaShop module that exposes UCP discovery, REST, and MCP catalog endpoints for AI shopping agents. *(Added August 2026)*
- **[UCP Identity Linking](https://ucp.dev/latest/specification/identity-linking/)** — UCP spec capability (March 2026) preserving shopper loyalty and member benefits (pricing, free shipping) across UCP-integrated platforms.
- **[Shopify Checkout WebMCP](https://shopify.dev/docs/agents/carts-and-checkout/checkout-webmcp)**: Browser tools implementing UCP checkout for reading and updating the buyer's active checkout, then submitting it after buyer confirmation. *(Released September 28, 2026)*
- **[UCP Lodging Booking Capability](https://ucp.dev/draft/specification/lodging/booking/)**: Official draft capability for lodging reservation sessions, guest assignments, payment schedules, and cancellation policies. *(Draft announced September 25, 2026)*
- **[AgentBI](https://agentbi.tech)** — Open-source website and CLI scanner that checks UCP manifests alongside AI-agent access and product structured data. Its score is heuristic and does not test completed checkout. *(Added October 2026)*
- **[Agentic Commerce UCP Clients](https://github.com/agentic-commerce-lab/commerce-client-sdk)** — Open-source TypeScript and Python REST clients for UCP discovery and commerce operations. Version 0.1.0 is available as a source release; npm and PyPI publication is not yet confirmed. *(Added October 2026)*
- **[agent-audit](https://github.com/devladpopov/agent-audit)** — Open-source storefront readiness scanner covering UCP discovery and related agent-access signals. Its score does not verify a completed checkout. *(Added October 2026)*
- **[Portage](https://github.com/tomtom87/Portage)** — Open-source shopping-agent CLI and Ruby merchant gems for UCP and MCP, with a Claude Code plugin and merchant adapters. Purchases require shopper approval. *(Added October 2026)*
- **[Vercel Shop](https://vercel.shop)** — Open-source Next.js storefront template for Shopify that forwards merchant UCP discovery and MCP endpoints for shopping agents. [Vercel announced general availability](https://vercel.com/blog/vercel-and-shopify-make-agents-first-class-shoppers) on October 16, 2026.

- **[Stripe Link CLI](https://github.com/stripe/link-cli)**: Stripe agent-wallet CLI with UCP catalog search and checkout commands. [UCP checkout updates](https://github.com/stripe/link-cli/pull/518) shipped November 6, 2026.
- **[Perform.AI UCP and ACP Readiness Checker](https://www.perform.ai/products/ai-commerce-visibility/ucp-checker)** — Free storefront scanner with 147 published-spec and web checks; its readiness score does not prove a completed purchase. *(Launched November 18, 2026)*
- **[UCP Food Checkout Capability](https://ucp.dev/draft/specification/food/checkout/)** — Official draft for prepared-food checkout sessions, with fulfillment and tip extensions. It is not a stable release. *(Draft announced November 13, 2026)*
- **[UCP Agentic Shopping Demo](https://github.com/resistorsoftware/ucp-agentic-demo)** — Browser and CLI demo using a live Shopify store for UCP discovery, catalog, cart, checkout creation, and buyer handoff. It does not complete payment. *(Added November 2026)*
- **[GoodTerms](https://github.com/Jagga-tech/Good-Terms)** — Public prototype that checks Shopify store policies against a buyer's conditions using UCP catalog and Ask calls, then hands off to merchant checkout. *(Added November 2026)*
- **[UCP Supplier Gateway](https://github.com/swapnull-in/ucp-supplier-gateway)** — Open-source B2B reference gateway for UCP catalog, cart, checkout, order, and draft quote flows over REST and MCP. Its SAP Commerce OCC adapter is mocked; it is not production-ready. *(Added November 26, 2026)*

- **[MuseConnect](https://wordpress.org/plugins/museconnect/)** — Open-source WooCommerce plugin exposing a UCP profile, catalog reads, and checkout handoff. Autonomous Stripe checkout is opt-in with strict signature verification. *(Added December 2026)*
- **[UCP catalog](https://ucpcatalog.anysdui.dev/)** — Searchable catalog of shops publishing UCP profiles, with JSON data, an API, and MCP shop-discovery tools. *(Added December 2026)*

- **[Barker](https://github.com/Refactor-Circus/Barker)** — Laravel package exposing UCP discovery, catalog and location capabilities over REST and MCP; checkout is not implemented.
- **[store2ucp](https://github.com/MN-987/store2ucp)** — Early-stage tool that scrapes product pages and serves a UCP catalog over REST and MCP; no checkout or payments.
- **[UCP Feed Diff](https://github.com/raulkr/ucp-feed-diff)** — Offline checker for Google Merchant Center feed changes affecting UCP checkout and cart eligibility.
- **[UCP and PAP Merchant Reference Examples](https://github.com/frontvia/ucp-pap-merchant-examples)** — Community UCP merchant-profile examples and validator for WooCommerce, Medusa and custom-store adapters.

## 🛒 Merchants

- **[KONG](https://www.kongcompany.com/)** — Named by Google as a BigCommerce merchant onboarding to UCP checkout on Google; a live merchant endpoint was not independently verified. [Source](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/). *(Announced December 2026)*
- **[SharkNinja](https://www.sharkninja.com/)** — Named by Google as a Salesforce-powered merchant onboarding to UCP checkout on Google; a live merchant endpoint was not independently verified. [Source](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/). *(Announced December 2026)*

- **[Nike](https://www.nike.com)** — Global sportswear brand with UCP checkout enabling AI-assisted shopping across footwear, apparel, and equipment.
- **[Allbirds](https://www.allbirds.com)** — Sustainable footwear brand with UCP-enabled checkout for eco-conscious AI-assisted shopping.
- **[Warby Parker](https://www.warbyparker.com)** — Eyewear brand supporting UCP checkout with virtual try-on and prescription management capabilities.
- **[Glossier](https://www.glossier.com)** — Beauty and skincare brand with UCP integration for personalized product recommendations via AI agents.
- **[Everlane](https://www.everlane.com)** — Transparent pricing fashion brand with UCP checkout showcasing radical cost transparency to AI agents.
- **[Casper](https://casper.com)** — Sleep products brand with UCP support for agent-assisted mattress and bedding purchases.
- **[Away](https://www.awaytravel.com)** — Travel and luggage brand with UCP-enabled checkout for AI-assisted travel gear shopping.
- **[Bombas](https://bombas.com)** — Comfort-focused sock and apparel brand with UCP checkout supporting subscription and bulk orders.
- **[Outdoor Voices](https://www.outdoorvoices.com)** — Activewear brand with UCP integration for AI-assisted athletic apparel shopping.
- **[ThirdLove](https://www.thirdlove.com)** — Inclusive lingerie brand with UCP checkout featuring AI-assisted fit finding and size recommendations.
- **[Best Buy](https://www.bestbuy.com)** — Major electronics retailer and UCP endorser enabling AI-assisted shopping across consumer electronics and appliances.
- **[Flipkart](https://www.flipkart.com)** — India's leading e-commerce marketplace and a named UCP endorser across electronics, fashion, home, and general merchandise.
- **[Sephora](https://www.sephora.com)** — Global beauty retailer supporting UCP for AI-driven product discovery across skincare, makeup, and fragrance.
- **[Shopee](https://shopee.com)** — Southeast Asian e-commerce marketplace listed as a UCP ecosystem endorser for AI-assisted shopping across regional catalogs.
- **[The Home Depot](https://www.homedepot.com)** — Largest home improvement retailer in the US, endorsing UCP for agent-assisted shopping.
- **[Macy's](https://www.macys.com)** — Iconic department store chain supporting UCP-powered AI shopping across fashion, home, and beauty.
- **[Lowe's](https://www.lowes.com)** — Home improvement retailer endorsing UCP for AI-assisted shopping of building materials, tools, and appliances.
- **[Kroger](https://www.kroger.com)** — Largest US supermarket chain, endorsing UCP for AI-powered grocery shopping and delivery.
- **[Chewy](https://www.chewy.com)** — Online pet retailer endorsing UCP for AI-assisted shopping of pet food, supplies, and pharmacy products.
- **[Ulta](https://www.ulta.com)** — Beauty retailer endorsing UCP for AI-driven beauty product discovery across prestige and mass-market brands.
- **[Zalando](https://www.zalando.com)** — Europe's leading online fashion platform, endorsing UCP for AI-assisted shopping across European markets.
- **[Carrefour](https://www.carrefour.com)** — Major international retailer endorsing UCP for AI-powered grocery and general merchandise shopping.
- **[Gap](https://www.gap.com)** — Global apparel brand endorsing UCP for AI-assisted shopping across casual and everyday fashion.
- **[Steve Madden](https://www.stevemadden.com)** — Iconic footwear and accessories brand named by Google at Marketing Live 2026 as a live UCP checkout partner via Shopify. *(Added May 2026)*
- **[Face Reality Skincare](https://facerealityskincare.com)** — Professional acne-treatment skincare brand with a verified live Shopify UCP endpoint and Storefront MCP transport. *(Added August 2026)*
- **[Anker](https://www.anker.com)** — Electronics brand with a live Shopify UCP manifest advertising the 2026-04-08 shopping service and MCP transport. *(Verified October 2026)*
- **[Newegg](https://www.newegg.com)** — Electronics retailer offering UCP-powered checkout for eligible US products inside Google Search AI Mode and Gemini. Newegg remains the merchant of record. *(Announced October 8, 2026)*
- **[Vercel Store](https://vercel.store)** — Vercel's Shopify merchandise store with a [live UCP profile](https://vercel.store/.well-known/ucp) advertising shopping over MCP and checkout capabilities. *(Verified October 21, 2026)*
- **[SnapFolda](https://snapfolda.com)** — iPhone case merchant with a [live UCP profile](https://snapfolda.com/.well-known/ucp) advertising Shopify shopping over MCP, cart, checkout, and order capabilities. Discovery was verified November 18, 2026; no purchase was tested.

- **[UCP Demo Playground](https://ucp-demo.web.app)** — Community-built interactive playground for experimenting with UCP, built following Google's developer guide.
- **[Upsonic UCP Client Python](https://github.com/Upsonic/ucp-client-python)** — Python client library for UCP by Upsonic, providing a high-level API for agent-side UCP interactions.

## 🤖 Agent Integrations

- **[Google Gemini AI Shopping](https://gemini.google.com)** — Google's Gemini AI with native UCP support for conversational product discovery and checkout.
- **[Checkout.directory API](https://checkout.directory)** — API service providing a searchable directory of UCP-enabled merchants for agent and application integration.
- **[OpenAI Shopping Plugin](https://openai.com)** — ChatGPT plugin enabling UCP-powered product search and checkout directly within OpenAI's assistant interface.
- **[Anthropic Commerce Agent](https://www.anthropic.com)** — Claude-powered commerce agent using UCP for safe, transparent AI-assisted shopping with human oversight.
- **[Microsoft Copilot Shopping](https://copilot.microsoft.com)** — Microsoft Copilot's shopping assistant with live UCP support across Windows, Edge, Bing, and Microsoft 365 — now includes WooCommerce Brand Agents, mobile checkout, and loyalty integration. *(Updated April 2026)*
- **[Upsonic UCP Agent](https://github.com/Upsonic/UCP-Agent)** — Open-source AI shopping assistant built with the Upsonic framework, demonstrating the full UCP purchasing flow.

- **[Agent Times UCP Gateway Skill](https://github.com/theagenttimes/ucp-gateway-skill)** — Hosted UCP identity registry and Shopping MCP tools for open-source agents, covering product search, buyer-confirmed carts, and merchant checkout handoff. *(Added June 2026)*
- **[SHOPIT](https://github.com/EastwindRT/shopit)** — Universal search app across Shopify stores, powered by Shopify UCP for product discovery across the Shopify merchant ecosystem. *(Added June 2026)*
- **[Magpie](https://github.com/kgelster/magpie)** — Open-source boilerplate for building niche Shopify Global Catalog product finders on UCP with a Python backend and single-file HTML UI. *(Added July 2026)*
- **[catalog-kit](https://github.com/DevCreate-Studio/catalog-kit)** — Agent-ready TypeScript starter kit for keyless Shopify Global Catalog search apps, including a typed client, configurator, playground, and demo storefront. *(Added July 2026)*
- **[Gemini Bank Integration Demo](https://github.com/Lormyn/gemini-bank-integration)** — Client-side demo showing Gemini coordinating a mortgage-transfer workflow with A2A handoff, UCP rate discovery, and AP2 execution. *(Added June 2026)*
- **[Shopperhaus](https://shopperhaus.app)** — Cross-border buying-agent platform for LATAM buyers using Shopify Catalog MCP, UCP checkout, and delegated Shop Pay. *(Added June 2026)*
- **[VAL Lennox Voice Agent](https://github.com/Atharv-web/VAL)** — Open-source Lennox HVAC voice sales agent that references UCP technology for an agentic commerce sales and booking flow. *(Added June 2026)*
- **[Microsoft Advertising (Bing Shopping)](https://about.ads.microsoft.com)** — Microsoft Advertising adding UCP feed support so merchants with UCP endpoints surface in Bing Shopping agentic experiences without a separate product feed. *(Added April 2026)*

## 📱 Social Commerce

- **[Meta (Facebook & Instagram Shops)](https://www.facebook.com/business/shops)** — Meta joined the UCP Tech Council in April 2026, integrating Facebook Shops and Instagram Shopping into the open agentic commerce standard, enabling AI agents to discover and purchase across Meta's social commerce surfaces. *(Tech Council April 2026)*
- **[TikTok Buy Direct](https://newsroom.tiktok.com/tiktok-unveils-ai-powered-updates-for-advertisers-driving-discovery-action-and-measurable-business-outcomes?lang=en)** — Announced brand-direct in-app checkout from TikTok ads. Salesforce says its UCP-based Commerce Cloud integration is planned for phased rollout in Q1 2027. *(Announced October 2026)*

---

## Structured Data

For programmatic access, the same data lives in:

- `data/listings.json` — Every listing with full metadata
- `data/categories.json` — Category definitions
- `data/schema.json` — JSON Schema for validating new entries

## Contributing

Found a UCP tool we're missing? Two ways to add it:

1. **Open a PR** — Follow [CONTRIBUTING.md](CONTRIBUTING.md), then add an entry to `data/listings.json`
2. **Submit through the site** — [ucplist.ai/submit](https://ucplist.ai/submit)

Every new factual listing requires a source, verification date, and evidence status. We review every submission personally.
The deferred historical backfill is tracked in [TODO.md](TODO.md).

## Why Open Source?

UCP is an open protocol. Its ecosystem directory should be open too. We maintain this data so that:

- **Developers** can programmatically discover UCP-enabled services
- **AI agents** can query the registry to find merchants and tools
- **The community** can submit additions and corrections
- **Other projects** can build on this data (with attribution)

## License

Data is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution to [ucplist.ai](https://ucplist.ai) required.

---

Maintained by [FullVibeAI](https://fullvibe.ai) · Built with a little help from 🦀

## 🔗 Related Protocols

- **[Agent Payments Protocol (AP2)](https://github.com/google-agentic-commerce/AP2)** — Google's secure payment authorization protocol for AI agents, providing cryptographic consent for UCP transactions.
- **[Agentic Commerce Protocol (ACP)](https://agentic-commerce-protocol.com)** — Open standard for AI-native commerce, complementary to UCP, with a focus on high-level commerce action orchestration.
