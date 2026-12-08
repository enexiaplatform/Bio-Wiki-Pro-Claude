# Research Studio and blueprint lifecycle

**Proposed design for M05.** The project owner decides which question to investigate. A curator records the search and extractions. A subject expert evaluates the scientific interpretation within a declared scope. One person may hold the first two roles. Self-review and independent external review require distinct labels and attribution.

| Step | Required input and action | Output and decision rule |
|---|---|---|
| 1. Scope | Create project ID, program, research question, population/setting, outcome, intended use and exclusions. | Question revision. Ambiguous endpoints return to the owner. |
| 2. Search | Log source collections, query, dates, inclusion/exclusion criteria and screening reasons. | Reproducible search record. An empty search creates a gap with its scope. |
| 3. Extract | Attach study, locator, evidence version, design, context, outcome definition, limitations and rights. | Evidence table linking each observation to its source. Unverified rows remain draft. |
| 4. Synthesize | Group findings by comparable population, exposure and endpoint. Separate disagreement from differences in study scope. | Claim map with supporting, opposing, negative, indirect and unresolved findings. |
| 5. Form hypothesis | State the candidate explanation, competing explanation and observation that would undermine it. | Hypothesis revision linked to question, sources and assumptions. No experimental procedure is required. |
| 6. Check feasibility | Record expertise, availability of public data, resource assumptions, safety concerns, potential bias and missing partners. | Decision to narrow, seek expert advice, defer or stop. |
| 7. Request review | Identify reviewer role, declare conflicts, freeze version and record the review question. | Dated disposition with rationale. Record abstention, requested changes and dissent. |
| 8. Export and track | Assemble exact versions, attribution, rights, uncertainty, missing data and decision history. | Portable research blueprint and milestone reference for Innovation. |

**State transitions.** Draft → review requested → changes requested or reviewed. A reviewer can decline or abstain, leaving the request open for reassignment. A reviewed version is immutable. New findings create a successor and mark impacted decisions for reassessment. Withdrawal retains the historical record, reason and date subject to rights restrictions. Draft exports carry the review state on every version.

**R001 counterfactual rehearsal, synthetic.** This is the endpoint-change scenario in document 14. A desk researcher asks whether device-surface studies address the clinical endpoint relevant to ICU catheters. A laboratory proxy and a patient-level endpoint occupy separate evidence rows. A mismatch generates a comparability question. The owner records the possibility that study setting explains disagreement, requests a clinical epidemiologist’s assessment and leaves applicability open. The exported blueprint lists the gap and pending reviewer. A partner can reject the hypothesis without losing the source trail. [R001 example](14_R001_ICU_BIOPROTECTION_BLUEPRINT.md)

**Minimum export.** Include project and blueprint revision, program, author, as-of date, research question, evidence/search scope, study table with permitted locators, synthesis, candidate hypothesis, contrary evidence, risks, cost assumptions, review events, partner needs and next milestone. A Markdown summary plus machine-readable references supports offline inspection. Restrict private notes and copyrighted text according to access and redistribution rights.

**Acceptance rehearsal.** From an exported claim, follow the cited study revision to its locator. Reopen a reviewed project after a source correction and verify the older export identifies its original evidence version. Confirm a second export shows the reassessment state. A missing external reviewer must remain visible in the portfolio and blueprint. Scientific suitability requires qualified review.
