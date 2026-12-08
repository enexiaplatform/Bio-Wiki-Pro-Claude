# Knowledge graph and logical data model

**Repository evidence.** The application opens a PostgreSQL pool through Drizzle. Existing tables cover content, users, purchases, and reviewed Quality Lab projects and revisions. Historical migrations require reconciliation. This is a source audit, with live deployment state unverified. [Schema](../../shared/schema.ts) · [Database setup](../../server/db.ts) · [Migration guidance](../DB_MIGRATIONS.md)

|Option|Integrity, semantics and query fit|Delivery and operating trade-off|
|---|---|---|
|A. PostgreSQL, standard indexes and joins|Foreign keys and transactional versions support source-to-claim lookups, neighborhood filters and bounded recursive joins.|Existing skills and tooling, portable SQL, one restore path. Benchmark high-degree nodes before assuming deep traversal will scale.|
|B. PostgreSQL with vector or graph extensions|Adds candidate similarity or specialized traversal. Semantic similarity still needs evidence review.|Adds provider compatibility, rebuild costs, extension upgrades and search relevance evaluation. Adopt only for a measured retrieval deficit.|
|C. Relational plus dedicated graph store|Flexible multihop exploration. Provenance must survive projection and deletion across both stores.|Second backup, eventual consistency, dual monitoring and specialist skills. Reconsider only after bounded queries miss a documented latency target at realistic load.|

**Recommendation.** Choose A for initial metadata, scoped to an isolated biomedical schema or development database. M01 can validate a small curated slice as version-controlled records before any DB migration. Benchmark trace-to-source, contradiction lookup and two-hop neighborhoods with representative cardinalities first. Revisit B for retrieval after testing exact-ID search, aliases and text ranking. Revisit C only with query evidence and a funded operator. No automatic embedding or graph subscription.

|Logical area|Keys and invariants|
|---|---|
|Entity and version|entity_id, type, retired_at. Version keyed by entity_id and revision, immutable with creator, creation time, definition and parent revision. Domain membership many-to-many.|
|External identifier|Namespace, accession, release, entity_id, mapping type and mapping decision. A conflicting exact match raises a curation task.|
|Source and report|source_id, authority, access policy and rights version. report_id, external report IDs, source version, retrieval date and correction links.|
|Study|study_id, design, population/model, comparator, outcome, timing, sponsor. Join table to reports and registry records to prevent duplicate counting.|
|Evidence|evidence_id, report revision, study_id where relevant, locator, permitted quotation or curator paraphrase, limitations and extraction method.|
|Scientific claim and relationship|claim_id, revision, stable subject and object IDs, qualified predicate, direction, context, population/model, applicability, limitations, extraction method, evidence class, created_at, last_reviewed_at, reviewer when available, review state, withdrawal or supersession. Scientific edges project these records.|
|Evidence position|Evidence-to-claim link with stance (supports, conflicts, inconclusive) and reasoning. Comparisons reference both claim versions, specify comparability and capture disagreement.|
|Review and version events|Append-only actor, role, timestamp, subject revision, action, rationale, conflict declaration, prior state and next state. New evidence can reopen review.|
|Research workspace|Program → project → question → hypothesis version. Hypothesis includes prediction, alternatives, disconfirming evidence and owner. Research outputs reference exact source, claim and hypothesis versions. Milestones track deliverable, owner and completion evidence.|
|Release|Immutable manifest of approved versions, attribution and scope. A tombstone can suppress a withdrawn version from current views while preserving an audit reference.|

Every substantive edge requires at least one source-linked evidence item to enter a public release. Explicit unknowns are allowed for genuinely unreported context and must be visible. Hypotheses may remain private drafts without evidence and have separate IDs and publication rules. Administrative links such as project ownership do not imply scientific relationships.

**Acceptance probes.** Trace one displayed claim to its exact locator and reviewer. Follow a trial from two reports and count the study once. Attach contrary evidence without overwriting earlier findings. Withdraw a source and identify all affected releases, downstream claims and outputs. Reject any patient-level event at intake. Restore an older manifest while preserving withdrawal warnings. These are proposed tests.
