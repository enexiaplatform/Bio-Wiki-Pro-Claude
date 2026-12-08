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

## M00.1 audit remediation

**Documentation acceptance.** The original 35 rows remain the design assessment (33 PASS and 2 PARTIAL). AC12's limit on independent production observation and AC21's item-level rights limitation still apply. Software acceptance is open.

| CI evidence | Observed outcome |
|---|---|
| Original PR head `379ec0e37eec96eefcdb72c0e288625e072fb4bc`, Actions run 47986276701 | Install dependencies succeeded. On the floating Ubuntu runner Chromium installation failed. The independent audit identified unsupported ubuntu26.04-x64. All six subsequent quality steps were skipped. |
| Runner-only commit `fe3e5b45c0b76a3596393b9b7daa542417e24527`, Actions run 48027564095, job 147343962529 | Ubuntu 24.04 installed Chromium. Validate, unit/integration tests, production build and generated-file verification passed. Production dependency audit failed. Critical browser journeys were skipped. Overall failure. |
| Local reproduction with the same lockfile | npm audit --omit=dev --audit-level=high returned findings across 15 production packages (7 moderate, 6 high, 2 critical). Affected packages include body-parser, brace-expansion, cross-spawn, proxy-addr, source-map-js, ws, zod and zod-validation-error. npm proposes major-version changes for the latter two. Advisories are time-sensitive. Dependency compatibility and lockfile changes require a separately scoped application security patch with full regression testing. |

Playwright's documentation for the locked 1.60.0 release lists Debian 12/13 and Ubuntu 22.04/24.04 for x86-64 or arm64. Pinning the hosted runner changes one line, retains Node and Playwright versions and preserves the failure threshold and all CI steps. [Official versioned requirements](https://github.com/microsoft/playwright/blob/v1.60.0/docs/src/intro-js.md#system-requirements)

| Gate | Required evidence | Current disposition |
|---|---|---|
| A · M00 design freeze | Founder accepts architecture, caveats and bounded scope. For the requested remediation completion label, full CI must pass. | Design evidence available. CI is red and D01 remains open. |
| B · isolated local M01 | Explicit D01 approval, reproducible non-patient fixtures and isolated scope. D10 for condition-specific curation. | Blocked on approval. External scientific review and production readiness may follow for a strictly local foundation. |
| C · external ingestion | Per-record and per-field reuse terms, source version, attribution, approved access and correction policy. | AC21 remains partial. Exclude uncleared fields or records. |
| D · public release | Passing full CI, independent scientific review of published claims, rights, security and deployment review, legacy regression and rollback evidence. | Outstanding. AC12 covers the Git scope only. |
| E · clinical use | Separate authorized program, clinical validation, qualified accountability, privacy, regulatory and patient-safety review for the intended use. | Outside the approved research design. |

**Consistency review across the 21-document package.** Reviewed 00–03 for authority and preservation, 04–06 for domains and navigation, 07–10 for identifiers, source governance and contradictions, 11–14 for AI, R001 and clinical interpretation, and 15–20 for isolation, economics, delivery gates and audit evidence. Reconciled the earlier urinary-catheter assumption by adding D10. Document 14 separates real references from synthetic outcomes and does not infer antibiotic reductions or efficacy. Bibliographic author/title/DOI pairs were cross-checked against independent public bibliographies. Direct publisher and CDC access was restricted. Current guideline editions, scientific interpretation and rights still require verification. A separate M00.1 reviewer inspected the 21-document package and the complete delta at 6c047991fed2a1696e58ba7fbaf75193542bcccf. The review confirmed the single-line runner change, six design documents, conditional D10, bounded M01 and separate acceptance gates. Scientific specialist sign-off remains outstanding. Actions run 48028071510 belongs to that documentation commit, separately from the runner-only test above. For subsequent documentation commits, use the PR head SHA to select the applicable run.

**Change boundary.** The remedy changes the CI runner and design documents. The scoped Git diff contains no runtime code, dependency manifests, legacy deletions, datasets or patient records. No migration, production deployment or paid-service activation was requested or performed by this task. Hosting preview checks on a draft PR do not establish the state of production. Founder approval is pending.
