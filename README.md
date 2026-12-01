### Sujal Sharma

I build integrations and data pipelines that hold up in production: re-runnable, rate-limit-aware, and recoverable when one record goes wrong.

**At Fairground (formerly Orbital), Hyderabad:**
- **CRM sync** for Salesforce, HubSpot and Attio: OAuth, webhooks, a 5-minute scheduled sync, idempotent writes and a replayable dead-letter queue, on BullMQ workers under Kubernetes.
- **Data migrations:** Snowflake → Postgres ingestion; a vendor pipeline moved from AWS Glue/Spark to Databricks, and ClickHouse → Postgres.
- **Webhook ingestion** on tRPC + Next.js, and a 50% cut in build time.

Before that I took page loads from 15 s to 1.2 s (12.5×).

| Project | What it shows |
|---|---|
| **[exa-account-researcher](https://github.com/jai-bhardwaj/exa-account-researcher)** | Company name in, CRM-ready JSON out: funding, hiring, launch and leadership signals from Exa search, plus a cited summary, mapped onto HubSpot/Attio properties. |
| **[csv-to-notion](https://github.com/jai-bhardwaj/csv-to-notion)** | A Notion importer you can run twice. Upserts by key, retries 429s with `Retry-After`, and writes failed rows to a file you can replay. |
| **[driftscan](https://github.com/jai-bhardwaj/driftscan)** | Checks whether two data stores actually agree after a sync. Bucketed count+XOR; finding 6 bad rows in 50,000 reads 1,195 of them. |
| **[k8secret](https://github.com/jai-bhardwaj/k8secret)** | Native macOS client for the Kubernetes API. Signed DMG, sha256-gated updater, fail-closed TLS. MIT. |
| **[mach-zero](https://github.com/jai-bhardwaj/mach-zero)** | C++20 trading system: order book, pre-trade risk gate, Aeron IPC, SBE wire format. ~11k hand-written lines, 173 tests. Demo: https://mach-zero.vercel.app |
| **Pinnacle** ([backend](https://github.com/jai-bhardwaj/trading-backend), [frontend](https://github.com/jai-bhardwaj/pinnaclealgo)) | Multi-user algo trading platform: strategy signals → Redis pub/sub → order manager → broker, with a Next.js dashboard. |

`Python` · `TypeScript` · `React / Next.js` · `Node` · `PostgreSQL` · `Redis` · `Kubernetes` · `Docker` · `C++` · `Swift`

https://sujalsharma.com · http://linkedin.com/in/sharmasujal
