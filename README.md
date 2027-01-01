<img src="./assets/header.svg" alt="Haidir Magribi, AI full-stack engineer" width="100%">

I find the step in a business that leaks money or time, and build the software that closes it. I have done this for
shops, sales teams, manufacturers and consumers, from the first spec to the store release and the support after it.

I'm Haidir, based in Jakarta, Indonesia. I run PT HM Tech Innovation and I'm open to contract work and remote roles.

[Email](mailto:official@mrwealthai.com) &nbsp;·&nbsp; [LinkedIn](https://id.linkedin.com/in/haidir-magribi) &nbsp;·&nbsp; [YouTube](https://www.youtube.com/@haidir_tech) &nbsp;·&nbsp; [Google Play](https://play.google.com/store/apps/developer?id=Hai+developer)

<br>

## What I've built

<table>
<tr>
<td width="33%" valign="top"><a href="#ao-kasir"><img src="./assets/apps/thumb-ao-kasir.webp" alt="AO Kasir screenshot" width="100%"></a><br><a href="#ao-kasir"><b>AO Kasir</b></a><br>Offline-first POS with marketplace stock sync</td>
<td width="33%" valign="top"><a href="#outreach-console"><img src="./assets/apps/thumb-outreach.webp" alt="Outreach Console screenshot" width="100%"></a><br><a href="#outreach-console"><b>Outreach Console</b></a><br>B2B email outreach with approvals and HubSpot</td>
<td width="33%" valign="top"><a href="#mcp-servers"><img src="./assets/apps/thumb-mcp.webp" alt="MCP servers screenshot" width="100%"></a><br><a href="#mcp-servers"><b>MCP servers</b></a><br>Let AI assistants work in company tools, safely</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="#asapradar"><img src="./assets/apps/thumb-asapradar.webp" alt="AsapRadar screenshot" width="100%"></a><br><a href="#asapradar"><b>AsapRadar</b></a><br>Smoke and air quality on your commute</td>
<td width="33%" valign="top"><a href="#flagcheck"><img src="./assets/apps/thumb-flagcheck.webp" alt="FlagCheck screenshot" width="100%"></a><br><a href="#flagcheck"><b>FlagCheck</b></a><br>Reads chats, spots scams, drafts replies</td>
<td width="33%" valign="top"><a href="#propforma-lens"><img src="./assets/apps/thumb-propforma.webp" alt="PropForma Lens screenshot" width="100%"></a><br><a href="#propforma-lens"><b>PropForma Lens</b></a><br>Property listing to Excel model in one click</td>
</tr>
<tr>
<td width="33%" valign="top"><a href="#hazmatship"><img src="./assets/apps/thumb-hazmatship.webp" alt="HazmatShip screenshot" width="100%"></a><br><a href="#hazmatship"><b>HazmatShip</b></a><br>Keeps hazardous goods off air shipping</td>
<td width="33%" valign="top"><a href="#ao-mart"><img src="./assets/apps/thumb-ao-mart.webp" alt="AO Mart screenshot" width="100%"></a><br><a href="#ao-mart"><b>AO Mart</b></a><br>Quick-commerce storefront tied to the POS</td>
<td width="33%" valign="top"><a href="#strata"><img src="./assets/apps/thumb-strata.webp" alt="Strata screenshot" width="100%"></a><br><a href="#strata"><b>Strata</b></a><br>Project tracking that AI assistants can use</td>
</tr>
</table>

Every picture is the real application. Business apps are shown with sample data.

<br>

## Business systems

### AO Kasir
`Tauri` `Next.js 16` `React 19` `SQLite` `Supabase` · private repository

**The problem:** a minimarket sells the same stock at the counter and on marketplaces. Stock goes out of sync, the
internet drops, and the owner cannot see what happens at the till.

<img src="./assets/apps/ao-kasir-catalog.webp" alt="AO Kasir product catalogue with Shopee and TikTok links per product" width="100%">

- **Sells without internet.** Every sale is saved on the shop's own computer first and syncs to the cloud later.
- **Connected to marketplaces.** A sale at the counter updates Shopee stock, and online orders arrive on the cashier's screen. Products can also be linked to TikTok Shop.
- **Flags possible cashier fraud.** An owner-only report ranks activity that deserves a second look. Cashiers never see it, and the log behind it shows if anyone has altered it.
- **Reports an owner can act on.** Margin, tax, shifts, supplier debt and cash flow, exported to Excel or PDF.

<img src="./assets/apps/ao-kasir-reports.webp" alt="AO Kasir owner reports with revenue, cost, gross profit and margin" width="100%">

### Outreach Console
`Next.js 16` `PostgreSQL` `Drizzle` `HubSpot API` `Gmail API` · private repository

**The problem:** sales teams lose prospects between a spreadsheet, a mailbox and a CRM, and keep emailing people who asked them to stop.

<img src="./assets/apps/outreach-console.webp" alt="Outreach Console: work waiting for a person, and the checks on a prospect found by AI" width="100%">

- **Finds and checks prospects.** AI searches for companies, then verifies the website, city, line of business and email before a person accepts them.
- **Sends in sequence, with approval.** Four emails per prospect from the brand's own mailbox, within daily limits. Nothing leaves without a person's approval.
- **Stops by itself.** A reply, a STOP or a bounce cancels the remaining emails.
- **Keeps HubSpot up to date.** Replies and tasks are recorded there under the salesperson responsible.

### Strata
`Next.js 16` `React 19` `MariaDB` `OAuth 2.1` `MCP` · private repository

**The problem:** managers learn that a project is late when it is already late.

<img src="./assets/apps/strata.webp" alt="Strata portfolio timeline with project health per project" width="100%">

- **Shows risk early.** Progress is compared with the calendar, so a project is marked at risk before its deadline.
- **Works with AI assistants.** Gemini or Claude can read and update projects through a built-in MCP server, with the same permissions as the person using it.
- **Accountable.** Access is checked on the server for every request, and every change is logged.

### AO Mart
`Next.js` `Supabase` `PWA` · [Preview](https://aomart-ten.vercel.app), online payment not switched on yet

**The problem:** marketplace commission eats a grocery shop's margin.

<img src="./assets/apps/ao-mart.webp" alt="AO Mart mobile storefront: shopping, cart, delivery pin and shop chat" width="100%">

- **The shop's own sales channel.** Customers can order without an account, pin their address on a map and chat with the shop.
- **One stock for everything.** It is built to share its catalogue and orders with AO Kasir.

### QuoCost
`Next.js` `Prisma` `PDF parsing` · private repository

Turns a quotation PDF into an itemised installation cost. Each result keeps the tariff version that produced it, so an
old quote still gives the same number after prices change.

<img src="./assets/apps/quocost.webp" alt="QuoCost dashboard with a sample calculation" width="100%">

<br>

## MCP servers

MCP lets an AI assistant such as Claude use a company's own systems. The hard part is permissions: the assistant must
never see more than the person who is asking.

<img src="./assets/apps/dingtalk-mcp.webp" alt="Admin console of the DingTalk MCP gateway, with access and rate limit per tool" width="100%">

| Server | What it lets an assistant do | How it stays safe |
|---|---|---|
| **DingTalk gateway** | Approvals, projects, tasks and calendar from a chat | Each employee signs in with their own account. Tokens are encrypted, write actions need confirmation, and admins control every tool. |
| **Strata** | Create, read and update projects | OAuth 2.1 with PKCE, and the same role checks as the web app |
| **Google Drive** | Query Sheets, Docs and Slides | Read-only, per user. Extends the open-source [google_workspace_mcp](https://github.com/taylorwilsdon/google_workspace_mcp). |
| **YouTube** | Upload, schedule and read channel statistics | Separate sign-in and permissions |

<br>

## Products

### AsapRadar
`Expo` `React Native` `MapLibre` `Supabase` · [Google Play](https://play.google.com/store/apps/details?id=id.asapradar.app)

**The problem:** in haze season, a city-wide air quality number does not say whether your own road is safe.

<img src="./assets/apps/asapradar.webp" alt="AsapRadar screens: radar, route detail, data map and road report" width="100%">

- **Follows your route.** Combines NASA fire hotspots with wind forecasts to project smoke onto your daily commute.
- **Gives an answer.** When to leave, and whether to wear a mask. No ads or trackers.

### FlagCheck
`Expo` `React Native` `LLM` · [Google Play](https://play.google.com/store/apps/details?id=app.flagcheck.mobile)

**The problem:** people send money to scammers, or freeze over a message, because they cannot read what is behind it.

<img src="./assets/apps/flagcheck.webp" alt="FlagCheck screens: suggested replies, scam warning, red flag score and reply from a notification" width="100%">

- **Warns before you pay.** Points out the signs of a scam in a conversation and explains them.
- **Helps you answer.** Drafts replies in your own style, in English, Indonesian and Spanish.
- **Private.** No account needed, and screenshots are not kept.

### PropForma Lens
`Chrome extension` `TypeScript` `Excel` · [Repository](https://github.com/haydiru/propforma)

**The problem:** analysts retype property listings into spreadsheets before they can judge a deal.

<img src="./assets/apps/propforma-workbook.webp" alt="Ten-year cash flow workbook generated by PropForma Lens" width="100%">

- **A working model.** Produces a workbook with live formulas: cash flow, debt, returns and sensitivity.
- **Runs in the browser.** Listing data never leaves the user's computer.

### HazmatShip
`Shopify Functions` `React Router` `TypeScript` · [Video demo](https://youtu.be/eVd9d4I1zMk), submitted to the Shopify App Store

**The problem:** a shop that sells lithium batteries must not let a customer choose air shipping.

<img src="./assets/apps/hazmatship-checkout.webp" alt="Shopify checkout where HazmatShip leaves only ground shipping for a lithium battery" width="100%">

- **Acts at checkout.** Hides air and express options when the cart contains hazardous goods, and blocks places without ground service.
- **Testable.** A simulator in the dashboard shows what a customer would see.

<br>

## Public code

| Repository | What to look at |
|---|---|
| [HR Automation](https://github.com/haydiru/HR-Automation) | Recruitment SaaS that scores CVs with an LLM. Company data is separated in the database itself with row-level security. |
| [KasirPro](https://github.com/haydiru/Kasir-Pro) | Shift reports, petty cash, supplier bills and payroll for minimarkets. Matches Gmail payment notices to recorded sales. |
| [BeMind](https://github.com/haydiru/BeMind) | Flutter app that turns a CV or voice note into English speaking practice, with fallback across AI providers. |
| [mrwealthai-com](https://github.com/haydiru/mrwealthai-com) | Company site and product registry. |

<br>

## My standard for every build

AI tools make it easy to produce a demo. These are the parts that keep a system running once real people and real money depend on it.

| | What I do | Where |
|---|---|---|
| **Spec first** | A written product spec and interface spec before code | All projects above |
| **Access control** | Permissions enforced on the server or in the database, never only on the screen | Strata, HR Automation |
| **Protected secrets** | Tokens encrypted with AES-256-GCM | DingTalk gateway |
| **Audit trail** | Sensitive actions recorded with who and when | AO Kasir, Outreach Console, Strata |
| **Built for failure** | Offline work, queues, retries and backups | AO Kasir, Outreach Console |
| **Room to grow** | Separate data per company or brand, and AI providers that can be swapped | HR Automation, Outreach Console |

I work alongside AI coding agents and review what they produce.

<br>

## Activity

<img src="./assets/stats.svg" alt="Commits and languages over the last 12 months, across owned, collaborator and private repositories" width="100%">

Counted from every repository I work in, including private and client repositories, and regenerated daily by
[a GitHub Action](.github/workflows/stats.yml). Private repositories are counted but never named.

<br>

## Stack

| Area | Tools |
|---|---|
| Languages | TypeScript, JavaScript, Dart, Python, SQL, C#, PHP |
| Web | Next.js, React, Tailwind CSS, shadcn/ui |
| Mobile and desktop | React Native (Expo), Flutter, Tauri |
| Data | PostgreSQL, Supabase, MariaDB, SQLite, Prisma, Drizzle |
| AI | Gemini, OpenAI and Anthropic APIs, OpenRouter, MCP |
| Integrations | HubSpot, Shopify, Shopee, Gmail, Google Drive, DingTalk, n8n |
| Infrastructure | Docker, Coolify, Vercel, Fly.io, Cloudflare |

<br>

[Email](mailto:official@mrwealthai.com) &nbsp;·&nbsp; [LinkedIn](https://id.linkedin.com/in/haidir-magribi) &nbsp;·&nbsp; [YouTube](https://www.youtube.com/@haidir_tech) &nbsp;·&nbsp; [Google Play](https://play.google.com/store/apps/developer?id=Hai+developer)
