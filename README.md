<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" alt="Denis. Telegram bots, scrapers and web apps that take payments and run in production" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img src="assets/stats-light.svg" alt="91 repositories, 4+ years, 18+ Telegram products, 3–7 days typical delivery" width="100%">
</picture>

Telegram: [@denis_larp](https://t.me/denis_larp)

## Selected work

Commercial projects. Most use working names; demos and code walkthroughs on request.

<table>
<tr>
<td width="50%" valign="top">

### Arixo VPN
Telegram Mini App · VPN service

A full VPN service inside Telegram. Users pick a plan, pay and get their configs without leaving the chat. The team runs it from a separate admin panel.

- Mini App storefront and admin panel
- Subscriptions, payments and referrals
- Configs generated for every device

<sub>TypeScript · React · Fastify · Prisma · PostgreSQL</sub>

</td>
<td width="50%" valign="top">

### [Arixo Proxy](https://t.me/ArixoProxyBot?start=p_github)
Telegram proxy service · in production

MTProto proxy for Telegram, a web proxy and VPN, sold and managed in one bot. Payments, renewals and support run without manual work.

- Sales bot with tariffs and auto-renewals
- Operator CRM and a support bot that hands off to people
- Monitoring panel for the whole server fleet

<sub>Python · aiogram 3 · Next.js · PostgreSQL</sub>

</td>
</tr>
<tr>
<td valign="top">

### Atlas
Multi-tenant B2B SaaS

One codebase serves many companies, each with its own data, roles and plan. The hard parts of SaaS are built in from the start.

- Tenant isolation and role-based access
- Plan limits and feature gates
- Background workers with retries and dead-letter handling

<sub>TypeScript · React · Redis · PostgreSQL</sub>

</td>
<td valign="top">

### Silk Route
Cross-border commerce · Mini App

Buyers order goods from 1688, Taobao, Poizon and Pinduoduo through a Telegram Mini App or a web cabinet. Managers handle every order in one admin panel.

- Telegram login, orders, payments, notifications
- Admin panel and a lead form site
- Monorepo: API, Mini App, admin, site

<sub>TypeScript · Fastify · Prisma · Telegram Mini Apps</sub>

</td>
</tr>
<tr>
<td valign="top">

### PriceLens
Price intelligence · Scraping

Paste a product link from a Chinese marketplace and get the final price in rubles in seconds. All three sources sit behind heavy anti-bot protection.

- Taobao, Dewu and Pinduoduo
- Persistent browser sessions for stable scraping
- Exchange rates cached daily

<sub>Python · Playwright · FastAPI · Next.js</sub>

</td>
<td valign="top">

### LeadHunter
Lead engine for freelancers

Watches 7 freelance marketplaces, picks projects that fit your stack and drafts a pitch with an LLM. You send it with one tap in Telegram.

- 7 marketplace adapters
- Lead scoring by stack and budget
- Drafted proposals, approved from Telegram

<sub>Python · Playwright · OpenAI · Telegram</sub>

</td>
</tr>
<tr>
<td valign="top">

### AdDesk
Ad sales for Telegram channels

Advertisers book and pay for a slot in the bot. The admin approves it and the post goes out on schedule.

- Booking flow: format, date, text
- Moderation and scheduled posting
- Web cabinet with calendar, analytics and exports

<sub>Python · aiogram 3 · FastAPI · APScheduler</sub>

</td>
<td valign="top">

### SignalForge
Algorithmic trading bot

Combines whale transactions, market data, news sentiment and social mentions into one signal, and trades only when several sources agree.

- 4 independent async signal sources
- News classified by an LLM
- Risk rules: confirmation window, position limits

<sub>Python · asyncio · OpenAI · PostgreSQL</sub>

</td>
</tr>
<tr>
<td valign="top">

### AgentOps
Control center for AI agents

Coding agents connect over MCP, plan their tasks and report what they did. You follow and steer them from one dashboard.

- Remote MCP server with scoped tokens
- Projects, tasks and an activity feed
- Dashboard with GitHub sign-in

<sub>TypeScript · Next.js · MCP · PostgreSQL</sub>

</td>
<td valign="top">

### BotFoundry
Telegram bot builder

Every customer launches their own Telegram bot from one admin bot, without writing code.

- Many client bots on one codebase
- Bot tokens encrypted at rest
- Webhooks registered per bot

<sub>TypeScript · NestJS · Prisma · PostgreSQL</sub>

</td>
</tr>
</table>

## What I build

| Service | What you get |
|---|---|
| **Telegram bots and Mini Apps** | Shops, subscriptions, paid channels, CRM and support bots with Stripe, crypto and Telegram Stars |
| **Scraping and data** | Marketplaces and catalogs on a schedule, delivered to Excel, Google Sheets, a database or an API |
| **Web apps and SaaS** | Next.js and FastAPI products with sign-in, roles, dashboards and a production deploy |
| **Payments and integrations** | Stripe, Crypto Pay, TON, webhooks, CRMs and third-party APIs connected end to end |
| **Automation with LLMs** | Lead scoring, content pipelines and agents for routine work |

## Stack

| Area | Tools |
|---|---|
| **Languages** | Python, TypeScript, Go, Swift |
| **Backend** | FastAPI, aiogram, Fastify, NestJS, Node.js |
| **Frontend** | Next.js, React, Telegram Mini Apps |
| **Data** | PostgreSQL, Redis, Prisma, Playwright |
| **Infra** | Docker, Linux, Nginx, GitHub Actions |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/languages-dark.svg">
  <img src="assets/languages-light.svg" alt="Share of code by language across all repositories" width="100%">
</picture>

## How we work

1. **Brief.** You describe the idea in a few lines, no spec needed.
2. **Plan and price.** A written scope and a fixed quote the same day.
3. **Build.** Regular progress updates, usually 3–7 days.
4. **Demo.** A test link or a screen recording before handover.
5. **Handover.** Source code, a deploy guide and your own accounts.

Write to [@denis_larp](https://t.me/denis_larp) with what you want to build.
