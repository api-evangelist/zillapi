# ZillAPI

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

ZillAPI is an independent provider of U.S. residential property data through a REST API, a hosted MCP server and agent skills: property records, Zestimates (when Zillow has one), photos, schools, tax and price history, listing search, async batch jobs and signed webhooks. Uses publicly available Zillow data retrieved by automated tools. Not affiliated with Zillow Group. ZillAPI is run by Zero Point Studio d.o.o., headquartered in Zagreb, Croatia; its data covers the US market.

**Areas:** Real Estate · PropTech · Property Data · Zillow · Zestimate · Valuation · AVM · Listings · MCP · AI Agents · REST API

## ZillAPI on APIs.io

Everything profiled for ZillAPI is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/zillapi/](https://apis.io/providers/zillapi/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [ZillAPI Account API](https://apis.io/apis/zillapi/zillapi-account-api/) — The Account API from Zillapi — 2 operation(s) for account.
- [Zillapi Buildings API](https://apis.io/apis/zillapi/zillapi-buildings-api/) — The Buildings API from Zillapi — 1 operation(s) for buildings.
- [Zillapi Jobs API](https://apis.io/apis/zillapi/zillapi-jobs-api/) — The Jobs API from Zillapi — 3 operation(s) for jobs.
- [Zillapi Listings API](https://apis.io/apis/zillapi/zillapi-listings-api/) — The Listings API from Zillapi — 4 operation(s) for listings.
- [Zillapi Properties API](https://apis.io/apis/zillapi/zillapi-properties-api/) — The Properties API from Zillapi — 13 operation(s) for properties.
- [Zillapi Search API](https://apis.io/apis/zillapi/zillapi-search-api/) — The Search API from Zillapi — 2 operation(s) for search.
- [Zillapi Webhooks API](https://apis.io/apis/zillapi/zillapi-webhooks-api/) — The Webhooks API from Zillapi — 3 operation(s) for webhooks.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Zillapi Webhooks](https://apis.io/asyncapis/zillapi/zillapi-webhooks/)

#### MCP servers (2)

Model Context Protocol servers that expose the API to agents.

- [MCP registry server.json (com.zillapi/zillow-mcp)](https://apis.io/servers/zillapi/mcp-registry-server-json-com-zillapi-zillow-mcp/)
- [Zillapi - Zillow Data API](https://apis.io/servers/zillapi/zillapi/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [ZillAPI Agentic Access](https://apis.io/agentic-access/zillapi/zillapi-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [BatchPropertyRequest](https://apis.io/schemas/zillapi/zillapi-batch-property-request/)
- [BuildingUnit](https://apis.io/schemas/zillapi/zillapi-building-unit/)
- [Job](https://apis.io/schemas/zillapi/zillapi-job/)
- [Me](https://apis.io/schemas/zillapi/zillapi-me/)
- [SearchRequest](https://apis.io/schemas/zillapi/zillapi-search-request/)
- [SearchWithDetailsRequest](https://apis.io/schemas/zillapi/zillapi-search-with-details-request/)
- [UsageRow](https://apis.io/schemas/zillapi/zillapi-usage-row/)
- [Webhook](https://apis.io/schemas/zillapi/zillapi-webhook/)
- [WebhookCreate](https://apis.io/schemas/zillapi/zillapi-webhook-create/)
- [WebhookCreated](https://apis.io/schemas/zillapi/zillapi-webhook-created/)
- [WebhookDelivery](https://apis.io/schemas/zillapi/zillapi-webhook-delivery/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Zillapi Context](https://apis.io/jsonld/zillapi/zillapi-context/)

#### Collections (7)

Postman and Open Collection request collections.

- [Zillapi: Zillow property data Account API](https://apis.io/collections/zillapi/open-zillapi-account-api/)
- [Zillapi: Zillow property data Buildings API](https://apis.io/collections/zillapi/open-zillapi-buildings-api/)
- [Zillapi: Zillow property data Jobs API](https://apis.io/collections/zillapi/open-zillapi-jobs-api/)
- [Zillapi: Zillow property data Listings API](https://apis.io/collections/zillapi/open-zillapi-listings-api/)
- [Zillapi: Zillow property data Properties API](https://apis.io/collections/zillapi/open-zillapi-properties-api/)
- [Zillapi: Zillow property data Search API](https://apis.io/collections/zillapi/open-zillapi-search-api/)
- [Zillapi: Zillow property data Webhooks API](https://apis.io/collections/zillapi/open-zillapi-webhooks-api/)

#### Overlays (8)

OpenAPI overlays, including conversational phrasing for each operation.

- [ZillAPI Account Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-account-api-phrasing-overlay/)
- [ZillAPI Buildings Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-buildings-api-phrasing-overlay/)
- [ZillAPI Jobs Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-jobs-api-phrasing-overlay/)
- [ZillAPI Listings Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-listings-api-phrasing-overlay/)
- [ZillAPI Openapi Overlay](https://apis.io/overlays/zillapi/zillapi-openapi-overlay/)
- [ZillAPI Properties Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-properties-api-phrasing-overlay/)
- [ZillAPI Search Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-search-api-phrasing-overlay/)
- [ZillAPI Webhooks Api Phrasing Overlay](https://apis.io/overlays/zillapi/zillapi-webhooks-api-phrasing-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [ZillAPI API Rules](https://apis.io/rules/zillapi/zillapi-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [ZillAPI Authentication](https://apis.io/security/zillapi/zillapi-authentication/)
- [ZillAPI Domain Security](https://apis.io/security/zillapi/zillapi-domain-security/)
- [ZillAPI Vulnerability Disclosure](https://apis.io/security/zillapi/zillapi-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [ZillAPI Scopes](https://apis.io/scopes/zillapi/zillapi-scopes/)

#### Plans and pricing (3)

Published plans, tiers and prices.

- [ZillAPI Plans](https://apis.io/plans/zillapi/zillapi-plans/)
- [ZillAPI Plans Pricing](https://apis.io/plans/zillapi/zillapi-plans-pricing/)
- [ZillAPI Price Estimates](https://apis.io/plans/zillapi/zillapi-price-estimates/)

#### Rate limits (1)

Published request limits.

- [ZillAPI Rate Limits](https://apis.io/rate-limits/zillapi/zillapi-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [ZillAPI Finops](https://apis.io/finops/zillapi/zillapi-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.zillapi.com/)
- [Documentation](https://zillapi.com/quickstart/)
- [Getting started](https://zillapi.com/quickstart/)
- [API reference](https://zillapi.com/api/properties/)
- [Pricing](https://zillapi.com/pricing/)
- [Sign up](https://zillapi.com/signup)
- [Blog](https://zillapi.com/blog/)
- [Security](https://github.com/ZeroPointRepo/zillow-skills/blob/main/SECURITY.md)
- [Terms of service](https://zillapi.com/legal/terms/)
- [Privacy policy](https://zillapi.com/legal/privacy/)
- [GitHub](https://github.com/ZeroPointRepo)

## API Evangelist rating

**Kin Score 68.4** — exemplar · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 85.0 |
| Contract quality | 68.4 |
| Contract governance | 31.8 |
| Operational transparency | 50.0 |
| Developer ergonomics | 64.3 |
| Access clarity | 83.0 |

**Agent readiness 60.8** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | yes |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 40.2** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/zillapi/](https://apis.io/providers/zillapi/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for ZillAPI: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/zillapi/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
