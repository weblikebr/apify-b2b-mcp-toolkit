---
title: "How to Enrich & Verify 1,000 B2B Leads in n8n for $5.69 (Zero Headless Chrome, MCP-Ready)"
published: true
description: "Build a sub-second, HTTP-only B2B lead enrichment and email verification waterfall in n8n and Claude/Cursor MCP using Pay-Per-Event Apify Actors."
tags: n8n, apify, automation, mcp
---

Most outbound automation pipelines hit the same two bottlenecks: **expensive monthly SaaS seats** and **slow headless-browser scrapers** that eat gigabytes of RAM just to check DNS records and tech stacks.

In this tutorial, you'll build a parallel, **HTTP-only n8n workflow** that enriches a company domain *and* verifies a lead's email in sub-second runs—at a transparent combined cost of **$5.69 per 1,000 leads** (no monthly Actor subscription).

> Need free credits to run everything in this guide? [Create a free Apify account ($5/mo credits included)](https://www.apify.com/).

---

## Architecture Flow

```text
Manual Trigger (or Webhook / Sheet / CRM)
            │
            ▼
      Set Lead Input (domain + email)
       ├──► 1. B2B Domain Intel (256 MB, HTTP-only, ~144–168 ms)
       │       → Tech stack, DNS (MX/SPF/DMARC), email provider, WHOIS/RDAP age
       └──► 2. Bulk Email Verifier (256 MB, HTTP-only, ~158 ms for 3 emails)
               → Syntax, MX/SPF/DMARC, 120+ disposable domains, typo check
            │
            ▼
      3. Merge Enriched Lead Profile (single clean JSON object)
```

Because both HTTP calls run in parallel with **zero Puppeteer/Playwright**, each node finishes in well under a second at just `256 MB` of memory.

---

## Cost Breakdown (1,000 Enriched + Verified Leads)

| Step | Tool / Provider | Pricing Model | Cost per 1,000 Leads |
| :--- | :--- | :--- | :---: |
| Domain enrichment + email check | **Legacy SaaS bundles** (typical monthly plans) | Seat / credit lock-in | `$30 – $100+` (monthly commit) |
| **Domain Intel (this workflow)** | [`newmaicon/b2b-domain-intel-mcp`](https://apify.com/newmaicon/b2b-domain-intel-mcp) | Pay-Per-Event (`$0.005/domain`) | **`$5.00`** |
| **Email Verifier (this workflow)** | [`newmaicon/bulk-email-verifier-mcp`](https://apify.com/newmaicon/bulk-email-verifier-mcp) | Pay-Per-Event (`$0.00069/email`) | **`$0.69`** |
| **Total (no subscription)** | **HTTP-only Apify Suite** | Pay-Per-Event | **`$5.69 / 1,000 leads`** |

### One-Click Live Task Examples (Try Without Setup)
- [Clean Clay & n8n Email Lists (`$0.69/1k`)](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/clay-n8n-email-list-cleaner)
- [Bulk Email Typo Detector (`gmial`/`hotmial`)](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/catch-email-typos-bulk-validator)
- [Detect B2B SaaS Tech Stack & Email Provider](https://apify.com/newmaicon/b2b-domain-intel-mcp/examples/b2b-domain-intel-mcp-task)
- [Bulk Domain DNS, DMARC & RDAP Age Audit](https://apify.com/newmaicon/b2b-domain-intel-mcp/examples/bulk-dns-dmarc-rdap-age-audit)

---

## Step 1 — Get Your Apify Token

1. Sign up on [Apify](https://www.apify.com/) (includes `$5/mo` free usage credits).
2. Go to **Settings → API & Integrations** and copy your Personal API token.
3. Add it to your n8n environment as `APIFY_TOKEN`.

---

## Step 2 — Import the n8n Waterfall Template

Download [`01-b2b-lead-enrichment-waterfall.json`](https://github.com/weblikebr/apify-b2b-mcp-toolkit/blob/main/n8n-templates/01-b2b-lead-enrichment-waterfall.json) from the open-source [apify-b2b-mcp-toolkit](https://github.com/weblikebr/apify-b2b-mcp-toolkit) repository (it also includes the hiring-signals and Brazil CNPJ workflows + pinned MCP config). It wires 5 clean nodes:

1. **Manual Trigger** (swap for Google Sheets, Webhook, or HubSpot trigger in production)
2. **Set Lead Input** (`domain` + `email`)
3. **1. Enrich Domain (Tech + DNS + RDAP)** — `POST https://api.apify.com/v2/acts/newmaicon~b2b-domain-intel-mcp/run-sync-get-dataset-items?token={{ $env.APIFY_TOKEN }}&memory=256`
4. **2. Verify Email ($0.69/1k)** — `POST https://api.apify.com/v2/acts/newmaicon~bulk-email-verifier-mcp/run-sync-get-dataset-items?token={{ $env.APIFY_TOKEN }}&memory=256`
5. **3. Merge Enriched Lead Profile** — joins both branches by position into a unified record.

---

## Step 3 — Plug the Same 5 Tools into Claude Desktop or Cursor (MCP)

All 5 HTTP-only Actors work natively with `@apify/actors-mcp-server`:

```json
{
  "mcpServers": {
    "apify": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "newmaicon/b2b-domain-intel-mcp,newmaicon/ats-jobs-intel-mcp,newmaicon/llm-markdown-reader-mcp,newmaicon/bulk-email-verifier-mcp,newmaicon/brazil-cnpj-enricher-mcp"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Other Actors Included in This Suite
- **[ATS Jobs Intel (`$2.00/1k`, `195 ms`)](https://apify.com/newmaicon/ats-jobs-intel-mcp):** Greenhouse, Lever & Ashby hiring signals with salaries and remote filters.
- **[LLM Markdown Reader (`$2.00/1k`, `225 ms`)](https://apify.com/newmaicon/llm-markdown-reader-mcp):** Clean URL-to-Markdown conversion plus estimated token counts for RAG pipelines.
- **[Brazil CNPJ Enricher (`$1.50/1k`, `356 ms`)](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp):** QSA partners, CNAE, and Simples/MEI lookup with 3-mirror fallback (`BrasilAPI -> MinhaReceita -> CNPJ.ws`).

---

## Need a Custom Actor or Pipeline?

If your team needs a private high-volume Apify Actor, custom n8n waterfall, or MCP server integration, reach out to **WebLike Engineering** at `maicon@weblike.com.br`.
