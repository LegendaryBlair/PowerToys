# PR delivery and stabilization (human-gated)

After local authoring exits at `needs-review` (following R1 or automatic targeted R2), publishing and
stabilizing the PR proceeds through four **human-gated** stages. Never advance across stages automatically
without the required human decision.

## Human-gate summary

| Stage | Human gate | Exit condition |
|---|---|---|
| **1. Isolate branch, raise PR & Copilot code review loop** | Human approves branch push/PR, **writes the visible PR body** (`AGENTS.md` hard rule), and approves **review tier & max rounds** (default: **max 5 rounds of `BALANCED` tier**) | No new valid comments in the latest round, or approved round cap reached; all threads replied to and resolved. |
| **2. Post-review ROI audit & simplification** | **Mandatory stop:** present separated review-fix vs. checklist **Keep / Simplify / Remove** proposals and wait for explicit human reply (never guess or apply in the same turn, even in autopilot) | Approved trims applied in a subsequent turn, cross-file `.ps1`/`.md`/index alignment verified, mechanical checks green, pushed. |
| **3. Final fresh-agent validation & last polish** | Human triggers/authorizes the fresh independent run and approves any final retrospective fixes or live-host state recovery | Fresh run results match expectations with clean restoration; final polish committed and pushed. |
| **4. Merge** | **100% human** — human reviews CI, PR description, maintainer feedback, and merges | Merged (or closed/deferred by human). |

---

## Stage 1 — Isolate branch, raise PR, and Copilot code review loop

Obtain explicit human authorization before pushing, opening a PR, or starting automated code reviews.

### Required human decisions before starting Stage 1

1. **Publish / PR authorization**: Confirm syncing/isolating onto latest `origin/main` (carrying only the
   module checklist, profile, justified helpers, and catalog/template registrations — never unrelated local
   history) and pushing/opening the PR.
2. **Visible PR body (hard repository rule)**: Per `AGENTS.md` and `CONTRIBUTING.md`, a human **must** write
   the visible PR description. Keep template headings intact, leave prose sections for the human, and place
   any AI-generated notes strictly inside:
   ```markdown
   <details>
   <summary>AI-generated summary</summary>
   ...
   </details>
   ```
3. **Review tier and max round cap**: Ask the human to confirm the Copilot review tier and maximum rounds.
   - **Recommended default**: **max 5 rounds of `BALANCED` tier** Copilot Code Review.
   - Higher tiers (such as `MAX`) or different caps are opt-in per human instruction.

### Review-loop discipline (once authorized)

- Trigger each review round, wait via event subscription (`gh event listen`), and **triage every comment**
  into **Fix** vs. **Decline with rationale**:
  - Fix real safety bugs, broken selectors/contracts, helper defects, and inaccurate profile/restoration steps.
  - Push back concisely on speculative or low-value edge cases (such as hypothetical concurrent same-session
    multi-installs or malformed registry types) instead of inflating helpers and docs indiscriminately.
- Validate every round with mechanical self-tests, PowerShell AST parse, `Import-PtAssertionInventory`,
  `Get-PtVerificationInputs`, and Markdown relative link checks before committing, pushing, and replying to /
  resolving threads.
- **Early exit**: Stop immediately when a round yields **zero new valid comments** or when the approved
  round cap is reached.

---

## Stage 2 — Post-review ROI audit & simplification

Review loops often add defensive complexity to helpers/profiles, and canonical checklists often include
plumbing checks better owned by unit tests. Before final validation, perform an ROI audit and present a
concrete **Keep / Simplify / Remove** proposal split into **two separate parts** so the human can approve
or reject them independently:

- **Part 1 — Addressed review-loop changes** (over-engineered helper/profile fixes added to satisfy agent
  review comments vs. real bug fixes and desktop safety guards).
- **Part 2 — Module release checklist trims** (low-ROI / unit-test-covered assertions vs. core desktop-unique
  and hardware-conditional coverage).

### Hard stop before editing (two-turn contract)

- **Always stop after presenting the proposal and wait for explicit human review.** Never make a best guess,
  self-approve defaults, edit files, commit, push, or proceed to Stage 3 in the same request–response.
- **This rule overrides autopilot mode.** If an interactive prompt tool reports the user is unavailable, still
  end the turn cleanly with the full two-part proposal intact so the human can review and reply later — do not
  apply speculative cuts on the human's behalf.
- Only after the human explicitly specifies which Part 1 and Part 2 items to apply, execute those approved
  edits in the next turn.

### Strict three-bucket classification

1. **Desktop safety guards & real bug fixes — ALWAYS KEEP**:
   - Never remove `try/finally` release of held keys/buttons, owned-surface drag checks, guarded file/cursor
     restoration, DPI-awareness context restoration, foreground/integrity guards, or real locator/IPC fixes.
2. **Hardware-only / environment-conditional coverage — KEEP & LABEL**:
   - Multi-monitor topology, physical keyboard input, or exclusive-fullscreen Game Mode assertions are valid
     release-QA checks, **not** low-value checks. Keep them and label their hardware prerequisite clearly so
     single-host runs report clean `BLOCKED` verdicts without obscuring core `PASS`es.
3. **Over-engineering & genuinely low-ROI checks — SIMPLIFY or REMOVE (with human approval)**:
   - *Helper / profile candidates*: speculative multi-install / malformed-GPO / concurrent-writer bloat,
     redundant native wrappers duplicating shared scripts, or dense legalistic restoration prose that can be
     condensed without weakening any safety invariant.
   - *Checklist candidates*: 1-line C++ default constants, single-checkbox JSON persistence checks with no
     behavioral assertion, pure XAML `IsEnabled` binding checks, redundant copies of identical shared-control
     shortcut rebinding already covered across each host architecture, and overly brittle pixel-exact or
     sub-second RDP timing curves (simplify to directional/observable behavioral checks).

### Mandatory cross-file alignment after human approval

Whenever any checklist assertion or helper behavior is simplified or removed:
- Reconcile **all** related files: `scripts/pt-<module>.ps1`, `references/modules/<module>.md`,
  `references/release-checklist/<module>.md`, `references/release-checklist/index.md` (exact scenario and
  assertion counts), and any catalog/template/guide entries.
- Remove dead helpers or stale selector/observation prose, re-run all mechanical self-tests and inventory
  checks, commit, and push.

---

## Stage 3 — Final fresh-agent validation & last polish

1. **Human gate to run fresh validation**: With the human's authorization, run a fresh independent agent
   validation pass (per [Execution contract §4](runner-contract.md#4-optional-independent-verification))
   against the finalized committed candidate using neutral checklist/profile/helper inputs (no Author coaching).
2. **Audit the fresh archive**: Verify exact input SHA256 hashes, expected `PASS` vs. hardware-only `BLOCKED`
   verdicts, `CurrentRestoration` / `HistoricalRestorationFailures`, `Retrospective` friction entries, and
   whether live host settings/files actually match baseline.
3. **Human gate for last polish & host recovery**:
   - Distinguish fresh-agent on-the-fly driver mistakes from real profile/helper gaps.
   - With human approval, apply small, high-value retrospective fixes (for example corrected UIA pattern
     guidance or Settings page-reload cleanup notes), validate, commit, and push.
   - If the fresh run's cleanup left any live host file or setting dirty, restore it only with human approval
     and verify byte-for-byte baseline parity afterward.

---

## Stage 4 — Merge (100% human)

The agent may check and report PR mergeability, CI status, and resolved review thread counts. Final PR
review, visible PR description verification, maintainer sign-off, and merging remain strictly human actions.
