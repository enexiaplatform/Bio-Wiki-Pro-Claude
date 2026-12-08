# Biomedical ontology and identifier contract

**Design proposal.** An immutable Atlas ID addresses the local editorial record across releases. It resolves to a versioned definition and links to established identifiers. Mint a local concept only for an actual research need. The following types comprise a vocabulary design, with implementation limited to the reviewed R001 slice.

|Type|Identity criterion and preferred external anchor|
|---|---|
|Gene / protein|Organism-specific gene locus (NCBI Gene) / protein product (UniProt accession plus isoform where significant)|
|Molecular pathway / biological process|Curated pathway record in Reactome / process concept in GO|
|Metabolite / antimicrobial agent|Chemical entity in ChEBI / substance in an antimicrobial role, with role and formulation separate|
|Cell type / tissue / organ / organ system|Cell Ontology for types, UBERON for anatomical structures at the stated scale|
|Disease / disease mechanism / phenotype|MONDO disease concept / explanatory biological process with an evidence-bearing claim / observable feature in HPO where applicable|
|Biomarker|Observable analyte or feature in a specified measurement context and intended use|
|Microorganism / resistance mechanism|Taxon at the reported rank in NCBI Taxonomy / literature-defined mechanism, with separate evidence for attribution|
|Therapeutic modality / medical technology / biomaterial|Intervention class / device or method with model and version / material class or specified composition|
|Scientific study / clinical trial|Investigation with design and population / investigation prospectively assigning an intervention to evaluate health outcomes. Store zero or more registry-qualified IDs, registration timing and unknown or unregistered status separately. Several reports can describe one study.|
|Regulatory decision / patent|Authority, decision ID, jurisdiction and date / patent publication number, jurisdiction and kind code. Family and grant status are separate fields.|
|Research institution / unmet medical need|Organization with optional ROR ID / scoped population, problem and outcome gap|
|Research question / hypothesis / research project|Answerable question / versioned proposed explanation or prediction / chartered container with owner and objectives|
|Scientific claim|Versioned, attributed proposition with subject, predicate, object, context, source and status|

MeSH terms provide literature indexing facets. PMID, PMCID and DOI identify publication records or objects and can co-refer to one report. None alone identifies the underlying study population. Store name, namespace, accession, release, retrieved date, mapping relation (exact, narrow, broad, related), mapping provenance and adjudicator. Store aliases with language, source and scope. Normalize punctuation for search only. Identical symbols across species, editions or assays require disambiguation.

**Change control.** An exact namespace/accession match creates a candidate link. Different versions, taxon mismatches, obsolete IDs and name-only matches go to a curator. A merge keeps redirects and the original evidence trail. A split creates new IDs, retains the old version, queues each relationship for reassignment and suspends ambiguous edges. Record actor, reason, old and new values. On release updates, diff mappings against the pinned version and quarantine ambiguous replacements. For redistribution rights and release capture see [source policy](10_DATA_SOURCE_AND_INGESTION_STRATEGY.md).

|Predicate|Meaning and restrictions|
|---|---|
|expressed_in / participates_in|Gene product observed in specified context / entity included in a defined process|
|associated_with / contributes_to|Reported association / causal contribution proposed by a cited design and reviewed for causal inference|
|investigated_for / studied_in|Research intent for a use / actual model or population studied|
|measures / detects|Measurement target / detection under a specified assay, threshold and setting|
|targets / inhibits|Intended object of action / observed inhibitory effect under source conditions|
|validated_in|Performance evaluated against a specified reference, population and endpoint with a reviewed validation design|
|supports / contradicts|Evidence bearing on a versioned claim in comparable context. Document the comparison and its limitations.|
|has_limitation / requires_review|Link to a documented limitation / outstanding review task|

Direction is part of each definition. Do not infer inverse causality, transitivity or an indirect scientific conclusion from a traversable path. Immutable claim versions and mandatory edge fields are specified in [the data model](08_KNOWLEDGE_GRAPH_AND_DATA_MODEL.md).
