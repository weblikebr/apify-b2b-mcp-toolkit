# Fast B2B Data & AI Agent MCP Toolkit (Apify — 256 MB, HTTP-Only)

5 ultra-fast, zero-browser **HTTP-only Apify Actors** + **16 live Public Task Examples** built for **Claude / Cursor MCP**, **n8n**, **Clay**, and **outbound sales / RevOps / KYB teams**.

> New to Apify? [Create a free account ($5/mo credits included)](https://www.apify.com/) — enough to test thousands of rows free every month.

## The 5-Actor Suite

| Actor | Speed (`256 MB`) | Price (Pay-Per-Event) | Best For |
| :--- | :---: | :---: | :--- |
| [**Bulk Email Verifier & Validator**](https://apify.com/newmaicon/bulk-email-verifier-mcp) | `158 ms (3 emails)` | **`$0.69 / 1k`** | Cold outreach list hygiene (MX/SPF/DMARC, 120+ disposables, typos) |
| [**Brazil CNPJ Enricher API**](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp) | `356 ms` | `$1.50 / 1k` | Brazil KYB, QSA partners, CNAE, Simples/MEI (3-mirror fallback) |
| [**B2B Domain Intel & Tech Stack**](https://apify.com/newmaicon/b2b-domain-intel-mcp) | `144–168 ms` | `$5.00 / 1k` | Outbound qualification, tech stack, email provider, DMARC & RDAP age |
| [**Greenhouse, Lever & Ashby Jobs Scraper**](https://apify.com/newmaicon/ats-jobs-intel-mcp) | `195 ms` | `$2.00 / 1k` | Buying-signal hiring trackers, salaries & remote filters |
| [**URL to Clean LLM Markdown & Token Counter**](https://apify.com/newmaicon/llm-markdown-reader-mcp) | `225 ms` | `$2.00 / 1k` | RAG pipelines, AI research agents & compact context windows |

## 16 Ready-to-Run Public Task Examples (1 Click)

### Bulk Email Verifier (`$0.69/1k` — 5 Examples)
- [Verify Cold Email List (MX, DMARC & Disposable)](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/bulk-email-verifier-mcp-task)
- [Disposable & Burn-Email Detector for SaaS Signups](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/disposable-email-detector-saas)
- [Clean Clay & n8n Email Lists Before Cold Outreach](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/clay-n8n-email-list-cleaner)
- [Verify B2B Work Emails & Detect Role Accounts](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/verify-b2b-work-emails-mx-dmarc)
- [Bulk Email Syntax & Domain Typo Fixer](https://apify.com/newmaicon/bulk-email-verifier-mcp/examples/catch-email-typos-bulk-validator)

### Brazil CNPJ Enricher (`$1.50/1k` — 5 Examples)
- [Consulta CNPJ Receita Federal — QSA, CNAE e Simples Nacional](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp/examples/brazil-cnpj-enricher-mcp-task)
- [Brazil KYB Company & Beneficial Owners (QSA) Enricher](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp/examples/brazil-kyb-cnpj-qsa-enricher)
- [Consultar Sócios (QSA) e Capital Social por CNPJ em Lote](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp/examples/consultar-socios-qsa-cnpj-lote)
- [Verificar Optante pelo Simples Nacional e MEI por CNPJ](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp/examples/verificar-simples-nacional-mei-cnpj)
- [Enriquecer CNAE e Situação Cadastral para CRM / RD Station](https://apify.com/newmaicon/brazil-cnpj-enricher-mcp/examples/enriquecer-cnae-crm-hubspot-rdstation)

### B2B Domain Intel (`$5.00/1k` — 2 Examples)
- [Detect B2B SaaS Tech Stack & Email Provider](https://apify.com/newmaicon/b2b-domain-intel-mcp/examples/b2b-domain-intel-mcp-task)
- [Bulk Domain DNS, DMARC, SPF & WHOIS/RDAP Age Audit](https://apify.com/newmaicon/b2b-domain-intel-mcp/examples/bulk-dns-dmarc-rdap-age-audit)

### ATS Jobs Intel (`$2.00/1k` — 2 Examples)
- [Track Remote Engineering & Sales Jobs (Greenhouse/Lever/Ashby)](https://apify.com/newmaicon/ats-jobs-intel-mcp/examples/ats-jobs-intel-mcp-task)
- [Monitor SaaS Startup Hiring Signals & Salaries](https://apify.com/newmaicon/ats-jobs-intel-mcp/examples/startup-hiring-signals-ats-api)

### LLM Markdown Reader (`$2.00/1k` — 2 Examples)
- [Convert Documentation URL to Clean LLM Markdown & Token Count](https://apify.com/newmaicon/llm-markdown-reader-mcp/examples/llm-markdown-reader-mcp-task)
- [Extract Clean Competitor & Pricing Pages for AI Agents (RAG)](https://apify.com/newmaicon/llm-markdown-reader-mcp/examples/competitor-pricing-to-llm-markdown)

## Ready-to-Import n8n Templates
1. [`n8n-templates/01-b2b-lead-enrichment-waterfall.json`](./n8n-templates/01-b2b-lead-enrichment-waterfall.json) — parallel Domain Intel + Email Verifier (`$5.69/1k` combined) merged into one lead profile.
2. [`n8n-templates/02-hiring-signals-outbound.json`](./n8n-templates/02-hiring-signals-outbound.json) — Greenhouse/Lever/Ashby job scanner with remote/priority filter.
3. [`n8n-templates/03-brazil-cnpj-kyb-crm.json`](./n8n-templates/03-brazil-cnpj-kyb-crm.json) — 3-mirror Receita Federal CNPJ enricher (`BrasilAPI -> MinhaReceita -> CNPJ.ws`) mapped for CRM.

## Claude Desktop / Cursor MCP Configuration (Pinned 5-Actor Suite)
Drop [`mcp-config-claude-cursor.json`](./mcp-config-claude-cursor.json) into your MCP client config:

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

## Guide
- [`articles/01-enrich-1000-b2b-leads-n8n-apify-mcp.md`](./articles/01-enrich-1000-b2b-leads-n8n-apify-mcp.md) — How to Enrich & Verify 1,000 B2B Leads in n8n for `$5.69`.

## Custom Enterprise Actors & Pipelines
Need a private Apify Actor, high-volume data pipeline, or n8n/MCP integration? Contact **WebLike Engineering** at `maicon@weblike.com.br`.

## License
MIT © 2026 WebLike Engineering / Maicon Ribeiro
