# Founder interview

What was said on the 2026-06-12 intro call and in the deck, checked against public sources. Then the questions for the next call.


## Deal at a glance

| | |
|---|---|
| Company | Northlake Ltd, Leeds. Incorporated 3 Sep 2023. 6 people. Pre-revenue. |
| Products | Keel: local-first AI memory, MIT core on the package registry. Ledgerline: governed semantic layer over warehouses, $49-99 per user per month. One patent-applied substrate under both. |
| Ask | $1.2M at $8M post-money (15%). 14-16 months runway. Use: 50% product, 20% sales, 20% security, 10% operations. |
| Typical seed terms | A smaller cheque at a lower post-money; structure needs reconciling. |
| Team | the founder, CEO (~12 years enterprise software). the chief data scientist, Chief Data Scientist. A part-time technical advisor with no equity, who narrated the architecture. Seeking a technical co-founder. |
| Cap table | Founder-held; no external investors. A $60K regional innovation grant, first tranche paid. |
| Buyer | Head of data or CDO at department level; compliance holds the veto and funds Vault. Users: analysts, business users, agents via the protocol toolbox. |
| Materials | 12-slide deck with speaker notes, 41-minute call transcript, three websites, the package registry page, company filing. Missing: financial model, data room, contracts, patent filing, benchmark artefact. Ledgerline never demoed. |

## What the founder said, checked

> ✔ verified in an independent source. ◐ partly true or hedged. ✘ contradicted. ? no evidence either way.
| # | Founder said | Where | Status | What we found |
|---|---|---|---|---|
| 1 | 'About 4,500 downloads' of the open-source core | [Call](https://sources.example/022) | Contradicted | the package registry on 2026-06-18: 410 downloads last month, 22 last week, one release (v0.4.2, 2026-05-02). About 11 times apart. The only quantified demand signal. |
| 2 | a large telco 'should become the first paying account after the pilot, maybe, if the security review clears' | [Call](https://sources.example/022) | Unverified | No contract, LOI or pilot claimed. A conversation, triple-hedged in one sentence. |
| 3 | a regional agency has promised to be the first customer | [Call](https://sources.example/022) | Partly | The $60K regional grant is verifiable (first tranche paid). The customer promise is verbal and milestone-contingent. |
| 4 | a storage incumbent is 'keen to keep talking' and asked for exclusivity | [Call](https://sources.example/022) | Unverified | Offered an accelerator seat with a resale exclusivity, declined. By the founder's own account a storage incumbent is also building the same thing in-house. |
| 5 | Pilots with a national-government department and an incubator; design partners across six sectors | [Deck, call](https://sources.example/023) | Partly | Department unnamed. Two incubators used interchangeably and never expanded. Three anonymised testimonials on northlake.example. No count, names or contract status. |
| 6 | TAM $21.5B by 2030; SAM $5.2B Europe; $12.8M ARR from 160 accounts at $80K | [Deck](https://sources.example/023) | Partly | Rebuilt on the Market size tab: $18.4B in 2030 (range $13-27B). The founder's figure counts all of governance, none of retrieval, deducts no overlap. The $80K ACV has no derivation and implies 67-136 seats at list. |
| 7 | 'Vendors who built on the cloud cannot add local-first later; we began offline' | [Deck](https://sources.example/023) | Contradicted | Recallio shipped Recallio Local (local-first, protocol-served, audited) in May 2025. Membase sells self-hosted and air-gapped tiers. Quillgraph raised $7.5M in Feb 2026 to build an offline edge engine. |
| 8 | Three-signal fusion (semantic, temporal, relational); an internal recall metric = 0.941 | [the package registry, call](https://sources.example/024) | Partly | The relational signal ships at fusion weight 0, 'not yet net-positive'. The headline number is two-signal and on an internal eval set. Not comparable to any published benchmark. |
| 9 | 'ahead of the rest' of the memory layers; the public benchmark comparison against Recallio planned | [Call](https://sources.example/022) | Unverified | The comparison has not been run. Recallio, Membase and Tessera publish scores; Northlake publishes none. |
| 10 | Patent applied on the substrate | [Deck](https://sources.example/023) | Unverified | No jurisdiction, date, number or claims. The reference implementation is MIT on the package registry. Components are commodity; prior art in Sable, Lantern and Fennel. |
| 11 | 18-month window before Warehouse B, Warehouse A and Vantage move into the semantic layer | [Deck](https://sources.example/023) | Contradicted | Warehouse A assistant and Warehouse B assistant already ship. Prism, Meridian (Series E, Dec 2025) and Loom already occupy the position and are not named. |
| 12 | Data-protection-driven data residency makes buying from a UK vendor a requirement | [Deck](https://sources.example/023) | Contradicted | The notified Rules impose audit-trail and consent duties, no general residency mandate. Localisation needs a future regulator notification. Cairn is UK-founded and never sold that. |
| 13 | Ledgerline: 40+ connectors, eleven live modules, security attestation / health-data attestation / the regional privacy law evidence packs | [northlake.example](https://sources.example/025) | Partly | Modules and connector list are on the site (company's own count). Ledgerline generates security attestation evidence packs; the company does not hold the standard security attestation. Two Business-tier headline features are marked V2. |
| 14 | Keel agent-protocol server 'shipping in the next few days'; ingests images and video | [Call](https://sources.example/022) | Unverified | Site listed the agent-protocol server as 'coming soon'. Image and video ingestion appears on neither site; documents, mail and calendar do. |
| 15 | Vault (PII redaction, egress audit) is the enterprise upsell | [Deck](https://sources.example/023) | Partly | Named as a funded 6-8 month milestone. It carries the enterprise price point and does not exist. |
| 16 | Everything is owned by the founder | [Call](https://sources.example/022) | Verified | Consistent with the company filing (one director). |


## Next call: questions in priority order

| # | Question | Why | What a good answer looks like |
|---|---|---|---|
| 1 | What does the patent claim? Jurisdiction, filing date, application number. | Moat cannot be assessed without the claim set. Prior art exists for the assembly. | A narrow, specific claim on content-addressed fusion or attribution, with the number. 'It's filed' is not an answer. |
| 2 | 4,500 downloads versus the package registry's 410 a month: what is being counted? | Only quantified demand signal; about 11 times apart. | A named source (the code host clones, a mirror, a pre-release artefact) that can be checked. |
| 3 | How does an $80K blended ACV arise from a $49-99 seat list? | The $12.8M ARR plan rests on it. | A platform-licence price, or an honest revision toward 25-60 seats at list. |
| 4 | Which product is the company? Ledgerline has the price list and the budget line; Keel has the patent and the pitch. | The TAM, the comp set and the hiring plan differ by answer. | A sequencing: Ledgerline funds the runway, Keel is the option, with a date for deciding. |
| 5 | a large telco, a storage incumbent, a regional agency: contract, LOI, pilot or conversation? | Every named logo is hedged. | One document, or a plain 'conversations'. |
| 6 | Why do you think Recallio sunset Recallio Local? | Consolidation and no-demand readings have opposite implications for the wedge. | Evidence of demand for a standalone local memory product from someone other than the founder. |
| 7 | Dated milestones for Vault GA and the standard security attestation. | Both carry the enterprise price point; neither exists. | Months, owners, and what the grant second tranche depends on. |
| 8 | When will the public benchmark comparison run, and will you publish it either way? | Cheapest headwind to remove; unbenchmarked reads as evasive. | A date within the quarter and a commitment to publish. |
| 9 | Why does the comp set omit Tessera, Halcyon, Quillgraph, Prism, Meridian and Loom? | The named set is consumption surfaces and hyperscalers. | Awareness of the open-core peers and a specific reason Keel wins against Tessera. |
| 10 | Who is the technical co-founder, and when? | The technical narrator is a part-time advisor with another CTO role. | A name, or a search with a deadline. |

