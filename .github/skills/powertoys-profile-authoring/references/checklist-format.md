# Module checklist format contract

Use this format for every new or revised module checklist. It follows the Workspaces
structure: **Legend -> brief Fixtures & conventions -> cases grouped by function**.
This contract is self-contained; do not retrieve an excluded profile or another worktree's
engine merely to copy its presentation.

## 1. Keep the document roles separate

| Material | What belongs here |
|---|---|
| Markdown checklist | What to prepare, what the user does, and what must be observed; stable scenario IDs, inline assertions and matrix conditions |
| Module profile | How to drive controls, use helpers, establish ownership, observe safely and restore exact state |
| Author/run input records | Source wording/references/hashes, PR analysis, inclusion evidence, review decisions and historical comparisons |

Source analysis is still required. Retain it in the existing Author/input records, not as
another narrative the executing agent must work through before reaching the cases. A short per-case
source reference is acceptable when useful; it is not a second test or a required history dump.

Do **not** generate checklist sections named or serving the purpose of:

- `Provenance and applicability`
- `Original baseline (unaltered wording)`
- `PR disposition map`
- `Coverage accounting`

Do not create a source appendix solely to relocate those sections. Preserve the unchanged
external source and its identity through the existing input-record mechanism. Actual
version/locale/elevation conditions remain beside the affected cases; removing the history
section must not remove an execution prerequisite.

## 2. Headings and readable cases

Write to the selected engine's checklist location, normally
`.github\skills\powertoys-verification\references\release-checklist\<module>.md`.

Use an identifying H1, `## Legend`, a short `## Fixtures & conventions`, then
`## <Module> (<N> items)` with H3 functional categories. Choose categories meaningful to
the module, such as Settings and entry points, Profiles, PATH, Input validation and limits,
or Appearance and localization. Exclude Command Palette integration from module-only
checklists and profiles. Retain any excluded source claims in the Author record.

Do not use `Canonical execution inventory`, `Draft validation matrices`, or
`Entry points and conditional coverage` as the organizing headings. They are authoring
abstractions, not three execution stages. Group the underlying cases by user-visible function.
Functional order is a reading aid, not permission to ignore each case's starting state.

Each checkbox should read as a concise user flow with explicit outcomes:

```markdown
# Example - PowerToys release checklist

## Legend

- `[ADMIN: NO]` - standard-user coverage, subject to the stated fixtures.
- `[ADMIN: YES]` - requires authorized elevation.
- `[ID: ...]` - stable case identifier used by the report.

## Fixtures & conventions

- Use disposable, collision-checked data and preserve the original affected state.
- Restore and verify that state afterward; do not close pre-existing user windows.
- See the module profile for interaction and cleanup details.

## Example (2 items)

### User variables

- [ ] **Edit and remove a user variable** [ID: EX-USER] [ADMIN: NO]
  Create a disposable variable with value `one`. Edit it to `two`, then delete it.
  - **EX-USER.edit**: The UI and user store show one entry with value `two`.
  - **EX-USER.delete**: The entry is absent from both surfaces, not merely empty.

### Elevated view

- [ ] **Open the system view** [ID: EX-SYSTEM] [ADMIN: YES]
  Open the elevated system view and confirm the system variable list is readable.
```

Use exactly `[ADMIN: NO]` or `[ADMIN: YES]` after the stable ID. Split mixed flows into
independently runnable cases, each with its own starting state. A standard-user session
records admin-only cases as `SKIPPED` (`SKIP-ADMIN`) and continues eligible work.
Hardware, locale and observer prerequisites belong in the affected prose, not the admin tag.
The optional `[CLARITY: ...]` field defaults to `CLEAR`; use only values supported by the loader.

## 3. Summarize safety, do not duplicate the profile

Keep only the module's critical preparation conventions in the checklist: owned test data,
affected original state to preserve, required observation surfaces, privacy boundaries and
restoration obligations. Link the profile for the mechanics.

Do not copy helper API catalogs, snapshot code, complete file inventories, recovery recipes
or recorder instructions into this section. Conversely, do not remove safety requirements
merely to shorten the document. For a profile-absent R0, reference the available shared
guidance and provide the actual executable fixture plan in the run inputs;
do not link to a nonexistent mature profile.

## 4. Define assertions inline

The Markdown checklist is the only maintained inventory. Start each checkbox at column
one. For separate outcomes use exactly two spaces before `- **<id>**: <expectation>`.
Keep IDs unique across the checklist. If any named children exist, **only those children**
become assertions; do not leave a separate required outcome only in the introductory prose.
Without children the loader uses the entire case body as `<scenario-id>.behavior`
(`EX-SYSTEM.behavior` above). Preserve existing child IDs even for single-assertion cases.

Use `Import-PtAssertionInventory -ChecklistPath $checklistPath` from the pinned engine's
`scripts\pt-verification-report.ps1`. Pass the returned `Items` unchanged to the run
template. It snapshots the Markdown source; the loader computes `SourceSha256`.
Do not generate a companion JSON inventory, duplicate the parser or edit sealed archives.

For a new module, add its key/slug to the Scenario A lookup in `templates\verification-run.ps1`.
Update `references\release-checklist\index.md` from the imported scenario/assertion counts
and the module catalog when the profile exists. Keep former ID mappings for approved
splits/merges in the Author record, not in the checklist.

For parameterized validation, keep one compact input/expectation table near its functional
cases. Define fields/surfaces, boundary pairs and exceptions explicitly. A child may aggregate
data rows only when every specified row is still observed; a representative sample cannot
replace a required matrix. Keep ordinary/elevated scopes and different initial-state
semantics independently reportable rather than allowing an unavailable variant to obscure
completed ordinary coverage.

## 5. Author review gate

Before the input checkpoint and after each checklist revision, confirm:

- The reader reaches functional cases after a short legend and critical fixture summary.
- The prohibited history/audit sections are absent, with no replacement source appendix.
- Every checkbox states action and expected behavior, with its actual prerequisites nearby.
- Detailed operating/restoration instructions are linked rather than duplicated.
- Import the actual file. Compare case IDs, admin tags, child IDs, membership and expectations
  with the prior import or source mapping. A changed count alone cannot establish coverage.
- Shared matrix rows remain concrete; no duplicate coverage or hidden optional assertions.
- Header and index counts match the import, the template resolves the module and links
  resolve in the candidate worktree. Formatting alone does not advance a live-validation claim.

Retain the review result with existing Author round records. This is an automatic Author
check, not an additional human approval gate or proof that the cases are executable.
