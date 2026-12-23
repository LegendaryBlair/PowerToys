# Executable claims and evidence-based verdicts

Preserving every source requirement does not mean preserving stale wording as an unresolved test forever.
Build an executable interpretation without losing the original intent or provenance.
Use the [checklist format contract](checklist-format.md) for presentation. Keep original
wording, source/PR mappings and dispositions in existing Author/input records; the generated
checklist contains functional action/expectation cases, not a duplicate baseline or audit appendix.

## 1. Normalize baseline wording against the target

For renamed controls, changed mode layouts or migrated UI, retain:

| Field | Example of the distinction |
|---|---|
| Original source wording/reference | Historical option name and baseline location |
| User-visible intent | What the user does and what must happen |
| Current control sequence | Target-version route that realizes that intent |
| Basis for the mapping | Versioned source/PR/spec evidence plus runtime observation |
| Stable assertion ID | One canonical requirement, with former names/source aliases retained |

When evidence establishes the same observable behavior through renamed/reorganized controls, the Author can
record that mapping without an extra human approval solely for the caption change. If semantics actually
conflict or several interpretations remain reasonable, ask for that specific decision and defer only the
affected expectation.

Do not keep an obsolete option as an automatic checklist FAIL while also counting its well-defined current
equivalent as a separate feature. Nor silently delete the old intent. A failed lookup of an old caption proves
neither feature removal nor a product defect.

## 2. Separate claims from implementation details and validation anecdotes

Use PR descriptions and diffs to identify user-facing promises and relevant regressions. A source constant,
an author's test log or a statement that a particular stress run passed is not automatically a new mandatory
end-user acceptance criterion.

- Include explicit functional claims with observable outcomes and independent fixture expectations.
- Mark exact timing/easing, stress/leak thresholds, corruption behavior and other specialist criteria as
  requiring the corresponding oracle/instrumentation/context. Resolve their scope from the source/owner;
  do not invent arbitrary counts or thresholds.
- Keep installer, telemetry, registry-negative and other disruptive conditions explicit where applicable,
  without interpreting their presence as permission to perform them.
- Avoid multiplying the same behavior into baseline, migration and shared-refactor rows with no distinct
  observation. Use source aliases or distinct subconditions instead.

Keep a **core eligible** selection and an **additional conditional** matrix in the inventory/round scope.
These are execution selections, not mandatory checklist section titles or scope deletion: organize the
human checklist by function and state prerequisites beside each case. Preserve all original IDs/conditions
and their reasons for deferral.
Readiness status belongs to the round's capability map; do not bake today's missing environment into the
permanent product expectation.

## 3. Make each condition independently observable

A condition needs an action, result, prerequisites, evidence method and restoration plan.
Examples of conditions that must not be collapsed:

- Saved shortcut versus actual new/old/restored hotkey activation.
- Opening a picker versus selecting, copying and returning to the editor.
- Changing a Settings toggle versus seeing its effect in the module.
- A normal installed path versus elevated/per-machine/missing-registry paths.
- One zoom level versus repeated zoom entry/exit and capture restoration.

If only some conditions execute, retain their individual observations. The parent remains incomplete when
required conditions lack evidence, but do not hide a successful ordinary path under one opaque BLOCKED label.
Do not average unavailable variants into a misleading improvement/degradation percentage.

## 4. Apply verdicts only after checking the observation

Use the pinned engine's verdicts. Classify the evidence for each assertion before reading
the scenario rollup. Keep product behavior, helper reliability and restoration separate.

| Evidence state | Meaning |
|---|---|
| Valid setup/action; observed behavior contradicts a sourced expectation | Product FAIL, scoped to what was actually demonstrated |
| Broken or ambiguous expectation after mapping | FAIL with checklist cause, not a product defect |
| Driver error or untrusted observation prevents verification | BLOCKED with the concrete obstacle, not a product defect |
| Required hardware or locale unavailable | BLOCKED only for dependent coverage |
| Non-elevated session and `[ADMIN: YES]` | SKIPPED (`SKIP-ADMIN`); do not attempt elevation |
| Explicit caller or applicability exclusion | SKIPPED (`SKIP-POLICY`); record the scope decision |
| Eligible work unfinished or dependent action unreachable | `NOT-OBSERVED` at assertion level; explain the gap or dependency |
| Complete expected behavior observed | PASS with fresh, non-synthetic evidence from the required path |

For Scenario A, an item passes only when every required assertion has a reviewed
Normal PASS. A valid failure takes precedence over missing coverage. A wholly skipped
item is SKIPPED; otherwise incomplete coverage without failure is BLOCKED. A targeted
child can pass while its parent remains incomplete. Do not add a blanket media or
closeout requirement for an item PASS. Execution, restoration and skipped coverage
still affect run sign-off. Synthetic-only evidence is for `InfrastructureAcceptance`,
not a product PASS in either scenario.

An absent provider may validly fail command availability; pin persistence cannot be independently diagnosed
if there was no command to pin. A parent scenario can therefore FAIL while dependent subconditions remain
NOT-OBSERVED. Do not inflate the number of product defects by propagating the same prerequisite failure.

Similarly, a settled screenshot cannot prove timing, but failing to perform another zoom cycle is not proof
that visual capture is impossible. Report the actual missing work.

## 5. Visual evidence is not the same as an accepted reference

The absence of an approved visual baseline does not prohibit observing the current UI, collecting candidate
images or verifying unambiguous content/state. Assess those claims using the checklist/spec and valid captures.

Only conditions that genuinely require an undefined visual expectation need a decision.
Follow the [capture boundaries](visual-references.md) and keep evidence in the run archive.
Never use the current output alone to define the expected output or hide private content by cropping away
the property under test.

## 6. Report and compare like-for-like

Report total retained requirements, selected/eligible conditions, actual executed coverage and unresolved
dependencies separately. Show scenario and assertion/subcondition denominators when grouping differs.
Match by stable assertion ID, meaning and prerequisites before comparing pass rates.
Separate a newly observed failure from lost coverage, a stricter observer or a changed
fixture. If a workaround succeeded, record the failed helper separately; it remains
unconfirmed until the intended helper path works.

For R1, selection is the complete frozen inventory, not only eligible or previously failing cases. Include the
following accounting in the existing report/Author review; do not create a new verdict schema or count a
filled verdict row as proof of execution:

| Measure | Required distinction |
|---|---|
| Total, assessed and unprocessed | Reconcile scenario/assertion IDs and required matrix conditions; a supported limitation is assessed, an untouched row is not |
| Actually executed | Conditions with valid behavior observations, including real product FAILs; distinguish fully observed assertions from partial matrices |
| Unexecuted by cause | External authority/hardware/safety limits, infrastructure/authoring gaps, specification decisions and confirmed product dependencies; retain IDs and evidence |
| Execution coverage | Executed conditions divided by the full retained condition count, plus any separately labeled eligible-scope rate; never silently remove blocked conditions from the denominator |
| Restoration and round status | Verified cleanup versus conflicts/unfinished recovery; R1 complete, full assessment with limits, or incomplete under the completion gate |
| Execution independence | Same-agent confirmation by default; claim independent verification only when explicitly requested and actually performed with isolated context |

Use the frozen inventory and its explicit matrix rows for these units; do not invent smaller assertions to
inflate coverage. If an aggregate child's conditions are only partly observed, show that partial coverage
rather than counting the entire child as executed. A valid product FAIL is useful execution evidence;
checklist defects, driver errors, queued input and downstream unobserved dependencies are not.

For example, 80 executed conditions and 20 evidenced hardware limits out of 100 means full assessment with
80% actual execution, not "all 100 ran." If the other 20 lack a working observer, authoring remains incomplete
instead of receiving the same external-limit exemption. Apply the
[R1 completion gate](stopping-policy.md#r1-completion-gate) without manufacturing non-BLOCKED results.

A diagnostic/repair budget or no-progress stop permits ending that work, not erasing its gaps or recategorizing
them as external limitations. Report per-root attempts and time, deferred work and the exit reason alongside
the completion-gate outcome. Under the [finite exit policy](stopping-policy.md#finite-exit-policy), a finished
R1/R2 session can still have incomplete coverage or unconfirmed repairs; neither forces another automatic round.

Use the **archived tested input**, not merely the latest working profile. A profile edited after a run did not
cause that run's outcome. Record both runtime and material differences: product hash, verification base, product-source revision, helpers/fixtures,
privileges, desktop/DPI/locale, model/runtime, permitted evidence and any author assistance.

Retain corrected classifications alongside their original observations. Improved honesty can reduce PASS count;
improved executable coverage requires completing previously missing trustworthy observations.

### Regenerating a profile for comparison

Before a from-scratch comparison, agree and record the experiment inputs:

- Start a new authoring branch/worktree from the pinned verification base, with the same baseline source, PR cutoff,
  installed artifact and comparison conditions where possible. Record any difference instead of assuming equivalence.
- Keep old profiles/reports/commits as comparison evidence. Deleting a Markdown file does not remove chat
  context, sibling helpers, fixtures, screenshots or prior checklist decisions.
- Use a fresh Author session for a from-scratch generation when the existing Author has read the competing
  profile. Give it the revised authoring skill and declared source inputs, not the old module recipes/results.
- Keep the author/executor from recovering the excluded profile through old branches, Git history,
  archives or session memory. Any explicitly requested independent verifier receives only its neutral inputs;
  ordinary same-agent execution is not an independent experiment.
- Declare permitted generic helpers/templates and whether the checklist is regenerated or held fixed. Reusing
  a stronger module's profile/harness is a valid engineering choice, but label it reuse rather than from-scratch success.
- After the candidate is committed and run, compare independently using the exact archived revisions and
  shared assertions. A model/runtime change is another experimental factor, not proof that the skill caused a difference.

Do not delete or overwrite a competing profile/branch merely because this skill is being improved. Removal
and regeneration are separate user actions with their own scope.
