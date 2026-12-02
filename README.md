# Victor Cordeiro

Software engineer from Recife, Brazil (UTC-3). I build and secure multi-tenant
SaaS platforms, and AI features that stay cheap to run in production.

### Work

**Authorization.** Replaced fixed Keycloak roles with granular, per-tenant RBAC
and migrated it in production with zero downtime. Both authorization engines ran
in parallel behind a feature flag, and every mismatch was fixed before the
cutover. Each client now manages its own roles instead of waiting for a deploy,
which made the product sellable as whitelabel.

**Security.** Ran an OWASP Top 10 hardening pass across three production apps
and closed issues in five categories. Moved sessions from browser-stored JWTs to
encrypted httpOnly cookies behind a BFF, so tokens are no longer reachable from
JavaScript.

**Real-time AI.** Built a social listening product as the only engineer, from
first commit to staging in 20 days: live chat ingestion, sentiment analysis and
auditable moderation. A heuristic-to-LLM cascade, adaptive aggregation windows
and per-customer token budgets keep inference at about $0.25 per hour of stream,
with a local classifier as fallback when the provider is down.

**Data pipelines.** Built [Alertribuna](https://alertribuna.tech), which sends
lawyers their court notices every morning on Telegram or WhatsApp. A streaming
reader parses about 1.3 million notices a day in 38 seconds and cut peak memory
from 1.32 GB to 255 MB.

**Automation.** RPA with Puppeteer and OCR that cut manual work by up to 80%,
async pipelines on AWS (S3, Lambda, SQS), and parallel scraping of up to 14
sources in Node.js.

### Projects

- **[Alertribuna](https://alertribuna.tech)** (private code). Legal alert SaaS
  that streams Brazil's national judicial gazette every day and tells each
  lawyer what was published about their cases. NestJS, Prisma, PostgreSQL.
- **[tolper](https://github.com/vitucordeiro/tolper)**. GitHub App that answers
  issue comments with an LLM, driven by webhooks. Node.js, Octokit, OpenAI.
- **[genmusic-back](https://github.com/vitucordeiro/genmusic-back)** and
  **[genmusic-front](https://github.com/vitucordeiro/genmusic-front)**. Turns a
  mood described in plain words into a Spotify playlist. NestJS, Gemini,
  Spotify Web API, Next.js.

### AI

- **In products:** LLM integration (OpenAI, Gemini), RAG, heuristic-to-LLM
  cascades, token budgets per customer, and fallbacks for provider outages.
- **In my workflow:** I use AI coding agents and MCP every day. They write,
  review, and the tests decide. I measure quality by reopened pull requests and
  production bugs, not by speed.

### Stack

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, SQL |
| Back end | Node.js, NestJS, Express, Prisma, TypeORM, BullMQ, REST, webhooks, SSE |
| Front end | React, Next.js (App Router, Server Components), React Native |
| Data | PostgreSQL, Redis, MongoDB, ClickHouse |
| Cloud and infra | AWS (S3, Lambda, SQS, EKS), Docker, GitHub Actions |
| Security | OWASP Top 10, RBAC, OAuth 2.0 / OIDC, Keycloak, BFF sessions, LGPD |
| AI | LLMs (OpenAI, Gemini), RAG, cost control, MCP, AI coding agents |
| Testing | Jest, Vitest |
| Automation | Puppeteer, OCR, RPA, web scraping |

### Now

Platform and security work on a B2B multi-tenant SaaS, and running Alertribuna
end to end.

### Contact

[LinkedIn](https://linkedin.com/in/vitorcordeiru) ·
[victorcord@proton.me](mailto:victorcord@proton.me)
