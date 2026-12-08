# Five modules over one scientific record

**Proposed design.** Each module owns a distinct research decision. Stable IDs let downstream work cite the exact versions it consumed. A publication, entity or review event has one canonical record across programs.

| Module | Work and scope | Owned output | Handoff and release |
|---|---|---|---|
| Atlas Library | Navigate L01–L06, organ systems and pathways. Inspect entity synonyms, biomarkers, mechanisms, linked claims and gaps. | Structured Biomedical Knowledge | M01 publishes a small curated catalog. Evidence receives a canonical entity ID and the question it raises. |
| Evidence | Identify publications, guidelines, trials, regulatory decisions and patents. Extract population, study design, outcome, limitations and direction. Manage review, correction, retraction and negative findings. | Scientific Evidence Map | M02 owns sources and extraction. M03 exposes evidence-linked relationships. Intelligence consumes scoped claim versions. |
| Intelligence | Compare technologies by intended use, setting, evidence maturity, alternatives, cost, access and translation barriers. Track institutions, dated advances, patent references, and unmet needs. | Research Opportunity Map | M04 gives Studio a gap with explicit search scope and missing evidence. Patent references alone establish neither efficacy nor freedom to operate. |
| Research Studio | State a question, synthesize findings, document a refutable hypothesis, constraints, required expertise, risks and review decisions. | Scientific Research Blueprint | M05 exports a dated snapshot with citations, dissent and review status. Innovation references that snapshot. |
| Innovation | Group projects under BioBot, BioDefense and BioRestore. Track owners, proposed partners, dependencies, resources, review, maturity gates and outputs. | Biomedical Innovation Portfolio | M06 shows the R001 pilot and its open gates. Portfolio state derives from recorded decisions. |

**Shared capabilities.** Search returns typed results and stable IDs. One source drawer exposes locator, license, version and disposition. Authorization covers private drafts and reviewer actions. Revision history belongs to the object being reviewed. A module can link to a private object only where the reader has access. Settings, profile and search are utilities.

**Scope control.** M01 needs a readable list and detail view, stable entity IDs, limited cross-domain navigation and evidence locators. Defer automated ingestion, autonomous synthesis, large graph rendering, institution-wide collaboration and commercial enrollment. The complete research MVP culminates in a reproducible R001 desk-review walkthrough at M06. A founder can maintain the initial collection manually. Reconsider automation when a measured recurring task has an owner and a quality benchmark. [Milestone gates](18_MASTER_DEVELOPMENT_ROADMAP.md)

**Failure contract.** A missing source locator blocks review acceptance. A retracted source marks dependent outputs for reassessment. A missing external reviewer keeps the blueprint in review-requested state. Missing comparisons remain visible as evidence gaps.
