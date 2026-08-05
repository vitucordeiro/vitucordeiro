# Hi, I'm Victor 👋

Backend engineer from Recife, Brazil. I work on the unglamorous half of SaaS:
auth, permissions, billing, the stuff that pages you at 3am. Lately with a
growing pile of applied AI on top.

### What I've been up to

**Authorization, the hard way.** Replaced fixed Keycloak roles with granular
multi-tenant RBAC and migrated it in production with zero downtime, running two
authz engines side by side behind a feature flag until the cutover. Exactly as
nerve-racking as it sounds. It's also what let the product be sold whitelabel,
since every client now manages their own roles instead of waiting on a deploy.

**Security that ships.** Led an OWASP Top 10 hardening pass across three
production apps, and moved sessions out of browser-stored JWTs into encrypted
httpOnly cookies behind a BFF.

**Real-time AI on a budget.** Built a social listening product solo: live chat
ingestion, sentiment analysis, auditable moderation. A heuristic-to-LLM cascade
keeps inference at ~$0.25 per hour of stream analyzed, and it degrades to a local
classifier when the provider goes down instead of just giving up.

**Automation.** RPA and scraping pipelines. I've automated more government
websites than I'd like to admit.

### Stack

`TypeScript` `Node.js` `NestJS` `PostgreSQL` `MongoDB` `ClickHouse` `Redis`
`React` `Next.js` `AWS` `Docker` `Keycloak/OIDC` `Jest`

Mostly TypeScript, some Python. Hexagonal architecture when the domain earns it,
plain modules when it doesn't.

### Currently

Splitting my time between platform security on a B2B SaaS and building an AI
product end to end. Open to backend and platform roles, remote or hybrid.

Also keeping [pixorld.com](https://pixorld.com) alive in my spare time.

### Say hi

[LinkedIn](https://linkedin.com/in/vitorcordeiru) ·
[victorcordeiro.contact@gmail.com](mailto:victorcordeiro.contact@gmail.com)
