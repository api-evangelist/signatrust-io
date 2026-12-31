# SignaTrust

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

SignaTrust provides blockchain‑backed electronic signature services enhanced with AI contract analysis. Its platform offers tamper‑evident, independently verifiable proof of signing events, audit trails, public timestamps, and integration with Solana for immutable records. Users can manage signing order, document storage, and receive AI‑driven clause suggestions, while free tier allows ten envelopes per month.

**Areas:** Company · E-signature · Blockchain · AI · Digital-Trust · Document-Management

## SignaTrust on APIs.io

Everything profiled for SignaTrust is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/signatrust-io/](https://apis.io/providers/signatrust-io/)** — or go straight to one of the APIs or properties below.

### APIs (8)

- [SignaTrust Authentication API](https://apis.io/apis/signatrust-io/signatrust-io-authentication-api/) — Verify an API key and inspect its scopes
- [SignaTrust Documents API](https://apis.io/apis/signatrust-io/signatrust-io-documents-api/) — Upload and download document files
- [SignaTrust Envelopes API](https://apis.io/apis/signatrust-io/signatrust-io-envelopes-api/) — Create and manage signature envelopes. **Who can read and who can change an envelope.** Every request acts as the API key's user. Changes are owner-only:…
- [SignaTrust Health API](https://apis.io/apis/signatrust-io/signatrust-io-health-api/) — Service health check endpoints (no authentication required)
- [SignaTrust Signers API](https://apis.io/apis/signatrust-io/signatrust-io-signers-api/) — Manage signers on an envelope
- [SignaTrust Templates API](https://apis.io/apis/signatrust-io/signatrust-io-templates-api/) — Create, manage, and browse reusable document templates
- [SignaTrust Verification API](https://apis.io/apis/signatrust-io/signatrust-io-verification-api/) — Verify blockchain-anchored transactions (no authentication required)
- [SignaTrust Webhooks API](https://apis.io/apis/signatrust-io/signatrust-io-webhooks-api/) — Manage webhook subscriptions for event notifications. **Delivery is at-least-once — you must deduplicate.** An event is written durably before any attempt…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Signatrust Io Webhooks](https://apis.io/asyncapis/signatrust-io/signatrust-io-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SignaTrust Agentic Access](https://apis.io/agentic-access/signatrust-io/signatrust-io-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [AuthVerifyResponse](https://apis.io/schemas/signatrust-io/signatrust-io-auth-verify-response/)
- [CreateEnvelopeRequest](https://apis.io/schemas/signatrust-io/signatrust-io-create-envelope-request/)
- [DocumentUploadRequest](https://apis.io/schemas/signatrust-io/signatrust-io-document-upload-request/)
- [DocumentUploadResponse](https://apis.io/schemas/signatrust-io/signatrust-io-document-upload-response/)
- [EvidenceBundleLinkResponse](https://apis.io/schemas/signatrust-io/signatrust-io-evidence-bundle-link-response/)
- [EvidenceBundleResponse](https://apis.io/schemas/signatrust-io/signatrust-io-evidence-bundle-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Signatrust Io Context](https://apis.io/jsonld/signatrust-io/signatrust-io-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SignaTrust API Rules](https://apis.io/rules/signatrust-io/signatrust-io-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [SignaTrust Authentication](https://apis.io/security/signatrust-io/signatrust-io-authentication/)
- [SignaTrust Domain Security](https://apis.io/security/signatrust-io/signatrust-io-domain-security/)
- [SignaTrust Trust Center](https://apis.io/security/signatrust-io/signatrust-io-trust-center/)
- [SignaTrust Vulnerability Disclosure](https://apis.io/security/signatrust-io/signatrust-io-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [SignaTrust Plans Pricing](https://apis.io/plans/signatrust-io/signatrust-io-plans-pricing/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.signatrust.io/)
- [Documentation](https://www.signatrust.io/docs/claude)
- [API reference](https://www.signatrust.io/api-docs)
- [Pricing](https://www.signatrust.io/pricing)
- [Support](https://www.signatrust.io/support)
- [Blog](https://www.signatrust.io/blog)
- [Compliance](https://www.signatrust.io/trust)
- [Terms of service](https://www.signatrust.io/terms)
- [Privacy policy](https://www.signatrust.io/privacy)

## API Evangelist rating

**Kin Score 66.8** — exemplar · rubric 0.46.0 · scored 2026-12-31

| Facet | Score |
|---|---|
| Discoverability | 83.9 |
| Contract quality | 72.2 |
| Contract governance | 79.1 |
| Operational transparency | 16.7 |
| Developer ergonomics | 57.4 |
| Access clarity | 71.9 |

**Agent readiness 53.3** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |
| Account Automation | na |

**Regulatory alignment 34.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/signatrust-io/](https://apis.io/providers/signatrust-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SignaTrust: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/signatrust-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
