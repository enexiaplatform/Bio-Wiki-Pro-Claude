# Operating model and economics

**Decision proposed for founder review.** Fund one small desk-research collection from existing resources. A reproducible, rights-cleared evidence packet for an independent reviewer is the first useful output. The existing business delivers service-assisted quality-lab blueprints for regulated manufacturers. Preserve those obligations and account for them separately. Existing revenue, available staff hours, partner commitments and biomedical willingness to pay are unknown. [Current business direction](../PRODUCT_SOURCE_OF_TRUTH.md)

## Monthly planning worksheet

All quantities below are illustrative planning inputs in USD. They are neither quotes nor a funding commitment. Recalculate with actual time logs, usage and a named budget owner before adding a paid service.

| Item | Small pilot assumption | Monthly implication and control |
|---|---|---|
| Founder curation | 20 source records × 30 minutes plus 4 hours for rights checks, corrections and review preparation | 14 hours. At an illustrative opportunity cost of $30/hour this is $420. Reduce corpus size if measured hours exceed capacity. |
| Local software and data | Existing machine and repository access, local PostgreSQL or portable fixtures, metadata from approved public sources, no full-text bulk archive | $0 incremental service fees assumed. Existing hardware, electricity and cloud account charges need separate measurement. |
| Storage | 20 source records × 10 KB metadata × 3 retained copies | About 600 KB added per month before indexes, backups, logs and exports. Measure actual retained bytes and test recovery from a separate copy. |
| External API requests | One metadata lookup per source plus one refresh and bounded retries | Baseline 40 requests/month before retries. Observe provider terms, quotas and attribution. Stop on quota or rights uncertainty. |
| Model inference | Manual curation initially. No paid calls budgeted | $0 incremental inference. For a proposed provider, estimate input and output tokens separately at quoted rates, add retries, set a hard billing ceiling and obtain approval. |
| Reviewer time | One two-hour review per packet, illustrative $100/hour if contracted | $200 conditional cash expense. Expertise, availability, rate, conflicts and rights require confirmation. Record pending review until supplied. |

Example monthly total with existing equipment and founder labor valued above is $420 economic cost and $0 incremental cash before expert review. Adding the illustrative paid review yields $620 economic cost and $200 cash. This omits taxes, counsel, licensed content, insurance, security operations and hosting. Determine applicable items and obtain quotes before offering institutional access. Maintain a ledger with quantities, observed unit prices, rights, account owner and variance. Export compact JSON/CSV with schema version and source identifiers to keep switching cost visible.

## Investment triggers

| Observed need | First response | Evidence required for paid upgrade |
|---|---|---|
| Review queue outgrows founder time | Reduce scope and release frequency | Named qualified reviewer, defined deliverable, fee cap and funding |
| Second institution needs shared access | Share a rights-cleared, versioned export | Signed scope, role isolation, recovery test, retention policy, costed hosting and security owner |
| Graph exploration is slow | Index and measure representative relational queries | Recorded workload plus measured shortfall, comparative benchmark, export and rollback plan |
| Source or AI API limits impede the pilot | Cache permitted metadata, batch refreshes, retain manual extraction | Terms permit use, measured time saved, approved budget and cancellation route |

## Commercial hypotheses

| Possible model | Cheapest credible demand test | Commercial or ethical gate |
|---|---|---|
| Research intelligence subscription | Offer a sample recurring evidence update and ask a budget holder to specify decision, frequency and spend | Repeated use and explicit purchasing intent |
| Institutional workspaces | Observe a reviewer and researcher exchanging a packet | Named buyer, procurement, collaboration need and access-control requirements |
| Scientific evidence services | Seek a scoped request for a traceable evidence table | Agreed review burden, scope, rights and fee |
| Technology landscape research | Ask an R&D team to evaluate a dated comparison with gaps | Evidence the output changes a research priority |
| R&D decision support | Observe interpretation of a conflicting-evidence brief | Defined research decision and limits on downstream reliance |
| Academic collaboration | Request methodological critique through legitimate contacts when authorized | Written partner roles, publication freedom, attribution and IP rights |
| Sponsored research | Ask for a hypothetical statement of work | Independent conclusions, disclosure and publication rights |
| Research licensing | Inventory original rights-cleared schemas or curated outputs | Ownership, upstream redistribution terms and identified licensee |
| Technology commercialization | Revisit only after independently validated research | Separate feasibility, regulatory, manufacturing, capital and clinical gates |

No biomedical price, forecast or purchase commitment follows from legacy pricing. Early evidence of interest is weaker than a signed scoped engagement. Track repeated requests, actual hours and attributable costs before selecting a model.
