# Victor Cordeiro

Backend engineer from Recife, Brazil. I build multi-tenant SaaS platforms, mostly
around security, access control and applied AI.

### Work

**Authorization.** Replaced fixed Keycloak roles with granular multi-tenant RBAC
and migrated it in production with zero downtime, running both authz engines in
parallel behind a feature flag until the cutover. It's what made the product
sellable whitelabel: every client manages their own roles instead of waiting on a
deploy.

**Security.** Led an OWASP Top 10 hardening pass across three production apps.
Moved sessions from browser-stored JWTs to encrypted httpOnly cookies behind a
BFF.

**Real-time AI.** Built a social listening product on my own: live chat
ingestion, sentiment analysis and auditable moderation. A heuristic-to-LLM
cascade keeps inference at ~$0.25 per hour of stream analyzed, and falls back to
a local classifier when the provider is down.

**Automation.** Two years on API reliability and process automation: RPA with
Puppeteer and OCR, async pipelines on AWS, parallel scraping in Node.js.

### Stack

TypeScript, Node.js, NestJS, PostgreSQL, MongoDB, ClickHouse, Redis, React,
Next.js, AWS, Docker, Keycloak/OIDC, Jest. Some Python.

### Now

Platform security on a B2B SaaS, plus an AI product end to end. Open to backend
and platform roles, remote or hybrid.

Personal project: [pixorld.com](https://pixorld.com)

### Contact

[LinkedIn](https://linkedin.com/in/vitorcordeiru) ·
[victorcordeiro.contact@gmail.com](mailto:victorcordeiro.contact@gmail.com)
