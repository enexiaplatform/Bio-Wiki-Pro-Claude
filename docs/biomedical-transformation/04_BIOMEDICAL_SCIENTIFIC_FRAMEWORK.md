# Biomedical scientific framework

**Founder requirement.** Understand life, investigate earlier detection, and study protection and restoration of function. These are research objectives. M00 grants no authority to enroll patients, issue alerts or test an intervention.

**Proposed library.** Each card has a primary domain, optional secondary domains, canonical ID, short definition with source, curator, history and related questions. The domains answer different questions about the same entity. Use one kidney entity across L03, L04 and L06.

|Domain|Question a curator answers|R001 entry point|
|---|---|---|
|L01 Molecular biology|Which genes, proteins, metabolites and pathways are being discussed? Preserve species and assay context.|Candidate marker identity|
|L02 Cellular biology|Which cell type, state, signaling process or immune interaction is described?|Cellular response in a reported model|
|L03 Tissue and organ biology|Which structure, barrier or physiological function is the subject?|Kidney structure and function|
|L04 Pathobiology|What phenotype, injury or disease mechanism is hypothesized or observed?|Acute kidney injury in critical illness|
|L05 Biomedical engineering|What device, material, measurement principle or support technology was evaluated?|Research measurement technology|
|L06 Translational medicine|In what population, setting and development stage was the proposition evaluated? What use, access or cost questions remain?|Transferability of a measurement to ICU research|

**Scope by program.** BioBot curates measurement validity, feasibility, missed detections and false alarms. Its boundary includes no live monitoring or alerts. BioDefense examines published evidence on infection prevention, stewardship and burden with qualified reviewers. It excludes operational pathogen work. BioRestore maps organ protection, temporary support, repair and functional recovery as separate outcomes. An improvement in a surrogate is insufficient to infer regeneration. All three programs share the Library and Evidence records. A program tag grants neither scientific endorsement nor additional access.

**Editorial entry rule.** Begin with terms necessary for one R001 research question. Admit a new term when a curator can state the distinction it adds, link its definition to a source, and identify a concrete consuming record. Record ambiguous mappings for resolution in [the ontology](07_BIOMEDICAL_ONTOLOGY.md). For technology, store commercial availability separately from regulatory indication and study stage (concept, preclinical, human feasibility or validated for a specified use). A curator must supply evidence for each dimension.

**External gate.** A critical-care specialist should review the R001 population and endpoints, and a methods reviewer should review the evidence search and applicability criteria. Until then the categories organize reading and carry no claim of clinical benefit.
