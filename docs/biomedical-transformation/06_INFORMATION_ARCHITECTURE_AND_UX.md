# Research navigation and interaction design

**Repository finding.** The existing React application uses routed pages, a command palette and shared UI components. Retain typography, focus behavior and reusable controls after testing them in the research context. The manufacturing navigation and paid conversion flows have separate ownership. [Routes](../../client/src/App.tsx) · [Search entry](../../client/src/components/CommandPalette.tsx) · [Component primitives](../../client/src/components/ui)

**Proposed sitemap** (logical views, pending implementation).

~~~text
Atlas           Domains → entity → linked observations / gaps
Evidence        Source index → study → finding → claim review history
Intelligence    Landscape → comparison → opportunity / unresolved barrier
Research Studio Projects → question → hypothesis → review → blueprint
Innovation      Programs → project portfolio → milestone → research output
Shared          Search · profile · settings
~~~

**Primary journey.** A founder opens R001, follows a catheter-related mechanism to its evidence matrix, filters by population and study setting, and saves a question about the relevance of an endpoint. A reviewer opens the linked study at the cited passage, records a disagreement, and returns the question to Studio. The founder exports the revision, including dissent, for a prospective partner. The recipient can trace the same study revision from the export. [Workflow rules](12_RESEARCH_STUDIO_AND_WORKFLOWS.md)

**Low-fidelity views.** Labels below are illustrative data. Persistent context shows which project, entity and revision the reader is viewing.

~~~text
Atlas / L05 / Device surface                     [Search]
Definition · aliases · external identifiers       [Sources]
Linked domains L03 | L04                          Revision
Relationships   predicate | target | setting | evidence
[Table] [Graph]     1 chosen edge → linked claim → source
~~~

~~~text
Evidence / R001 / Compare studies     [Population] [Setting]
Study  | design | population | endpoint | finding | limitation
A      | model  | …          | proxy    | …       | …    [Source]
B      | cohort | …          | clinical | …       | …    [Source]
Selected source   persistent ID · version · locator · license
                  correction state · reviewer/date · open original
~~~

~~~text
Research Studio / R001 / Blueprint revision
Question        Scope and exclusions             [Edit draft]
Hypothesis      Supporting | opposing | indirect | gaps
Feasibility     Required expertise · safety review · missing inputs
Review          Requested role · conflict declaration · disposition
Output          Dated blueprint                   [Export draft]
~~~

**Visualization selection.** Use an organ/domain list for orientation, a pathway diagram for direction and an evidence table for comparisons. Every graph edge exposes a text equivalent and its source claim. Show study dates on a timeline only when date type is known. Use milestones with dated decisions for maturity and portfolio views. Render unavailable costs as unknown. Omit aggregate progress scores.

| State | Reader sees | Recovery |
|---|---|---|
| Loading | Named section and polite status; previous query still visible | Retain focus and allow cancellation |
| Empty catalog or filter | Distinguish no indexed records from zero results for selected filters | Clear filters or record a search gap |
| Source unavailable or restricted | Identifier, checked date and rights status | Open permitted metadata or request rights review |
| Network failure | Last loaded timestamp and affected record | Retry that record while preserving the draft |
| Evidence disputed or superseded | Text status alongside the claim | Compare versions, inspect dissent and follow correction |
| Permission denied | Generic access message | Return to permitted project list without exposing private titles |

**Accessibility and responsive checks.** On desktop keep the matrix and provenance drawer side by side. On a narrow screen stack the selected record and source detail, with a return control that restores focus and filters. Expose headings, row headers, keyboard navigation and visible focus. Announce changed result counts, label icons, honor reduced motion and provide text for every color-coded status. Test at 200% zoom and narrow width with keyboard-only navigation. Verify that a screen-reader user can reach a cited passage and return to the originating claim. These are proposed acceptance checks.
