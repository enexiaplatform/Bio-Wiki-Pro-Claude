# M00 acceptance and independent design review

**Scope.** PASS applies to a design deliverable. The software, scientific validity, clinical performance and deployment require separate evidence. Document numbers refer to the [package index](00_EXECUTIVE_TRANSFORMATION_SUMMARY.md).

| Criterion | Status | Acceptance condition | Evidence or limitation |
|---|---|---|---|
| AC01 | PASS | The new mission is explicit. | 03 mission |
| AC02 | PASS | The old and new product directions are clearly differentiated. | 01 baseline and 03 proposed direction |
| AC03 | PASS | BioBot, BioDefense and BioRestore have distinct research boundaries. | 04 and 13 program boundaries |
| AC04 | PASS | Life Science Atlas remains the shared infrastructure. | 05 ownership and 13 common infrastructure |
| AC05 | PASS | The initial scope fits founder resources. | 17 monthly worksheet |
| AC06 | PASS | Existing repository state is documented. | 01 Git tree and CI evidence below |
| AC07 | PASS | Existing scientific content inventory is verified. | 01 manifest reconciliation |
| AC08 | PASS | Legacy preservation and recovery plans exist. | 02 recovery gates |
| AC09 | PASS | Major reusable assets are identified. | 02 disposition matrix |
| AC10 | PASS | Migration architecture alternatives are compared. | 15 alternatives A/B/C |
| AC11 | PASS | Data architecture has a justified recommendation. | 08 stores and projection |
| AC12 | PARTIAL | Production systems remain unchanged. | 02 baseline, scoped diff below. Live production configuration independently unobserved |
| AC13 | PASS | Biomedical knowledge domains are defined. | 04 six-domain crosswalk |
| AC14 | PASS | Core entity types are defined. | 07 entity dictionary |
| AC15 | PASS | Scientific relationship semantics are documented. | 07 typed predicates and 08 assertion context |
| AC16 | PASS | Scientific provenance requirements are documented. | 09 source version and locator |
| AC17 | PASS | Evidence classifications and review statuses are defined. | 09 classification and transition conditions |
| AC18 | PASS | Negative and conflicting evidence are supported. | 09 conflict governance and 14 opposing synthetic outcomes |
| AC19 | PASS | Scientific uncertainty is explicitly represented. | 09 limitations and 14 comparability check |
| AC20 | PASS | Clinical, privacy and biosafety boundaries are established. | 16 data and use boundaries |
| AC21 | PARTIAL | External sources and licensing requirements are assessed. | 10 provider assessment. Current terms, permissions and quotas require verification before ingestion |
| AC22 | PASS | Five primary modules are defined. | 05 ownership and handoffs |
| AC23 | PASS | Research workflows are mapped end-to-end. | 12 question-to-export lifecycle |
| AC24 | PASS | Information architecture and wireframes exist. | 06 wireframes and failure states |
| AC25 | PASS | R001 can be represented by the proposed architecture. | 14 R001 trace and withdrawal walkthrough |
| AC26 | PASS | MVP scope and exclusions are explicit. | 05 module scope and 18 milestone exclusions |
| AC27 | PASS | Future clinical capabilities are separated from the initial research platform. | 16 future clinical governance |
| AC28 | PASS | Roadmap M01–M06 is dependency-driven. | 18 predecessor and exit gates |
| AC29 | PASS | Every milestone has acceptance criteria. | 18 milestone-specific checks |
| AC30 | PASS | Material decisions are recorded. | 19 decision register |
| AC31 | PASS | Operating-cost assumptions are transparent. | 17 worked example |
| AC32 | PASS | Independent self-audit findings are resolved or explicitly open. | independent findings below |
| AC33 | PASS | All required M00 documents are present. | 00 document index plus filename check |
| AC34 | PASS | Unsupported claims and unknowns are labeled. | 14 synthetic fixture labels and 09 source policy |
| AC35 | PASS | No unauthorized production or infrastructure changes occurred. | Git scope check plus task action record below |

**Totals** 35 criteria, 33 PASS, 2 PARTIAL, 0 FAIL, 0 NOT VERIFIED, 0 EXTERNAL GATE. Separate external gates are founder design freeze, source-specific rights clearance and qualified scientific review. The evidence for AC12 covers this branch only. The residual AC21 issue concerns current provider-specific permission to reuse material. Neither issue authorizes a production change or ingestion.

## Independent challenge and disposition

A separate reviewer assessed the package against the supplied brief. The review checked source-tree counts, data definitions and R001 consistency. It did not provide clinical peer review.

| Challenge | Disposition |
|---|---|
| The deliverable count could be mistaken for a study count. | 01 reconciles 349 tracked files to collection and media types and separately checks the 230-record manifest. |
| Registration could be mistaken for the defining property of a clinical trial. | 07 distinguishes study design from registry identity and registration status. |
| A patient outcome and a laboratory surrogate could appear to contradict each other. | 14 contains a same-endpoint disagreement. 12 explicitly labels the separate endpoint-mismatch rehearsal as counterfactual. |
| A source disappearing might silently preserve an obsolete conclusion. | 08, 09 and 14 require downstream reassessment and versioned exports. |
| A second graph database would add a recovery and integrity burden. | 08 and D07 retain one relational record of authority pending measured need. |
| Legacy safety and costs cannot be established from code alone. | 02 lists recovery prerequisites. 17 distinguishes founder labor, expert time and cash charges. Live restore testing, rights clearance and qualified review remain open. |

## Verification record

- `git status --short --branch`, `git rev-parse HEAD` and `git ls-remote origin refs/heads/main` established a clean initial branch and a matching main at e76bdf79865fcea4057ef1505cdcc046d5542a42.
- `gh run list --commit e76bdf79865fcea4057ef1505cdcc046d5542a42 --limit 3 --json status,conclusion,url,workflowName` returned completed/success for baseline CI. Run ID 36388157378.
- `node script/validate-operational-safety.ts` passed across 489 application files. Local application builds, Vitest and Playwright were outside this documentation-only check. No migrations, deployments, production queries or paid-service activations were performed.
- A local Python assertion check compared all requested filenames to the brief, resolved all 51 relative Markdown file links and checked the complete ordered set of 35 AC rows. An independent reviewer also verified filenames, rows and link targets.
- `node script/validate-brand.ts` initially flagged two mentions of the historical repository slug. Replaced them with the product name and the baseline CI run ID, then reran the check. `git diff --cached --check` checks the staged documents for whitespace errors.
