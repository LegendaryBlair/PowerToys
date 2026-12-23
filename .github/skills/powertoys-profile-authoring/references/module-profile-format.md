# Module profile format contract

This is the normative output format for `powertoys-profile-authoring`, including refinements.
Read it before drafting a profile and before reviewing every candidate. An older verification
README or example profile must not override this contract.

Workspaces, Shortcut Guide and Color Picker illustrate the operating sections below.
Reuse their structure, not their module-specific controls,
helpers, recorded verdicts or machine paths. Use only materials allowed by the current
authoring/comparison scope; do not retrieve an excluded profile to fill gaps.

Record this contract's path/hash with the Author's input record. Format compliance is an
Author review gate, not proof of executable readiness, completed verification or product
correctness. It must not become a prerequisite for the authorized profile-absent R0 discovery.
Review for duplication, not a byte or line quota. State each module-specific fact once.
Link shared setup, recorder, input and recovery mechanics rather than copying them.

## 1. File, headings and order

Write one Markdown file in the selected verification engine's module directory:
`.github\skills\powertoys-verification\references\modules\<module>.md`.
Use an identifying H1 such as `# <Module> - module verification profile`.
Keep module-specific flows under descriptive headings in this file. Link to their anchors
from the engine and checklist. Do not create a module subfolder, screenshot gallery or
separate entry-point, fixture and flow notes by default.

Use these eight H2 sections in order for a new profile. The first two are always first and second.

| Position | H2 heading | Presence rule |
|---|---|---|
| 1 | `Module facts` | Required |
| 2 | `Entry paths` | Required; immediately after Module facts |
| 3 | `UI state-transition map` | Map modes, pages, popups and lifecycle transitions that affect actions |
| 4 | `Control locator and interaction index` | Required |
| 5 | `How to observe the results` | Required; describe evidence and limits separately from actions |
| 6 | `Troubleshooting` | Required |
| 7 | `Fixtures and restoration` | Cover touched resources, independent cleanup and final comparisons |
| 8 | `References` | Cite useful sources and shared guidance last |

Omit a state map, restoration section or references only when genuinely inapplicable.
Explain the omission in the Author review record, not with an empty table or `None` section.
If required knowledge is missing, retain it as discovery-stage/Author work rather than
inventing rows or treating the missing section as an optional omission.

Use the exact core heading spellings above. Do not substitute `Activation selection`,
`Entry-paths (try in order)`, `Recipes`, `BLOCKED traps` or `Fixtures & restoration`.
Fold general prerequisites into facts or entry paths and detailed safety requirements into
fixtures. Keep observation rules under the dedicated results heading, not under controls.

Module facts may use a compact key/value table or labeled facts, as the aligned examples do.

## 2. Module facts

Keep bootstrap identity and applicability here: module key/display name, source location,
configuration/data locations, executable/UI identity, relevant UI stack, entry events and
shortcut discovery, plus module-specific lifecycle facts when needed.

- Distinguish a default shortcut from the user's current configured binding.
- State how to rediscover runtime identities; do not freeze a run's HWND, PID, selector slug
  or user-specific absolute path into reusable instructions. Resolve installed binaries
  relative to the verified current-session Runner where applicable, not a presumed install root.
- Describe applicable behavior/build differences only when they change how to operate.
  Keep execution history and actual tested artifact identities in the archive/Author record.
  Never invent or advance a verification stamp because documentation was reformatted or
  source was inspected; a retained historical stamp is not proof for the current target.
- Omit inapplicable fields. Do not invent a DSC resource, event, path or helper to complete
  a uniform-looking metadata table.

## 3. Entry paths

Explain how to enter the module or relevant configuration surface, when each route applies,
and the destination/state-map reference. Use named subsections or an intent-to-entry table;
the aligned profiles do not prescribe one entry-table schema.

- Choose by the assertion, not a global fastest-first fallback order. Rank alternatives by
  reliability only when they exercise the same required behavior.
- Separate downstream activation, physical binding, held-key behavior, Settings navigation
  and external integration. A convenient event cannot replace a binding/entry-point claim.
- Retain essential safety/readiness prerequisites before the first action, with links to
  the detailed ownership, observation and restoration rules.
- Link detailed recorder/control mechanics to the interaction index. Put snapshot/rollback
  detail in Fixtures and restoration, not in the entry section.
- Put module-specific fixture-reuse/lifecycle scheduling suggestions in `Execution notes`;
  do not turn an entry list into a mandatory whole-suite execution order.

## 4. UI state-transition map

Use exactly these four columns, in this order:

```markdown
| Current state | Trigger / condition | Next state | State landmarks |
|---|---|---|---|
| <named state> | <event/control; applicable guard> | <one named destination> | <structural window/control/lifecycle cues> |
```

- Group rows by current state and use consistent state names. Define boundary/summary states,
  such as `Any enabled state`, and explain independent windows that can coexist.
- One row has one destination. Split conditional destinations; do not put "A or B" or
  "A then B" in Next state. Retain meaningful self-transitions.
- Put relevant mode, origin, query, selection and completion conditions beside the trigger.
  Keep Save/Cancel and Cancel/Dismiss distinct when their semantics differ, even if they
  return to the same surface.
- Distinguish hidden/resident from disabled/exited, and a draft from a committed/closed surface
  where that distinction changes available actions. Do not create a separate state for
  every data value or copy the entire interaction index into this table.
- Landmarks identify a surface: controls, windows, visibility or lifecycle. They are not
  clipboard/file answers, exact layout outcomes, business-row counts or timing acceptance
  criteria. Do not use the expected business result as observation readiness.
- The map is a route index, not a fixed test sequence. Observe arrival before continuing;
  successful input or a fixed sleep does not prove the destination.

Corroborate branching behavior with source symbols and/or trustworthy live observations.
Keep source-based understanding distinct from live verification; do not claim a rendered
state was observed just because an event handler appears to produce it.

## 5. Control locator and interaction index

Group by actual UI surface, such as the Settings page, editor, flyout or modal dialog.
State the shared window/page scope and prerequisites once above each table. Use exactly
these three columns, in this order:

```markdown
**<Surface>.** <Window/page identity and shared prerequisites.>

| Control (English label / purpose) | Scoped UIA locator | Interaction / commit behavior |
|---|---|---|
| <label or purpose> | <owner> > <control type, ID or localized name> | <supported action, prerequisites, commit or cancel> |
```

- **Control:** use an English label as a reading aid, not a hardcoded selector. Group
  related controls with the same scope and behavior. Split rows only when the distinction
  affects locating, operating or committing. Do not create one row per assertion or value.
- **Locator:** identify the parent row, group or popup and the observed `ControlType`,
  `AutomationId` or accessible `Name`. Require one unique match. XAML `x:Uid` keys and
  persisted values are not AutomationIds. Describe how to discover localized or changing
  labels and re-resolve after navigation, reorder, popup recreation or process restart.
- **Interaction:** specify any required mode or expansion, supported pattern (Invoke,
  Select, SetValue) or physical input, and when the change commits or cancels.
  A control type does not prove that a pattern works.

Verify each operation against the applicable control/handler and the helper/CLI contract
actually available at the candidate revision. Use live observations to establish provider
behavior where source alone is insufficient; record remaining discovery work honestly.
Do not import another worktree's APIs merely because an example uses them.

Prefer a helper name and a short instruction. Keep inline code only when the sequence
prevents a likely mistake, such as sending only a digit during an existing Windows-key
hold and observing before release. Include required parameters and identify runtime
inputs. Omit routine calls, imports and generic cleanup scripts. For non-UI operations,
identify the real file/process/event target rather than inventing a UI locator.

Input parameters such as the requested width/format are allowed; fixed test inputs and
expected outcomes belong in the checklist.

## 6. How to observe the results

Use a standalone H2 immediately after the control index. Do not add an `Observe` column.
JSON paths such as `properties.<key>.value` are data addresses,
not UI selectors; check each property's actual shape rather than assuming a wrapper.

Separate accessible labels from actual values, UI drafts from persistence, and stored
settings from downstream behavior. State how to establish usable observations and retain
missing/ambiguous/unsupported/read-error evidence without substituting empty/false defaults.
Describe the independent observation, when to collect it and what it cannot establish.
For example, FancyZones can expose `Priority Grid` as a button name but serialize
`priority-grid` as its template type. Read the actual label, check the saved field and
confirm the geometry after reopening; a successful click proves none of the latter.

Prefer non-disruptive observations. For Shortcut Guide, opening Alt+Tab can dismiss
the guide: use the module's documented visible-host style check instead. Conversely,
onscreen bounds and a working click prove reachability, not a visibly rendered icon.
If no safe observer proves a required result, retain the partial facts without claiming
PASS. Follow the [capture boundaries](visual-references.md).

## 7. Troubleshooting

Use exactly these three columns, in this order:

```markdown
| Symptom / condition | Diagnose / recover | Interpretation boundary |
|---|---|---|
| <observed symptom and context> | <scoped checks; authorized recovery or link> | <what the evidence does and does not establish> |
```

- Diagnose from a concrete symptom and its applicable state, build, provider and fixture
  conditions. Do not make a permanent BLOCKED list from one run's unavailable environment.
- Preserve original actions, errors and observations. Recovery needs authorization and a
  restoration plan; restart, elevation, re-navigation or an alternate trigger must not
  silently replace the assertion or erase its original result.
- Distinguish expected absence, missing prerequisites, unavailable observation and observed
  incorrect behavior. Required availability can fail only with a valid claim, established
  premises and trustworthy observation. Unexecuted dependent actions have no independent
  product outcome; `NOT-OBSERVED` is not automatically the same as `BLOCKED`.
- Keep verdict vocabulary/mapping in the selected engine/harness. A row or an error code
  alone must not predetermine FAIL/BLOCKED or authorize repeated mutation.
- Link detailed interaction, read-out and restoration recipes to their owning sections.
  Put generic import/driver mechanics in shared helper documentation.
- Retain durable operating conditions, not historical HWNDs, DPI measurements,
  tool-version anecdotes or a copied troubleshooting transcript. Distinguish DIP sizing
  from physical screen-coordinate contracts; do not invent a universal scale correction.

## 8. Fixtures and restoration

Cover the following topics. Use H3 subsections when they help; combine related guidance
when a short inventory and ordered cleanup suffice:

- `Resource inventory` - required.
- `Helper boundaries` - include when an API's actual coverage or limitations matter.
- `Restoration order` - required.
- `Restoration verification` - required.
- `Execution notes` - optional module-specific planning guidance.

For complex fixtures use this inventory. For a small scope, combine columns or use
prose if ownership, preparation, cleanup and verification are still explicit.

```markdown
| Fixture / resource | When needed | Ownership & baseline | Cleanup / restore | Verification |
|---|---|---|---|---|
| <resource; preparation helper/recipe> | <selected cases> | <owner/lifetime/original state> | <release or restore procedure> | <baseline-relative completion evidence> |
```

- Inventory only resources needed by the selected scope, including indirectly changed
  sidecars, directories, companions and startup writes. Give a preparation/helper reference,
  not only a noun such as "test window".
- Declare case-owned versus shared run-owned lifetimes. Capture original existence,
  contents/values and actual identities before mutation; keep the original run baseline
  across retries and reset case mutations between uses of shared setup.
- Delete only owned new resources; restore existing resources to the captured state, not
  factory defaults, unchecked controls or a presumed integrity level. Never infer ownership
  from a snapshot, filename, familiar content or a process name.
- Declare dedicated processes by exact executable path before launch. Track shared-host
  fixtures by the created tab/window, not the launcher PID. A borrowed window is not
  authorized for closure, restart or capture merely because it is visible.
- Declare semantic versus byte-exact comparison before mutation. Preserve behavioral order
  where relevant; semantic equality does not waive a byte-level guard conflict.
- Describe real helper coverage and caller obligations. A process tracker is not a settings
  restore; a snapshot is not an atomic conflict guard; an existing-file guard cannot restore
  original absence. Do not fabricate a receipt/API or pre-create a missing file to bypass
  that boundary. Return repairable core gaps to Author work under execution readiness.
- State the module's ordering dependencies: owned input, clipboard/provider lifetime,
  quiescent writers, rollback, original enablement, required startup and final UI restoration.
  Do not apply a universal kill/restore/restart sequence.
- Treat any required final restart as a mutation with owned effects. Verify after the last
  writer/startup operation; do not refresh a cache after declaring final restoration.
  If disk baseline and required running/cache state cannot both be restored, report the
  limitation rather than looping restarts or weakening the baseline.
- Completion requires actual baseline-relative evidence, not just helper return counts.
  On failure, continue independent cleanup, withhold unsafe dependent writes and keep
  the original baseline and outstanding ownership records for retry. Report conflicts
  and partial restoration. The Verification column checks cleanup, not product-test answers.

Execution notes can explain fixture reuse and module-specific dependencies, but are not
a fixed test order. Observation/capture mechanics stay under the results heading or in
shared references rather than being mixed into this top-level restoration section.

## 9. References

Use `## References` last. Prefer file plus symbol for surprising behavior. Use links
to shared contracts rather than a duplicate implementation or version-specific transcript.

Keep source revisions and PR analysis in Author/run inputs. Citations explain behavior;
they must not require a matching product source tree at runtime. Omit an empty reference section.
Describe durable visual landmarks in words. Screenshots and videos belong in the run archive.

Do not copy a full historical run, PASS labels, raw settings, clipboard payloads, transcripts
or machine-specific recovery data into the profile. Keep those in the appropriate private
run/authoring records.

## 10. Author review gate

Run this review on the actual candidate, not an older example. Do not label a candidate
conforming or ready for confirmation until all applicable checks are satisfied:

- [ ] Exact core H2 names and order; Entry paths is second; conditional omissions justified.
- [ ] State and control tables have the exact headers. Control tables are grouped by surface,
      with related operations together and no row numbers, checklist lines or expected results.
- [ ] State names/guards are coherent; each transition has one destination and structural landmarks.
- [ ] Control operations have usable scopes/locators and corroborated actions/commit semantics;
      helper APIs and required parameters exist in the selected candidate.
- [ ] The standalone results section separates locators from draft, persisted and runtime facts.
- [ ] Each fact has one home; no repeated shared procedures, trivial script blocks or static galleries.
- [ ] Troubleshooting preserves original evidence and uses conditional interpretation, not canned verdicts.
- [ ] Restoration inventories ownership/lifetimes and indirect writes, states actual helper limits,
      defines safe ordering and checks the original baseline after final writes/startup.
- [ ] Executable helper/fixture references, document links and anchors resolve; no stale heading aliases remain.
      Product-source provenance is separate and is not mistaken for an execution dependency.
- [ ] No unfilled scaffold, fabricated selectors/APIs, copied private/run-specific data or claimed
      live validation based only on source/format checks.
- [ ] Exercise changed helpers themselves, including relevant failure paths. Separate helper
      reliability, product findings and cleanup from document conformance.

Retain a short review receipt with the Author's round records, not in the module profile:

```text
Candidate profile path and SHA256:
Format contract path and SHA256:
Conditional omissions and basis:
Structure/table/link checks:
Locator/action corroboration and helper validation:
Restoration and diagnostic-boundary review:
Remaining format/content/readiness gaps:
Format result: conforming / needs-author-work
```

A conforming document can still expose a product failure or lack execution readiness.
A discovery-stage commit is not an accepted profile. Preserve those distinctions and use
[execution readiness](execution-readiness.md) before a confirmation run.
