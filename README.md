# Hudl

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

Hudl is a Lincoln, Nebraska sports performance and analytics technology company founded in 2007. The company started as a video sharing and review platform for high school, college, and professional teams and has grown into a global provider of video capture hardware, performance analysis software, and sports data services. Hudl operates across basketball, baseball, football, ice hockey, rugby, soccer, softball, and volleyball, serving customers from youth clubs through professional leagues. The company's product portfolio spans the core Hudl video platform, Hudl Focus AI-powered capture cameras (Indoor, Outdoor, Flex, Point), Hudl Replay and Hudl Studio for live and tactical analysis, Hudl IQ for American football analytics, Volleymetrics, the Hudl TV livestreaming product, and Hudl Tickets digital ticketing. Through acquisitions Hudl has consolidated several leading performance analysis and football data brands under its umbrella, including Sportscode (performance analysis software), Wyscout (the largest soccer video and stats database), Statsbomb (advanced football analytics), Instat (video and scouting), WIMU and Titan (athlete tracking and wearables), and Signal and ADI. Hudl exposes commercial developer surfaces primarily through Hudl Wyscout (Wyscout Data API, documented as OpenAPI 3.0 at apidocs.wyscout.com, with Database, Stats, Events, and Physical Data packs) and Hudl Statsbomb (the Statsbomb Aggregated API for player-match, player-season, team-match, and team-season data, accessed via the Data Hub, plus the Raw X&Y Tracking Data API and a Wyscout/Statsbomb ID Mapping API). Core Hudl video and Hudl Focus do not publish a public developer API; B2B integrations are sales-mediated. Hudl maintains a public GitHub organization (github.com/hudl) with infrastructure, resilience, and media tooling open source projects (Mjolnir, Fargo, HudlFfmpeg, react-native components), but these are engineering libraries, not product SDKs. Hudl's revenue model is SaaS subscriptions for video, analytics, and data packages, plus camera hardware sales and data licensing.

**Areas:** Sports · Sports Technology · Sports Performance · Sports Analytics · Video Analysis · Performance Analysis · Video Capture · AI Cameras · Coaching · Team Management · Football Analytics · Soccer Analytics

## Hudl on APIs.io

Everything profiled for Hudl is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/hudl/](https://apis.io/providers/hudl/)** — or go straight to one of the APIs or properties below.

### APIs (1)

- [Hudl API](https://apis.io/apis/hudl/hudl-api/) — Hudl provides developer APIs via Wyscout and Statsbomb data services; core Hudl video APIs are not publicly documented.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Hudl Context](https://apis.io/jsonld/hudl/hudl-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Hudl API Rules](https://apis.io/rules/hudl/hudl-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Hudl Domain Security](https://apis.io/security/hudl/hudl-domain-security/)
- [Hudl Trust Center](https://apis.io/security/hudl/hudl-trust-center/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.hudl.com)
- [Documentation](https://apidocs.wyscout.com/)
- [Support](https://support.hudl.com)
- [Changelog](https://www.hudl.com/releases)
- [Blog](https://www.hudl.com/blog)
- [Security](https://www.hudl.com/security)
- [Compliance](https://www.hudl.com/security)
- [Terms of service](https://www.hudl.com/terms)
- [Privacy policy](https://www.hudl.com/privacy)

## API Evangelist rating

**Kin Score 7.5** — minimal · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 48.2 |
| Contract quality | 0.0 |
| Contract governance | 0.0 |
| Operational transparency | 4.8 |
| Developer ergonomics | 7.1 |
| Access clarity | 10.6 |

**Agent readiness 14.8** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 4.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/hudl/](https://apis.io/providers/hudl/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Hudl: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/hudl/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
