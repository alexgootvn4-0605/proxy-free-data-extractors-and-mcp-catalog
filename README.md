# Proxy-Free Data Extractors & MCP Catalog (2026)

> **21 Pay-Per-Event Apify Actors (256MB RAM, Zero Residential Proxies) · 3 Cloudflare Edge RapidAPI Gateways · 7 Commercial Starter Kits & Datasets · 7 Live Browser Tools (SpecPulse, DevIntel Hub, RelayDesk, RiftPulse, DispatchPulse)**

- **Interactive Actor Hub & Live JSON Preview**: https://alexgootvn4-0605.github.io/dev-intel-hub/
- **Apify Store Profile (21 Actors)**: https://apify.com/thoughtful_jujube_nf1
- **RapidAPI Hub Profile**: https://rapidapi.com/user/NguyenHuy-4D7dNhNGk
- **Gumroad Store (Starter Kits & Datasets)**: https://gootventure.gumroad.com
- **Open-Source MCP Server (`devintel-mcp-lite`, CISA KEV)**: https://github.com/alexgootvn4-0605/devintel-mcp-lite
- **Custom MCP / Scraping Pipelines (48h Turnaround)**: https://alexgootvn4-0605.github.io/devintel-studio/ · Contact: `alexgootvn4@gmail.com`

---

## Why Proxy-Free 256MB Extraction + Native MCP?

Most web scrapers default to headless browsers (Playwright/Puppeteer) + residential proxies ($8–$12/GB), burning 50–80% of gross revenue on compute and bandwidth. Every extractor in this catalog targets **official public JSON APIs, RSS/Atom feeds, Innertube/HTML endpoints, and structured public registries** in pure Node 22 TypeScript on **256MB RAM**—delivering fast Pay-Per-Event (PPE) runs and native **Model Context Protocol (MCP)** tool endpoints for AI agents, n8n/Make workflows, and RAG pipelines.

---

## 1. Apify Store Catalog (21 Pay-Per-Event Actors)

### Featured High-Demand Launch (8.6k/mo Niche)
| Actor | PPE Pricing | Input Schema Keys | Primary Use Cases | Store Link |
|---|---|---|---|---|
| `youtube-transcript-intelligence` | `$0.002 / video` (`transcript-result`) | `videoUrls`, `languages`, `includeTimestamps`, `maxVideos`, `proxyConfiguration` | AI RAG pipelines, LLM video summarization, timestamped subtitle extraction (`en`, `vi`, fallback tracks), channel/view metadata | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/youtube-transcript-intelligence) |

### Full 20 Proxy-Free Data Intelligence Actors
| # | Actor | PPE Pricing | Input Schema Keys | Primary Use Cases | Store Link |
|---:|---|---|---|---|---|
| 1 | `ats-jobs-intelligence` | `$0.003 / job` (`job-result`) | `keywords`, `excludeKeywords`, `companyBoards`, `atsPlatforms`, `locations`, `remoteOnly`, `salaryOnly`, `postedWithinDays`, `includeDescription`, `maxResults`, `concurrency` | Recruiting tech, B2B hiring-signal outbound across Greenhouse, Ashby, Lever, SmartRecruiters, Workable & Recruitee | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/ats-jobs-intelligence) |
| 2 | `shopify-catalog-intelligence` | `$0.0008 / product` (`product-result`) · `$0.005 / store` (`store-profile`) | `storeUrls`, `mode`, `collectionHandle`, `searchQuery`, `inStockOnly`, `onSaleOnly`, `minPrice`, `maxPrice`, `maxProductsPerStore`, `maxTotalProducts`, `includeVariants`, `concurrency` | E-commerce price monitoring, variant/discount tracking, 34-signature SaaS app & ad pixel enrichment | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/shopify-catalog-intelligence) |
| 3 | `app-store-intelligence` | `$0.002 / app` (`app-profile`) · `$0.0002 / review` (`review-result`) | `appUrlsOrIds`, `searchTerms`, `maxAppsPerSearch`, `mode`, `countries`, `sortBy`, `minRating`, `maxRating`, `reviewKeyword`, `maxReviewsPerAppCountry`, `maxTotalReviews` | ASO research, multi-country iOS review sentiment mining, competitor release-note tracking | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/app-store-intelligence) |
| 4 | `substack-intelligence` | `$0.003 / pub` (`publication-result`) · `$0.001 / post` (`post-result`) | `categories`, `leaderboardType`, `maxPublicationsPerCategory`, `publicationUrls`, `includePosts`, `maxPostsPerPublication`, `keywordFilter`, `maxTotalPublications`, `maxTotalPosts` | Creator sponsorship prospecting across 35 Substack paid & rising leaderboards, pricing & posts | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/substack-intelligence) |
| 5 | `remote-jobs-intelligence` | `$0.002 / job` (`job-result`) | `keywords`, `excludeKeywords`, `sources`, `locationFilter`, `salaryOnly`, `postedWithinDays`, `includeDescription`, `maxResults` | Deduplicated global remote job aggregation across Remotive, Himalayas, Arbeitnow & Jobicy | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/remote-jobs-intelligence) |
| 6 | `prediction-markets-intelligence` | `$0.001 / market` (`market-result`) · `$0.01 / arb pair` (`arbitrage-pair`) | `platforms`, `keywords`, `minVolume24h`, `minLiquidity`, `detectArbitrage`, `minEdgePercent`, `maxMarketsPerPlatform`, `maxTotalMarkets` | Quant alt-data & cross-exchange odds divergence detection across Polymarket, Kalshi & Manifold | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/prediction-markets-intelligence) |
| 7 | `podcast-leads-intelligence` | `$0.004 / lead` (`podcast-lead`) · `$0.0005 / episode` (`episode-result`) | `searchTerms`, `countries`, `parseRssFeed`, `emailsOnly`, `includeEpisodes`, `maxEpisodesPerPodcast`, `maxPodcastsPerKeyword`, `maxTotalPodcasts`, `concurrency` | PR guest pitching, B2B sponsor outreach via verified RSS host emails & MP3 episode metadata | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/podcast-leads-intelligence) |
| 8 | `yc-startups-intelligence` | `$0.0025 / startup` (`startup-lead`) | `keywords`, `batches`, `industries`, `regions`, `statusFilter`, `onlyHiring`, `onlyTopCompanies`, `minTeamSize`, `maxTeamSize`, `enrichWebsites`, `maxResults` | B2B outbound lead generation & market mapping across 6,400+ YC companies (through W27) with homepage email enrichment | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/yc-startups-intelligence) |
| 9 | `defi-yields-tokens-intelligence` | `$0.0005 / pool` (`yield-pool`) · `$0.001 / pair` (`token-pair`) | `mode`, `chains`, `dexSearchQueries`, `includeBoostedTokens`, `minLiquidityUsd`, `stablecoinOnly`, `noIlRiskOnly`, `minTvlUsd`, `minApy`, `maxApy`, `maxYieldPools`, `maxDexPairs` | DeFi yield screening across 15,000+ DefiLlama pools + live DexScreener liquidity/FDV token pairs | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/defi-yields-tokens-intelligence) |
| 10 | `hackernews-intelligence` | `$0.0005 / story` (`story-result`) · `$0.001 / hiring post` (`hiring-comment`) | `mode`, `query`, `sortBy`, `daysBack`, `minPoints`, `minComments`, `remoteOnly`, `maxResults` | Tech trend tracking, Show HN launch monitoring, structured monthly *Who Is Hiring* leads | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/hackernews-intelligence) |
| 11 | `wordpress-plugins-intelligence` | `$0.001 / plugin` (`plugin-result`) | `search`, `tag`, `browse`, `minActiveInstalls`, `minRatingPct`, `maxResults` | SaaS acquisition scouting & competitor analysis across 79,000+ WordPress.org plugins | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/wordpress-plugins-intelligence) |
| 12 | `sec-edgar-filings-intelligence` | `$0.002 / filing` (`filing-result`) | `tickers`, `formTypes`, `daysBack`, `maxPerCompany`, `maxResults` | Automated 10-K, 10-Q, 8-K, S-1 & Form 4 insider trade ingestion for fintech & AI equity agents | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/sec-edgar-filings-intelligence) |
| 13 | `ai-papers-intelligence` | `$0.001 / paper` (`paper-result`) | `source`, `query`, `arxivCategory`, `minUpvotes`, `maxResults` | ML research monitoring combining Hugging Face Daily Papers upvotes with ArXiv search & GitHub links | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/ai-papers-intelligence) |
| 14 | `npm-pypi-packages-intelligence` | `$0.001 / package` (`package-result`) | `npmSearchQueries`, `pypiPackages`, `minMonthlyDownloads`, `maxResults` | OSS adoption tracking, supply-chain metadata & maintainer email discovery across npm & PyPI | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/npm-pypi-packages-intelligence) |
| 15 | `github-trending-repos-intelligence` | `$0.0015 / repo` (`repo-result`) | `query`, `language`, `topic`, `createdWithinDays`, `minStars`, `sortBy`, `maxResults` | Breakout open-source project discovery ranked by calculated stars/day velocity | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/github-trending-repos-intelligence) |
| 16 | `cisa-kev-cve-intelligence` | `$0.002 / CVE` (`cve-result`) | `keywords`, `onlyKnownRansomware`, `daysBack`, `maxResults` | SOC threat-intel alerting across 1,800+ CISA Known Exploited Vulnerabilities & ransomware flags | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/cisa-kev-cve-intelligence) |
| 17 | `clinical-trials-intelligence` | `$0.0025 / trial` (`trial-result`) | `condition`, `intervention`, `sponsor`, `status`, `maxResults` | Biotech/pharma pipeline tracking via NIH ClinicalTrials.gov v2 (sponsors, phases, investigator contacts) | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/clinical-trials-intelligence) |
| 18 | `crypto-markets-coingecko-intelligence` | `$0.001 / coin` (`coin-result`) | `vsCurrency`, `includeTrending`, `minMarketCapUsd`, `maxResults` | Top market-cap crypto pricing, 24h/7d deltas, ATH drawdowns & trending search assets | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/crypto-markets-coingecko-intelligence) |
| 19 | `us-federal-regulations-intelligence` | `$0.0015 / doc` (`document-result`) | `query`, `documentType`, `maxResults` | RegTech & legal monitoring across SEC, FDA, FTC, EPA & NIST Federal Register filings | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/us-federal-regulations-intelligence) |
| 20 | `fda-recalls-enforcement-intelligence` | `$0.002 / recall` (`recall-result`) | `category`, `classification`, `status`, `keyword`, `maxResults` | Pharma, food & medical device recall surveillance (Class I/II/III enforcement events) | [Run on Apify](https://apify.com/thoughtful_jujube_nf1/fda-recalls-enforcement-intelligence) |

---

## 2. RapidAPI Edge Gateways (Cloudflare Workers, Zero-Infra)

All gateways enforce `X-RapidAPI-Proxy-Secret` at the Cloudflare edge (`HTTP 401` on direct worker bypass) and ship OpenAPI 3.1 contracts:

- **RapidAPI Hub Profile**: https://rapidapi.com/user/NguyenHuy-4D7dNhNGk
1. **Startup, DeFi, Hiring & SEC API** (`/v1/yc-startups`, `/v1/defi-yields`, `/v1/dex-trending`, `/v1/hn-hiring`, `/v1/sec-filings`):
   https://rapidapi.com/NguyenHuy-4D7dNhNGk/api/devintel-startup-defi-hiring-sec-api
2. **OSS, AI Papers, WordPress & Remote Jobs API** (`/v1/remote-jobs`, `/v1/wordpress-plugins`, `/v1/ai-papers`, `/v1/npm-packages`, `/v1/github-trending`):
   https://rapidapi.com/NguyenHuy-4D7dNhNGk/api/devintel-oss-ai-papers-wordpress-remote-jobs-api
3. **Cybersecurity, Clinical Trials & FDA RegTech API ($29–$79 tiers)**:
   https://rapidapi.com/NguyenHuy-4D7dNhNGk/api/devintel-cybersec-clinical-trials-fda-regtech-api

---

## 3. Gumroad Commercial Starter Kits & Datasets

Storefront: **https://gootventure.gumroad.com**

| Product | Price | What's Inside | Link |
|---|---:|---|---|
| Apify Pay-Per-Event (PPE) TypeScript Actor Starter Kit | $19 | Node 22 multi-stage Docker template, 5 validated `.actor/` schemas, `ResultBudget` race-safe PPE counter, 15-niche playbook | [Buy on Gumroad](https://gootventure.gumroad.com/l/shsbm) |
| Open Agentic Web (MVP 0.3) Dual-Site Starter Kit | $24 | Static HTTPS/CORS agent runtime, Peer Consent + Write Confirmation modals, `oaw-check.mjs` conformance CLI | [Buy on Gumroad](https://gootventure.gumroad.com/l/ozzsgr) |
| RapidAPI + Cloudflare Workers Billing Gate Kit | $29 | Edge-cached Workers API templates, OpenAPI 3.1 specs, `X-RapidAPI-Proxy-Secret` 401 gate | [Buy on Gumroad](https://gootventure.gumroad.com/l/ggydczk) |
| n8n Automation Pack + Chrome Spy | $39 | Production n8n workflows + browser intelligence tooling | [Buy on Gumroad](https://gootventure.gumroad.com/l/nryejx) |
| MCP + Cloudflare AI Starter Kit | $49 | Dual stdio + Streamable HTTP TypeScript MCP server boilerplate deployed on Cloudflare Workers | [Buy on Gumroad](https://gootventure.gumroad.com/l/owcryh) |
| YC 6,416 Startups Master Database (2026) | $69 | Full CSV/XLSX YC directory + verified 2026 founder/company emails | [Buy on Gumroad](https://gootventure.gumroad.com/l/gcxlq) |
| Enterprise Risk Intelligence Pack (Cyber / FDA / Trials) | $79 | Structured CSV/XLSX snapshots of CISA KEV CVEs, NIH ClinicalTrials, and openFDA drug recalls | [Buy on Gumroad](https://gootventure.gumroad.com/l/cwqfeq) |

---

## 4. Live Free Browser Tools & Open Engineering Demos

| Tool | What It Does | Live App |
|---|---|---|
| **SpecPulse** | Zero-dependency OpenAPI 3.1 & MCP tool schema security linter (20 OWASP API & `MCP-SEC` rules), v1/v2 breaking-change differ, and TypeScript/`node:test`/`curl` generator | https://alexgootvn4-0605.github.io/specpulse-syntax-hacks-2026/ |
| **DevIntel Hub** | Interactive filterable catalog & zero-auth live JSON preview across 21 Apify Actors, RapidAPI gateways, and Gumroad kits | https://alexgootvn4-0605.github.io/dev-intel-hub/ |
| **DevIntel Free Tools (6-in-1)** | Zero-login browser CSV/JSON exporters for CISA KEV, Greenhouse/Lever ATS, DefiLlama yields, NIH ClinicalTrials.gov, openFDA recalls, and Show HN/GitHub velocity | https://alexgootvn4-0605.github.io/devintel-free-tools/ |
| **RelayDesk (Open Agentic Web 0.3)** | Dual-site browser-only agentic runtime with Neuro SAN `.network.json` graphs, Peer Consent Modals, Zero-Key/BYOK support & `oaw-check.mjs` | https://alexgootvn4-0605.github.io/relaydesk-agentic-web/ |
| **RiftPulse** | League of Legends Fearless Bo3/Bo5 draft simulator, counter-pick scorer & GRID macro scouting dossier generator | https://alexgootvn4-0605.github.io/riftpulse-macro-scout/ |
| **DispatchPulse** | Twilio ConversationRelay real-time Voice AI triage & dispatch simulator (WebSocket + SSE ops console) | https://alexgootvn4-0605.github.io/dispatchpulse-twilio-voice-ai/ |
| **DevIntel MCP Lite** | Zero-dependency TypeScript MCP (`2025-03-26`) server for Cloudflare Workers & `stdio` exposing live `search_cisa_kev` CVE lookup | https://github.com/alexgootvn4-0605/devintel-mcp-lite |
| **DevIntel Studio** | Custom proxy-free scraping pipelines, Cloudflare Workers APIs & MCP server engineering (48h delivery · `alexgootvn4@gmail.com`) | https://alexgootvn4-0605.github.io/devintel-studio/ |

---

## 5. Engineering Write-ups (Public GitHub Gists)

1. [How I Shipped 20 Proxy-Free Pay-Per-Event Apify Actors on 256MB RAM (~80% Margin)](https://gist.github.com/alexgootvn4-0605/a7d41db820ea9edeaa35a6300a8f9a3b)
2. [Show HN: Running 10 Monetized RapidAPI Data Endpoints on Cloudflare Workers' Free Tier ($0/mo Infra)](https://gist.github.com/alexgootvn4-0605/8d0243a4e7917d1412285c3dd62b4a7a)
3. [Building Two Interoperable Open Agentic Web (MVP 0.3) Sites 100% in the Browser](https://gist.github.com/alexgootvn4-0605/f54fba9389f582cd1d524eeed4e61e90)
4. [Show HN: 6 Zero-Login Browser Data Tools (CISA KEV, ATS Jobs, DeFi Yields, ClinicalTrials, openFDA)](https://gist.github.com/alexgootvn4-0605/4f504c091234a6d6fa3db3620ff1cb5e)
