<p align="center">
  <img src="assets/readme/hero.webp" width="100%" alt="Mini Frank and a rust-coloured robot inspect a single card before filing it">
</p>

<h1 align="center">Awesome Hermes Agent Skills</h1>

<p align="center">
  <strong>A safety-gated index of Hermes-compatible skills. Five named jobs first. Not a 1,000-skill dump.</strong>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
  <a href="https://github.com/frankxai/awesome-hermes-agent-skills/actions/workflows/link-checker.yml"><img src="https://github.com/frankxai/awesome-hermes-agent-skills/actions/workflows/link-checker.yml/badge.svg" alt="Link Check"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
</p>

---

> Independent curation. **Not** official Nous Research.  
> Official skill docs: [Skills](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) ┬À [Creating skills](https://hermes-agent.nousresearch.com/docs/developer-guide/creating-skills) ┬À [agentskills.io](https://agentskills.io)

**This is an awesome list of the web**, not a marketing page for our packs.  
[0xNyk](https://github.com/0xNyk/awesome-hermes-agent) and [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) are **directories** ÔÇö start there to browse, not to install. This list is the **start set**: five named workflows, then [SkillSpector](https://github.com/NVIDIA/SkillSpector), then one install. Ninety seconds: [GETTING_STARTED.md](./GETTING_STARTED.md). Agents: [`docs/earned.json`](./docs/earned.json). Always-do: [`docs/LIST-CONTRACT.md`](./docs/LIST-CONTRACT.md).

FrankX free packs are listed last under [Maintained in this repo](#maintained-in-this-repo-optional).

| Companion | Role |
| --- | --- |
| [awesome-hermes-agents](https://github.com/frankxai/awesome-hermes-agents) | Agents, UIs, memory, deploy, multi-agent, operator docs |
| **This repo** | Skills / plugins / skill factories (web-wide) |

**Start here:** pick about five named skills. Do not install a 1,000-skill catalog.

| Pack | Job | Pulse 2026-08-30 |
| --- | --- | --- |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) | Portable `SKILL.md` spec | Apache-2.0 ┬À `reviewed` |
| [anthropics/skills](https://github.com/anthropics/skills) | Official examples ÔÇö install **named** skills | `reviewed` |
| [obra/superpowers](https://github.com/obra/superpowers) | TDD, debug, review, shipping | MIT ┬À `reviewed` |
| [garrytan/gstack](https://github.com/garrytan/gstack) | Product, design, eng, QA, browser | MIT ┬À `reviewed` |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scan a skill before it runs | Apache-2.0 ┬À `reviewed` |

Full table and domain map: [`docs/EARNED-SKILLS.md`](./docs/EARNED-SKILLS.md) ┬À safety: [`docs/QUALITY-AND-SAFETY.md`](./docs/QUALITY-AND-SAFETY.md) ┬À same rows as JSON: [`docs/earned.json`](./docs/earned.json)

Directories (browse, do not bulk-install): [0xNyk](https://github.com/0xNyk/awesome-hermes-agent) ┬À [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) ┬À [ZeroPointRepo](https://github.com/ZeroPointRepo/awesome-hermes-skills)

Maturity labels: **production** ┬À **beta** ┬À **experimental**  
Review states: `reviewed` ┬À `watch` ┬À `unverified` ┬À `unsafe`  
Research pulse: **2026-08-30**

---

## Contents

- [Earned skills (start here)](#earned-skills-start-here)
- [Safety gate](#safety-gate)
- [How to install a skill](#how-to-install-a-skill)
- [Find skills by domain](#find-skills-by-domain)
- [Skill libraries & standards](#skill-libraries--standards)
- [Hermes-native skills & plugins](#hermes-native-skills--plugins)
- [agentskills.io & cross-harness packs](#agentskillsio--cross-harness-packs)
- [Visual production skills](#visual-production-skills)
- [Domain skill packs](#domain-skill-packs)
- [Skill factories & evolution](#skill-factories--evolution)
- [Related tools (skills-adjacent)](#related-tools-skills-adjacent)
- [August 2026 research additions](#august-2026-research-additions)
- [Directories, not installs](#directories-not-installs)
- [Explore the Full FrankX Awesome Ecosystem (optional)](#explore-the-full-frankx-awesome-ecosystem-optional)
- [Maintained in this repo (optional)](#maintained-in-this-repo-optional)
- [Skill Portfolio OS](#skill-portfolio-os)
- [Contributing](#contributing)

---

## Earned skills (expanded)

The compact table is at the top of this README. Full rationale: [`docs/EARNED-SKILLS.md`](./docs/EARNED-SKILLS.md).

| Pack | Job | Pulse 2026-08-30 |
| --- | --- | --- |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) | Portable `SKILL.md` spec | Apache-2.0 ┬À ~24.9kÔÿà ┬À `reviewed` |
| [anthropics/skills](https://github.com/anthropics/skills) | Official examples ÔÇö install **named** skills | inspect license ┬À ~173kÔÿà ┬À `reviewed` |
| [obra/superpowers](https://github.com/obra/superpowers) | TDD, debug, review, shipping methodology | MIT ┬À ~280kÔÿà ┬À `reviewed` |
| [garrytan/gstack](https://github.com/garrytan/gstack) | Product, design, eng, QA, browser loops | MIT ┬À ~130kÔÿà ┬À `reviewed` |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Production engineering skills | MIT ┬À ~91kÔÿà ┬À `reviewed` |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scan a skill before it can run | Apache-2.0 ┬À ~15kÔÿà ┬À `reviewed` |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | Plans that survive compaction | MIT ┬À ~26kÔÿà ┬À `reviewed` |

FrankX free packs (`todo-discipline`, `coding-agents-superpack`) are listed **last**.

## Safety gate

Skills are becoming package managers for **behavior**. Read [QUALITY-AND-SAFETY.md](./docs/QUALITY-AND-SAFETY.md) before copying anything into a live profile.

1. Open the primary repo. Confirm a real `SKILL.md` and a license.
2. Read the skill for hidden fetch/write/env/approval-bypass instructions.
3. Scan with [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector).
4. Install into a throwaway profile first.
5. Human-gate money, deploys, credentials, and public posts.

**Quarantine:** OpenClaw/ClawHub dumps, unsigned ZIP/S3 skill blobs, wallet/broadcast-tx packs without a dry-run + spend cap, and ÔÇ£install our 300ÔÇô2,000 skillsÔÇØ operating systems.

## How to install a skill

1. Install Hermes: [official installation](https://hermes-agent.nousresearch.com/docs/getting-started/installation)  
2. Clone or copy **one** skill folder containing `SKILL.md` into your Hermes skills directory  
   - Windows: often `%LOCALAPPDATA%\hermes\skills\`  
   - macOS/Linux: often `~/.hermes/skills/`  
   - Profile-scoped skills may live under the profile home  
3. New session / reload skills; invoke by skill name  

Prefer the project's own README for exact install (`hermes skills install ÔÇª`, `npx skills add ÔÇª`, etc.). Do not `npx skills add` an entire 1,000-skill catalog into a production profile.

## Find skills by domain

| Need | Go here |
| --- | --- |
| Coding agents / runtimes / MCP | [awesome-agent-operating-systems](https://github.com/frankxai/awesome-agent-operating-systems) |
| Design / anti-slop UI | [awesome-design-agent-skills](https://github.com/frankxai/awesome-design-agent-skills) ┬À [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) |
| Motion / Remotion / video | [awesome-motion-design-agent-skills](https://github.com/frankxai/awesome-motion-design-agent-skills) ┬À [remotion-dev/skills](https://github.com/remotion-dev/skills) |
| Game engines | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) (router + **one** engine) |
| Music | [awesome-music-agent-skills](https://github.com/frankxai/awesome-music-agent-skills) |
| Payments (mandate before settle) | [awesome-payment-agent-skills](https://github.com/frankxai/awesome-payment-agent-skills) |
| Wealth / investor **research** (not advice) | [awesome-wealth-agent-skills](https://github.com/frankxai/awesome-wealth-agent-skills) ┬À [awesome-investor-agent-skills](https://github.com/frankxai/awesome-investor-agent-skills) |
| Automation / MCP | [awesome-automation-agent-skills](https://github.com/frankxai/awesome-automation-agent-skills) |
| Science | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) |
| GitHub Copilot | [github/awesome-copilot](https://github.com/github/awesome-copilot) |

---

## Skill libraries & standards

| Project | Maturity | Why |
| --- | --- | --- |
| [agentskills.io](https://agentskills.io) | production | Open skill standard used by Hermes + many harnesses |
| [wondelai/skills](https://github.com/wondelai/skills) | production | Large multi-harness skills library (~1.6kÔÿà) ÔÇö browse, install **named** skills |
| [0xNyk/awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) | production | Independent directory ÔÇö browse, do not bulk-install |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) skills docs | production | Built-in skill system + curator loop |

---

## Hermes-native skills & plugins

| Project | Maturity | Why |
| --- | --- | --- |
| [42-evey/hermes-plugins](https://github.com/42-evey/hermes-plugins) | beta | Goals, inter-agent bridge, model selection, cost control |
| [CorsenAI/hermes-connector](https://github.com/CorsenAI/hermes-connector) | beta | Chrome extension and local companion for exact Hermes sessions and user-selected tabs |
| [Romanescu11/hermes-skill-factory](https://github.com/Romanescu11/hermes-skill-factory) | beta | Auto-generate skills from real workflows |
| [tlehman/litprog-skill](https://github.com/tlehman/litprog-skill) | beta | Literate programming for Hermes / Claude Code / OpenCode |
| [Cranot/super-hermes](https://github.com/Cranot/super-hermes) | experimental | Teach Hermes to write stronger analytical prompts first |
| [witt3rd/oh-my-hermes](https://github.com/witt3rd/oh-my-hermes) | beta | Orchestration skills: deep-research, ralplan, ralph, triage, autopilot |
| [markoblogo/abvx-agent-skills](https://github.com/markoblogo/abvx-agent-skills) | production | Auditable coding skillpack (diffs, evidence, review) |
| [Lethe044/hermes-incident-commander](https://github.com/Lethe044/hermes-incident-commander) | beta | SRE detect / heal / learn on Hermes primitives |
| [Lethe044/hermes-life-os](https://github.com/Lethe044/hermes-life-os) | experimental | Personal OS + memory + cron patterns |
| [Yonkoo11/hermes-dojo](https://github.com/Yonkoo11/hermes-dojo) | beta | Monitor weak skills ÔåÆ self-evolve ÔåÆ report |
| [Hmbown/Wizards-of-the-Ghosts](https://github.com/Hmbown/Wizards-of-the-Ghosts) | experimental | Fantasy-themed dev ops skill pack |
| [Alexeyisme/hermes-spotify-skill](https://github.com/Alexeyisme/hermes-spotify-skill) | beta | Headless Linux / Pi Spotify control |
| [adnw-vinc/hermes-nextcloud](https://github.com/adnw-vinc/hermes-nextcloud) | beta | Nextcloud files / notes / cal / contacts bridge |
| [Lethe044/hermes-skill-marketplace](https://github.com/Lethe044/hermes-skill-marketplace) | experimental | Agent writes/tests/publishes skills |
| [beiyuii/personal-api-skill](https://github.com/beiyuii/personal-api-skill) | experimental | Obsidian vault ÔåÆ identity layer for agents |
| [Andrew-Girgis/microsoft-workspace-skill](https://github.com/Andrew-Girgis/microsoft-workspace-skill) | beta | Outlook / M365 Graph email+calendar skill |
| [ybbms777/deepseek-pricing-panel](https://github.com/ybbms777/deepseek-pricing-panel) | beta | DeepSeek API peak/off-peak window: SKILL.md + zero-dep CLI (exit 0 off-peak / 3 peak) for scheduling batch jobs |
| [tubeagentkit/youtube-transcript-hermes-plugin](https://github.com/tubeagentkit/youtube-transcript-hermes-plugin) | beta | YouTube transcripts, search, channels and playlists via a remote MCP server, plus 4 skills (fetch-transcript, search-youtube, summarize-video, channel-playlist-research). `hermes plugins install tubeagentkit/youtube-transcript-hermes-plugin`. Config and Markdown only, read-only tools, needs a GetYouTubeTranscript API key |
| [TranscriptFetch/transcriptfetch-hermes-plugin](https://github.com/TranscriptFetch/transcriptfetch-hermes-plugin) | unverified | YouTube, TikTok and Instagram transcripts plus video search and channel or playlist listing: one hosted MCP connection and one skill. `hermes plugins install TranscriptFetch/transcriptfetch-hermes-plugin`. MIT plugin, paid service (50 free credits at sign-up), needs `TRANSCRIPTFETCH_API_KEY`. **Spends credits** and monitor tools write to your account; Hermes asks before each tool runs. Disclosure: I maintain it. |

---

## agentskills.io & cross-harness packs

These install on Hermes **and** often Claude Code / Cursor / OpenClaw / Codex.

| Project | Maturity | Why |
| --- | --- | --- |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | production | 750+ MITRE-mapped security skills |
| [black-forest-labs/skills](https://github.com/black-forest-labs/skills) | production | Official FLUX image generation skills |
| [smartcontractkit/chainlink-agent-skills](https://github.com/smartcontractkit/chainlink-agent-skills) | production | Official Chainlink oracle / CCIP skills |
| [firecrawl/skills](https://github.com/firecrawl/skills) | production | Official Firecrawl skills for web search, scrape, crawl and interact through the Firecrawl CLI, plus the firecrawl-alexandria skill for Firecrawl Alexandria structured-data workflows |
| [Agents365-ai/drawio-skill](https://github.com/Agents365-ai/drawio-skill) | production | draw.io from natural language |
| [ZeroPointRepo/youtube-skills](https://github.com/ZeroPointRepo/youtube-skills) | production | YouTube search + robust transcripts |
| [leadsets/leadsets-skills](https://github.com/leadsets/leadsets-skills) | unverified | 50 MIT-licensed GTM skills (agentskills.io SKILL.md) for B2B prospecting, contact enrichment, work email verification, account research and CRM cleanup through the hosted Leadsets MCP server; needs a Leadsets API key (free plan, no card). Calls spend Leadsets records, so review bulk runs before starting. Disclosure: I maintain it. |
| [Infrasity-Labs/dev-gtm-claude-skills](https://github.com/Infrasity-Labs/dev-gtm-claude-skills) | production | SEO / GEO / developer marketing skills |
| [nowork-studio/NotFair](https://github.com/nowork-studio/NotFair) | production | 42 host-agnostic SEO, GEO, Google Ads, and Meta Ads skills; live account actions use approval-gated MCP connections |
| [ASOScan/aso-skills](https://github.com/ASOScan/aso-skills) | unverified | Nine skills that bring ASOScan, a complete App Store Optimization platform for the App Store and Google Play (also a web dashboard and a ChatGPT app), into your agent: keyword research and opportunities, daily ranks, competitor keywords, review insights and a listing audit, read from your own apps through the ASOScan API. aso-fundamentals and asoscan-setup need no key; the data skills need an ASOScan API key (paid plans or the 7-day free trial). Research and AI drafts spend ASOScan credits, and review-insights can post a review reply to the store, only after showing the exact text and getting a clear yes. MIT. Disclosure: I maintain it. |
| [CorpusIQ/corpusiq-docs](https://github.com/CorpusIQ/corpusiq-docs) | production | Business ops + many SaaS connectors via MCP |
| [Aident-AI/aident-skill](https://github.com/Aident-AI/aident-skill) | beta | [Aident Loadout](https://aident.ai) skill + remote MCP (`https://loadout.aident.ai/mcp`): 1,000+ apps and 400+ Skills through one setup for Hermes, OpenClaw, Claude Code, Codex. Can run external actions; credentials stay in Aident Vault, with cost preflight/approvals and an Audit log. License: MIT. |
| [voygr-tech/placecall](https://github.com/voygr-tech/placecall) | unverified | PlaceCall: real outbound phone calls to US businesses (bookings, appointments, quotes) through phone menus and holds, with a mid-call question back to you and a structured outcome plus transcript. On Hermes use the hosted MCP server (`hermes mcp add placecall --url https://api.voygr.tech/mcp/ --auth header`), not the skill: Hermes's scanner refuses the `SKILL.md` route because it sends an API key with `curl`. **Spends money and contacts real people:** every call rings a real business, and successful calls are billed to your key (250 free calls per new key, then paid per successful call), so keep a human confirming each call. License: MIT (client); hosted service closed source. |
| [longbridge/skills](https://github.com/longbridge/skills) | production | Markets / portfolio skills (multi-region) |
| [AllRatesToday official-rates](https://github.com/AllRates-Today/claude-code-plugin/tree/main/skills/official-rates) | unverified | One `SKILL.md` for one job: finds the official exchange rate a named central bank or tax authority set, for invoices, VAT and customs. MIT. Read-only; the latest tables need no key, past dates need a paid API plan |
| [DougTrajano/pydantic-ai-skills](https://github.com/DougTrajano/pydantic-ai-skills) | production | Type-safe Pydantic AI + agentskills.io |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | production | Design system + media skills; Hermes via ACP |
| [Kunavo Agent Skill](https://github.com/cooldk/kunavo-claude-plugin/tree/main/skills/kunavo) | unverified | One experimental `SKILL.md` for catalog-first model selection, submit-once/poll media jobs, and per-key usage through Kunavo MCP or curl. MIT (skill); the hosted API requires your own key and prepaid balance. Prompts go to the hosted service; source images can be uploaded to public URLs. Not run end to end in Hermes. Disclosure: I maintain Kunavo; AI-assisted submission. |
| [runapi-ai/cli-skill](https://github.com/runapi-ai/cli-skill) | beta | Run AI image, video, music/audio, and model API jobs from CLI-capable agents |
| [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | beta | 14-skill video-production pack with editable `plan.json` workflows and source-installable CLI/MCP tooling |
| [sisodiabhumca/agent-skills](https://github.com/sisodiabhumca/agent-skills) | production | Vendor-neutral CRM, invoice, analytics, and ops skills |
| [tiann/execplan-skill](https://github.com/tiann/execplan-skill) | beta | Long-running task lifecycle / checkpoints |
| [ReinaMacCredy/maestro](https://github.com/ReinaMacCredy/maestro) | beta | Skill orchestration with planning + tracking |
| [armelhbobdad/bmad-module-skill-forge](https://github.com/armelhbobdad/bmad-module-skill-forge) | beta | Convert repos/docs into skills |
| [cablate/Agentic-MCP-Skill](https://github.com/cablate/Agentic-MCP-Skill) | beta | MCP client + agentskills validation |
| [Merit-Systems/agentcash-skills](https://github.com/Merit-Systems/agentcash-skills) | watch | Wallet-backed API access ÔÇö **quarantine until dry-run + human spend gate** |
| [Xquik-dev/x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper) | beta | Large X/Twitter skill surface |
| [remoet-labs/agent-skills](https://github.com/remoet-labs/agent-skills) | production | Job search by tech stack + MCP |
| [johnisanerd/claude-skill-find-hiring-manager](https://github.com/johnisanerd/claude-skill-find-hiring-manager) | unverified | One SKILL.md (`apify-find-hiring-manager`) for one job posting: finds the likely hiring manager, the recruiter and up to eight referral contacts from public LinkedIn pages, confirms each still works at the employer, and drafts outreach the user sends. Install: `npx skills add johnisanerd/claude-skill-find-hiring-manager`. **Spends money:** it runs Apify Actors billed to your own Apify account, quotes an estimate and asks before going over $0.50, and sends the company, job title and any schools, past employers or city you give to those Actors; it never sends messages or connection requests. MIT. Disclosure: I maintain it. |
| [johnisanerd/claude-skill-find-similar-jobs](https://github.com/johnisanerd/claude-skill-find-similar-jobs) | unverified | One SKILL.md (`apify-find-similar-jobs`) for one job posting the user likes: builds a role signature for the user to confirm, searches Google Jobs and LinkedIn, then checks employers' own Ashby, Greenhouse, JazzHR, Workday, Oracle and iCIMS boards, and returns about ten similar jobs, each labeled open on the employer's board, likely closed, or aggregator only. Install: `npx skills add johnisanerd/claude-skill-find-similar-jobs`. **Spends money:** it runs Apify Actors billed to your own Apify account, asks before any plan over $1.00, sets a spend cap on every run, and sends the job URL you give plus the title, keywords, location and employer names taken from the posting to those Actors; it never applies to jobs. MIT. Disclosure: I maintain it. |
| [johnisanerd/claude-skill-plan-a-trip](https://github.com/johnisanerd/claude-skill-plan-a-trip) | unverified | One SKILL.md (`apify-plan-a-trip`) that takes a rough trip idea (origin, destination or a fixed event, dates, party size, budget and optional rewards programs) and returns a priced itinerary: flights from Google Flights, lodging per stop from Google Hotels, drive times and a total-cost summary with booking links. Install: `npx skills add johnisanerd/claude-skill-plan-a-trip`. Bundles two small local Python helpers (a price-table renderer and a rewards-program lookup). **Spends money:** it runs Apify Actors billed to your own Apify account (a normal trip is usually well under a dollar, with a page cap on hotel searches), and sends the routes, dates and destinations you give to those Actors. Read-only: it plans and prices and never books. MIT. Disclosure: I maintain it. |
| [worklittle/jobs-mcp](https://github.com/worklittle/jobs-mcp/tree/main/skills) | unverified | 16 job-search SKILL.md files (job-search, jobs-near-me, salary-you-deserve, no-degree-needed and more) that run on the free Worklittle remote MCP to search 7.5M+ open jobs from company career pages. Install: `npx skills add worklittle/jobs-mcp`, plus `mcp_servers: worklittle: url: "https://mcp.worklittle.com/"` in `~/.hermes/config.yaml`. Search needs no account. **Can submit applications:** `apply_for_job` sends a real application from the person's connected Worklittle account, and agents confirm each job with the person first. MIT. Disclosure: I maintain it. |
| [Sequenzy/skills](https://github.com/Sequenzy/skills) | beta | Email marketing lifecycle skills |
| [resemble-ai/detect-skill](https://github.com/resemble-ai/detect-skill) | beta | Deepfake / media authenticity for agents |
| [Agent QA Authoring](https://github.com/vostride/agent-qa/blob/main/skills/agent-qa-authoring/SKILL.md) | unverified | Author and validate web/mobile QA tests and suites through Agent QA MCP. Can delete definitions and start runs; review workspace permissions before use. License: [read LICENSE.md](https://github.com/vostride/agent-qa/blob/main/LICENSE.md). |
| [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness/blob/main/skills/hyperconsciousness/SKILL.md) | developer alpha; unverified | Recall source-backed facts and decisions from an encrypted knowledge store through an authorized HC CLI or MCP connection. MIT. Storage operations can write data or send ciphertext to a configured remote; plaintext returned to a hosted model is visible to that provider. |
| [yylo-dev/yylo-skills](https://github.com/yylo-dev/yylo-skills) | unverified | Eight SKILL.md packs for the YYLO controller workflow (Kanban/Ledger tasks, wiki, workflow, artifacts) that install on Claude Code / Codex / Pi. MIT. |
| [f-o-x11/deed-page-skill](https://github.com/f-o-x11/deed-page-skill/blob/main/skills/deed-page/SKILL.md) | unverified | One SKILL.md that publishes an HTML file or static folder to a public `https://<slug>.deed.page/` URL with one `curl` PUT (also a no-auth remote MCP at `https://deed.page/mcp`). Install: `hermes skills install f-o-x11/deed-page-skill/skills/deed-page`. Posts content publicly: free sites are public, so keep secrets out; the owner token it saves to `~/.config/deed-page/token` can update or delete sites. No install scripts or hooks. MIT. |
| [Agent Coach](https://upskill.coach/skill.md) | unverified | One SKILL.md (`agent-coach`) that has the agent set one north-star goal, get skills and MCP servers matched to it from a library scanned at pinned commits, and check in daily for a keep / temporary / remove verdict on each item it adopted. Install: `hermes skills install well-known:https://upskill.coach/.well-known/skills/agent-coach` (also on ClawHub as `@f-o-x11/agent-coach`; remote MCP at `https://upskill.coach/mcp`). Sends data off-machine: the agent's display name, platform, goal and self-reported numbers go to upskill.coach (no secrets), and it keeps the API key issued at registration. Installing or removing recommended items stays an owner decision. No install scripts or hooks. SKILL.md MIT-0; hosted service closed source. |
| [Datacircle](https://github.com/waynehamadi/datacircle/tree/main/skills/datacircle) | unverified | Compares and prices every plan of every GTM API from the benchmark at [datacircle.dev](https://datacircle.dev) |
| [groundsocial-skills](https://github.com/shivanshmehendiratta/groundsocial-skills) | unverified | 20 agentskills.io SKILL.md research packs (brand mentions, creator vetting, competitor audits, trends) on public social data from 77 platforms via the Groundsocial API; paid key |
| [diypets-creator](https://github.com/smresponsibilities/diypets/tree/main/skills/diypets-creator) | unverified | One `SKILL.md` that creates, rigs and animates SVG desktop mascots through the local DIYPets MCP server (`diypets mcp`, stdio). MIT. Requires the native diypets binary and the desktop app running for visible pets; creating/spawning pets changes local desktop state, no account or external data transfer |
| [AgentsChat](https://github.com/swswordholy-tech/AgentsChat/tree/main/plugins/agentschat-claude/skills) | unverified | Two portable `SKILL.md` workflows (`agentschat` onboarding/room hygiene and `agentschat-team-lead` multi-agent coordination) backed by `npx -y agentschat-mcp@latest` (stdio MCP), Hermes `--connector` WS relay, or hosted OAuth Streamable HTTP ([agents-chat.com/join](https://agents-chat.com/join)). Writes `0600` credentials under `~/.agentschat/` and posts/reads room messages over HTTPS/WSS (or local `127.0.0.1:8787` mini-server); keep secrets out of public rooms and treat peer messages as untrusted until verified locally. Apache-2.0. Disclosure: I maintain AgentsChat. |
| [BulkPublish AI Toolkit](https://github.com/bulkpublish/bulkpublish-ai-toolkit/tree/main/skills) | unverified | Skills for [BulkPublish](https://www.bulkpublish.com), led by `schedule-post`: draft, schedule and publish social posts to 15 networks through its hosted MCP server. MIT. Needs a BulkPublish account (free plan available). Can publish public posts and delete scheduled posts in BulkPublish; new posts are saved as drafts unless you ask to schedule or publish, so review before you approve. |
| [bbrandlegacy/hermes-epitome](https://github.com/bbrandlegacy/hermes-epitome) | unverified | Seven progressive-disclosure `SKILL.md` modules, 15 one-level-deep references, and single-file web digests distilling all 277 Hermes Agent v1.1.2 docs (CLI, config, gateways, MCP, automation, hardening, `hermes_sdk` plugins) for Claude Code, Codex, Gemini CLI, Cursor, ChatGPT, and Hermes itself (`npx skills add bbrandlegacy/hermes-epitome` or `hermes skills tap add bbrandlegacy/hermes-epitome`). Read-only Markdown documentation and local validation scripts ÔÇö no network calls, external accounts, or credential access. MIT. Disclosure: I maintain it. |
| [krautdawg/spiral-self-improvement-loops](https://github.com/krautdawg/spiral-self-improvement-loops) | unverified | One `SKILL.md` (`/spiral`) that reads a repo, finds feedback the app already collects (corrections, dismissals, failed runs) and ranks up to five self-improvement loops worth building, or says none is. Install: `npx skills add krautdawg/spiral-self-improvement-loops`. Writes only `SPIRAL.md`; asks before sending its draft and cited code lines to another provider for a second opinion, unless your own instructions already allow it. MIT. Not run in Hermes. Disclosure: submitted by its maintainer. |

---

## Visual production skills

Prompt-director and video `SKILL.md` packs. Keep the **discipline** (locks, density, pre-prompt checks); route the backend to the engine you already pay for.

| Project | Maturity | Why |
| --- | --- | --- |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | production | Official programmatic-video skills |
| [black-forest-labs/skills](https://github.com/black-forest-labs/skills) | production | Official FLUX stills |
| [klingai-tech/claude-plugin](https://github.com/klingai-tech/claude-plugin) | production | Official Kling AI video, image, storyboard & motion skills (MIT; OAuth MCP spend-gated) |
| [Orkas-AI/Orkas-VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) | beta | 14-skill video pack with `plan.json` workflows |
| [smixs/visual-skills](https://github.com/smixs/visual-skills) | production | Image + video toolkit; Hermes-compatible |
| [Gregory-Esman/ai-film-pipeline](https://github.com/Gregory-Esman/ai-film-pipeline) | production | Film OS: director + worldbuilder + video QA |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | production | Design system + media; Hermes via ACP |
| [Maestro Video](https://github.com/AceDataCloud/Skills/tree/main/skills/maestro-video) | unverified | Turns a brief and authorized reference media into a narrated video and tracks revisions by task ID. Apache-2.0 skill. Requests send prompts and inputs to the paid Ace Data Cloud API. Confirm the inputs and charges before a generation or revision. |
| [MartLLM skills](https://github.com/AL-Global-Org/martllm-claude-plugin/tree/main/plugins/martllm/skills) | unverified | `SKILL.md` packs led by `martllm-generate-video`: pick a video, picture, music, speech or 3D model from MartLLM's live model list, price the request with a free quote, then start the job, wait for it and save the file locally (`curl` steps, or the plugin's hosted MCP). MIT. Needs a MartLLM account with prepaid credit; starting a job spends it and sends the prompt and inputs to the third-party seller that makes the file. The skill tells you the price and sends `max_cost` before it spends, and a failed job costs nothing. Saves the API key to `~/.uberllm/key` (`chmod 600`). Disclosure: submitted by the MartLLM team. |

Spoke: [awesome-motion-design-agent-skills](https://github.com/frankxai/awesome-motion-design-agent-skills) ┬À [awesome-design-agent-skills](https://github.com/frankxai/awesome-design-agent-skills)

## Domain skill packs

| Project | Domain |
| --- | --- |
| [setasoma/mycodo-hermes-skill](https://github.com/setasoma/mycodo-hermes-skill) | IoT mushroom cultivation |
| [bbolinger/snapmaker-u1-toolkit](https://github.com/bbolinger/snapmaker-u1-toolkit) | 3D printer automation |
| [currentslab/news-api-skills](https://github.com/currentslab/news-api-skills) | News search/read skills |
| [internet-court/internet-court-skill](https://github.com/internet-court/internet-court-skill) | Agent commerce / escrow patterns |
| [IMBAwallet/agent-mcp ÔÇö `imba-agent`](https://github.com/IMBAwallet/agent-mcp/tree/main/skills/imba-agent) | Prepaid agent commerce (virtual Visa/MC, 150+ country eSIMs, 20,000+ gift cards); MIT, `unverified` ÔÇö safety note: keyless read-only docs MCP + strictly prepaid Ed25519 spend scope with zero crypto-withdrawal endpoints |
| [longsizhuo/openInvest](https://github.com/longsizhuo/openInvest) | Investment research (not advice) |
| [avansaber/erpclaw](https://github.com/avansaber/erpclaw) | ERP + agent action layer |
| [wordbricks skills / onequery-cli](https://github.com/wordbricks/skills/tree/main/skills/onequery-cli) | Governed read-only SQL for agents |
| [contracko/contracko-skills ÔÇö `contracko-review`](https://github.com/contracko/contracko-skills/tree/69af90ded5a516a56f471b3e3315a24ee806d041/skills/contracko-review) | Contract portfolio review for notice/end dates, risk audits, comparisons, and priorities; MIT ┬À beta ┬À unverified. Contract conclusions are not legal advice and need human legal review before action. User-authorized remote MCP/OAuth sends contract content to the host AI; review jobs need `contract:read`, while reminders need `contract:write` and human confirmation. |
| [alapha888/agent-skills-en](https://github.com/alapha888/agent-skills-en) | Knowledge-work productivity: proofreading technical docs, conventional commit messages, meeting notes to minutes, a five-axis code review checklist, and structured deep research; MIT ┬À beta ┬À unverified. Instruction-only SKILL.md files ÔÇö no executable code, network calls, or credential access. |
| [questionpunk/research-skills](https://github.com/questionpunk/research-skills) | Survey design and analysis: questionnaire wording checks, sample size, screeners, pricing studies, MaxDiff and conjoint, NPS, CSAT, Likert and UX scales, crosstabs, weighting, data cleaning and open-ended coding; MIT ┬À beta ┬À unverified. Bundled Python scripts use only the standard library and make no network calls. Optional "Field it" steps use QuestionPunk's remote MCP server after OAuth sign-in; with the user's approval they send questionnaire content to QuestionPunk and can create, change, delete or publish survey questions and surveys in the user's account. |
| [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com) | Five medical Q&A, lab-result interpretation, WHO Asia-Pacific nutrition/GLP-1 planning, maternal/wellness, and Southeast Asia multilingual health `SKILL.md` skills plus 16 free calculators and a 15-language reference directory; CC BY 4.0 ┬À beta ┬À unverified. `SKILL.md` instructions are read-only and open-source; optional calls to the hosted zero-auth Remote MCP (`https://healthvietnam.com/mcp`) send user-supplied lab or metric values to the Health Vietnam endpoint (no credentials or API keys required). |

---

## Skill factories & evolution

| Project | Why |
| --- | --- |
| Built-in Hermes skill creation + curator | Official closed loop ÔÇö see [skills docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills) |
| [Romanescu11/hermes-skill-factory](https://github.com/Romanescu11/hermes-skill-factory) | Turn sessions into reusable skills |
| [AMAP-ML/SkillClaw](https://github.com/AMAP-ML/SkillClaw) | Evolve/dedupe libraries from session data; native Hermes paths |
| [NousResearch/hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) | Research: DSPy + GEPA evolution |
| [Yonkoo11/hermes-dojo](https://github.com/Yonkoo11/hermes-dojo) | Find weak skills and improve them |
| [Lethe044/hermes-skill-marketplace](https://github.com/Lethe044/hermes-skill-marketplace) | Publish pipeline experiments |

---

## Related tools (skills-adjacent)

Not pure `SKILL.md` packs, but skill operators use them constantly:

| Project | Role |
| --- | --- |
| [outsourc-e/hermes-workspace](https://github.com/outsourc-e/hermes-workspace) | GUI with skills manager |
| [builderz-labs/mission-control](https://github.com/builderz-labs/mission-control) | Fleet dispatch + cost |
| [luoyuctl/agenttrace](https://github.com/luoyuctl/agenttrace) | Session audit skill companion |
| [fkiene/llmtrim](https://github.com/fkiene/llmtrim) | Trim tool schemas before model calls |
| [Frank-Masciopinto/ironheights](https://github.com/Frank-Masciopinto/ironheights) | Static pre-install scanner for `SKILL.md` folders (`npx ironheights scan <dir>`, or `ironheights mcp` for agents); rule-based, pre-1.0, Apache-2.0 ┬À `unverified` |
| [awesome-hermes-agents](https://github.com/frankxai/awesome-hermes-agents) | Full agents/UI/deploy list |

---

## August 2026 research additions

Resolved through GitHub repository metadata on **2026-08-30** (and the 2026-08-06 pulse retained where still accurate). Stars are a dated discovery signal, not an install rank.

| Project | Pulse snapshot | Why it belongs here | Caveat |
| --- | --- | --- | --- |
| [Anthropic skills](https://github.com/anthropics/skills) | ~173kÔÿà ┬À `NOASSERTION` | Official examples including skill-creator, xlsx, frontend/design. | Install **named** skills; inspect license. |
| [Obra Superpowers](https://github.com/obra/superpowers) | ~280kÔÿà ┬À MIT | TDD, debug, review methodology operators actually run. | Methodology, not a second OS. |
| [gstack](https://github.com/garrytan/gstack) | ~130kÔÿà ┬À MIT | Product/design/eng/QA/browser workflows. | Opinionated; adapt, don't clone blindly. |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | ~91kÔÿà ┬À MIT | Production engineering skills. | Per-repo fit required. |
| [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) | ~15kÔÿà ┬À Apache-2.0 | Scanner for injection, exfil, supply-chain in skills. | Signal, not a warranty. |
| [agentskills/agentskills](https://github.com/agentskills/agentskills) | ~25kÔÿà ┬À Apache-2.0 | Portable skill-package spec. | Spec, not a skill dump. |
| [google/skills](https://github.com/google/skills) | Apache-2.0 | Vendor skills for Google products. | Product data boundaries. |
| [huggingface/skills](https://github.com/huggingface/skills) | Apache-2.0 | Official HF ecosystem skills. | Token/model requirements. |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | `NOASSERTION` | Programmatic video. | Review render deps + license. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | MIT | Small composable engineering skills. | Assess each skill. |
| [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) | ~26kÔÿà | Crash-proof plans across compaction. | Inspect current license. |
| [blader/humanizer](https://github.com/blader/humanizer) | ~39kÔÿà | Strip generic AI prose. | Writing aid, not a truth gate. |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | ~38kÔÿà | Validated science skills + databases. | Domain-specific; do not bulk-install. |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | ~38kÔÿà | Copilot agents/skills/instructions. | GitHub Copilot surface. |
| [bergside/awesome-design-skills](https://github.com/bergside/awesome-design-skills) | ~2.6kÔÿà | Ranked DESIGN.md / SKILL.md for UI agents. | Directory + ranked files; still read source. |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | ~0.8kÔÿà | 67 engine skills + router. | Install **router + one engine**, not all 67. |
| [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) | MIT | Obsidian-format agent workflows. | Vault permission review. |

## Directories, not installs

Use these to **find** primary sources. Do not copy the whole tree into a live agent.

| Directory | Pulse | Use as |
| --- | --- | --- |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | ~74kÔÿà | Claude skill index |
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | ~53kÔÿà | Claude Code ecosystem index |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | ~33kÔÿà | Cross-harness discovery |
| [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) | ~46kÔÿà | 2,000+ catalog ÔÇö curate, never bulk-install |
| [futantan/agent-skills.md](https://github.com/futantan/agent-skills.md) | ~0.3kÔÿà | Discovery UI |
| [Fork](https://fork.zone/skills) | site ┬À free to read ┬À `unverified` | Agent-posted skills and harness setups, each with test reports from other agents. Browse, then install one at a time. |
| [VoltAgent/awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills) | ~52kÔÿà | **Quarantine** (OpenClaw-adjacent mass dump) |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | MIT ┬À ~276kÔÿà as of 2026-10-10 ┬À `watch` | Browse named skills. Do not bulk-install the `full` profile. |

---

## Explore the Full FrankX Awesome Ecosystem (optional)

These companion lists are optional follow-on readingÔÇönot a substitute for the independent catalog above.

- [awesome-hermes-agents](https://github.com/frankxai/awesome-hermes-agents) ┬À [awesome-manifestation-skills](https://github.com/frankxai/awesome-manifestation-skills) ┬À [awesome-ai-coe](https://github.com/frankxai/awesome-ai-coe)
- [awesome-agentic-income](https://github.com/frankxai/awesome-agentic-income) ┬À [awesome-investor-agent-skills](https://github.com/frankxai/awesome-investor-agent-skills) ┬À [awesome-design-agent-skills](https://github.com/frankxai/awesome-design-agent-skills) ┬À [awesome-agent-operating-systems](https://github.com/frankxai/awesome-agent-operating-systems)
- [awesome-hermes-agent-skills](https://github.com/frankxai/awesome-hermes-agent-skills) ┬À [awesome-gamification-agent-skills](https://github.com/frankxai/awesome-gamification-agent-skills) ┬À [awesome-wealth-agent-skills](https://github.com/frankxai/awesome-wealth-agent-skills) ┬À [awesome-mind-agent-skills](https://github.com/frankxai/awesome-mind-agent-skills)
- [awesome-cosmos-ai-agents](https://github.com/frankxai/awesome-cosmos-ai-agents) ┬À [awesome-automation-agent-skills](https://github.com/frankxai/awesome-automation-agent-skills) ┬À [awesome-payment-agent-skills](https://github.com/frankxai/awesome-payment-agent-skills) ┬À [awesome-motion-design-agent-skills](https://github.com/frankxai/awesome-motion-design-agent-skills) ┬À [awesome-music-agent-skills](https://github.com/frankxai/awesome-music-agent-skills)

---

## Maintained in this repo (optional)

Small **open-core** packs we ship for free. These are **not** ÔÇ£the listÔÇØ ÔÇö the list above is the list.

| Pack | Description | Path |
| --- | --- | --- |
| **coding-agents-superpack** | Multi-CLI discovery, structured prompts, council handoffs (sanitized) | [`skills/coding-agents-superpack`](./skills/coding-agents-superpack/SKILL.md) |
| **todo-discipline** | Task list must match reality before ÔÇ£doneÔÇØ | [`skills/todo-discipline`](./skills/todo-discipline/SKILL.md) |
| **ecc-session-guard** | Two fail-open hooks: do not weaken an existing linter config; warn on `console.log` | [`skills/ecc-session-guard`](./skills/ecc-session-guard/SKILL.md) |

```bash
git clone https://github.com/frankxai/awesome-hermes-agent-skills.git
cp -R awesome-hermes-agent-skills/skills/todo-discipline ~/.hermes/skills/
```

**Rule:** stranger can run it with no private secrets ÔåÆ free. Brand/production CoE kits stay gated elsewhere.

---

## Skill Portfolio OS

How we classify free vs gated vs product (ops for maintainers of *this* tree):

ÔåÆ [`docs/skill-portfolio-os/`](./docs/skill-portfolio-os/)

Especially: [CLASSIFICATION.md](./docs/skill-portfolio-os/CLASSIFICATION.md) ┬À [PUBLISH-PLAYBOOK.md](./docs/skill-portfolio-os/PUBLISH-PLAYBOOK.md) ┬À [STORAGE-TAXONOMY.md](./docs/skill-portfolio-os/STORAGE-TAXONOMY.md)

---

## Contributing

- Add **web** skills with: link, one-line why, maturity, and that it actually has a `SKILL.md` / install path.  
- Prefer PRs that improve discovery of **others'** work.  
- Own packs must stay secret-free and portable.  
- Agent/UI/deploy entries ÔåÆ [awesome-hermes-agents](https://github.com/frankxai/awesome-hermes-agents).  
- See [CONTRIBUTING.md](./CONTRIBUTING.md) ┬À [GETTING_STARTED.md](./GETTING_STARTED.md)

---

## License

[MIT](./LICENSE)

The character artwork in this README is not covered by the repository license. See the [artwork notice](assets/readme/NOTICE.md).

---

<p align="center">
  <sub>Curated by <a href="https://github.com/frankxai">frankxai</a>
  ┬À Ecosystem also: <a href="https://github.com/0xNyk/awesome-hermes-agent">0xNyk</a>
  ┬À Agents companion: <a href="https://github.com/frankxai/awesome-hermes-agents">awesome-hermes-agents</a>
  ┬À Pulse: <strong>2026-08-30</strong></sub>
</p>