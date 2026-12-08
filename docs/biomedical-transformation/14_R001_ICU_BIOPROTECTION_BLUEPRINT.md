# R001 · ICU BioProtection

**D10 · proposed scope, pending founder decision.** Retain device-associated infection in adult intensive care as the parent question. Compare urinary and central venous catheters separately. The clinical burden in any particular ICU depends on device use, case mix, ascertainment and surveillance period. Compare within-device rates per 1,000 corresponding device-days, with device utilization and uncertainty. The sources below do not support a universal ranking of ICU burden.

| Decision dimension | CAUTI · urinary catheter | CLABSI · central line |
|---|---|---|
| ICU relevance and surveillance | Device exposure and urinary symptoms matter. A positive urine culture alone does not establish symptomatic infection. | Bloodstream events during central-line exposure warrant investigation. A surveillance association does not establish that the line caused bacteremia. |
| Standards and residual need | CDC guidance addresses indication, duration and maintenance. Separating unnecessary antibiotic use from true symptomatic events remains a useful evidence question. | CDC guidance covers central-line prevention and maintenance. A unit's surveillance trend alone cannot isolate a component's incremental benefit. |
| Available studies and technology | Pickard et al. compared antimicrobial and standard short-term catheters. The population spans hospital settings. Extract ICU applicability explicitly. | Pronovost et al. studied a multifaceted intervention in Michigan ICUs. Its observational design and historical setting limit attribution to individual components or devices. |
| Outcomes patients experience | Record symptomatic infection, discomfort, antibiotic exposure and adverse events separately. A surface or culture endpoint cannot establish benefit to patients. | Separate bloodstream infection, line removal, antibiotic exposure, length of stay and mortality. Confounding by severity is important. |
| Antibiotic-sparing potential | The Pickard trial's symptomatic UTI treated with antibiotics gives the curator a concrete endpoint. Prescribing practice affects ascertainment. | Reduced antibiotic exposure is a hypothesis. Require reported treatment days or prescribing data before drawing that conclusion. |
| Biocompatibility and access | Compare evidence on coated versus standard devices, discomfort and safety. Extract acquisition cost and availability by setting. | Compare evidence about dressings, materials and coatings separately from bundle effects. Capture tolerance, replacement burden and staff time. |
| Research programs | BioDefense owns prevention. BioBot could examine measurement validity. BioRestore requires a separately sourced functional outcome. | BioDefense owns prevention. BioBot could examine detection evidence. BioRestore could examine recovery where a study actually reports it. |
| Feasibility and external expertise | A narrow comparison of one device class and one symptom-based outcome is feasible for desk curation. Seek ICU nursing, stewardship and urology or infection prevention expertise. | Public guidance and ICU studies are accessible starting points. Vascular access, critical care, epidemiology and attribution expertise are particularly important. |

**Recommendation.** Start with CAUTI for the bounded desk pilot because a published device comparison connects material choice to a patient-relevant endpoint and exposes a concrete generalizability problem. CLABSI has stronger direct ICU precedent in the cited study and is a credible alternative if the founder prioritizes ICU implementation systems or secures vascular-access expertise. Local costs, current incidence and comparative antibiotic savings are unknown. D10 can select either project or defer the clinical scope while the local foundation uses neutral fixtures.

**Candidate question for D10.** In adult ICU patients, what published comparative evidence links short-term urinary catheter materials to symptomatic infection treated with antibiotics, and how well do the studied populations represent intensive care? Keep studies without an identifiable ICU subgroup as indirect evidence.

**Source trail.** NHSN surveillance definitions support standardized reporting. Clinical diagnosis requires individual clinical assessment. Extract the manual year, inclusion window, denominator and outcome definition for each study. Never retrospectively equate historical study definitions with current NHSN definitions. [CDC NHSN urinary tract infection protocol](https://www.cdc.gov/nhsn/pdfs/pscmanual/7psccauticurrent.pdf) · [CDC NHSN bloodstream infection protocol](https://www.cdc.gov/nhsn/pdfs/pscmanual/4psc_clabscurrent.pdf)

- CDC prevention guidance for urinary and intravascular catheters provides the standards baseline. Record the applicable edition before interpreting compliance. [CAUTI guidance](https://www.cdc.gov/infection-control/hcp/cauti/index.html) · [Intravascular catheter guidance](https://www.cdc.gov/infection-control/hcp/intravascular-catheter-related-infection/index.html)
- Pickard et al., *Antimicrobial catheters for reduction of symptomatic urinary tract infection in adults requiring short-term catheterisation in hospital*, Lancet, 2012. Multicentre randomized trial. [DOI](https://doi.org/10.1016/S0140-6736(12)61380-4)
- Pronovost et al., *An intervention to decrease catheter-related bloodstream infections in the ICU*, NEJM, 2006. Multicentre collaborative cohort. [DOI](https://doi.org/10.1056/NEJMoa061115)

These citations are discovery references. Live retrieval of publisher metadata and NHSN material was restricted during remediation. Reconcile bibliographic metadata, applicable editions, permissions and exact definitions before extracting claims.

### Conceptual walkthrough

Every record below is synthetic, including the source versions, study designs and directions of effect. The IDs resolve only within this example. These rows demonstrate representation and carry no scientific weight.

| Local ID | Record and link | Interpretation or next decision |
|---|---|---|
| RISK-1 / MECH-1 | Device-associated infection risk linked to a candidate surface-adhesion mechanism | Mechanism is a subject for review. Keep the patient endpoint separate from material behavior. |
| TECH-1 | Candidate protective surface linked to MECH-1 through a proposed mechanism | Capture device category, comparator and safety questions. Performance unknown. |
| SRC-A.v1 / STUDY-A | Synthetic report A, results table 1. Fictional comparative material study. | Source type, version, rights label “synthetic fixture” and result locator are mandatory. |
| CLAIM-A | STUDY-A reports lower adhesion for TECH-1 than comparator in context X | Evidence A supports a context-limited surrogate claim. No patient outcome assessed. |
| SRC-B.v1 / STUDY-B / CLAIM-B | Synthetic report B, results table 2. Fictional independent study using the same comparator and endpoint in nominal context X reports higher adhesion. | Preserve the opposite-direction claim and link both to a disagreement record. Record measurement uncertainty and examine comparability before resolving. |
| Q-1 / H-1 | Could differences in how studies define the endpoint account for disagreement? Hypothesis H-1 proposes endpoint-definition differences as one explanation. | If definitions and measurement windows match, that explanation loses support. Independent study design or sampling bias remain alternatives. |
| REVIEW-1 | Proposed infection-prevention clinician and evidence methodologist inspect device type, definitions, denominators, setting, harms, independence and competing explanations. | State pending, reviewer unassigned. Require a rationale and conflict disclosure for any disposition. |
| MS-1 / OUT-1 | Milestone is a reviewed evidence table plus a gap register and preliminary blueprint. | Pass the design gate only if the conflict remains visible in exported output and both statements trace to their source versions. |

**Walkthrough result.** A reviewer following OUT-1 to CLAIM-B reaches SRC-B.v1 table 2. Removing the locator makes CLAIM-B ineligible for reviewed publication. Withdrawing report A would invalidate its evidence link and flag H-1 and OUT-1 for reassessment. Changing B to a clinical infection endpoint would change the disagreement to an endpoint mismatch. No schema execution, clinical effect or expert endorsement was demonstrated.

### Proposed evidence dossier

1. Map unmet needs, clinical context, surveillance definitions and guideline versions. Record unresolved questions about applicability to ICU settings.
2. Search bibliographic records using the device, setting, prevention and outcome concepts. Preserve the query, retrieval date, screening reasons, duplicate reports and rights. Extract only permitted fields. Include null, adverse and inconclusive findings.
3. Build an evidence table with study design, population, comparator, device, endpoint, follow-up, estimate, uncertainty, bias, harms, source locator and reviewer. Group published technologies into prevention practice, materials and surfaces, sensing, microbiology surveillance and investigational biological approaches. Keep acquisition cost and implementation evidence visible.
4. Generate a literature summary, knowledge map, technology landscape, contradictory evidence register, gap register, candidate hypotheses and preliminary feasibility assessment. Missing patient-centered outcomes and missing cost evidence remain open gaps.
5. Request review from infection prevention, nursing or device specialists and a research methodologist. Record expertise, conflicts, limitations, partnership needs and scope of sign-off. Deliver an annotated blueprint for founder review. No reviewer or partner is currently confirmed.

**Stop conditions.** Narrow or park a question when rights preclude extraction, relevant comparisons cannot be identified or appropriate expertise is unavailable. Patient records, clinical actions, experimental methods and device deployment are outside the desk project.
