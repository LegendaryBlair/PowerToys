# PR delivery and stabilization (human-gated)

After local authoring exits at `needs-review` (following R1 or automatic targeted R2), publishing and
stabilizing the PR proceeds through four **human-gated** stages. Never advance across stages automatically
without the required human decision.

## Human-gate summary

| Stage | Human gate | Exit condition |
|---|---|---|
| **1. Isolate branch, raise PR & Copilot code review loop** | Human approves branch push/PR, **writes the visible PR body** (`AGENTS.md` hard rule), and approves **review tier & max rounds** (default: **max 5 rounds of `BALANCED` tier**) | No new valid comments in the latest round, or approved round cap reached; all threads replied to and resolved. |
| **2. Post-review ROI audit & simplification** | Human reviews and approves the **Keep / Simplify / Remove** proposal before any assertion cut or review-fix reversion | Approved trims applied, cross-file `.ps1`/`.md`/index alignment verified, mechanical checks green, pushed. |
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
plumbing checks better owned by unit tests. Before final validation, perform an ROI audit of both
(a) addressed review changes and (b) the module checklist, and present a concrete **Keep / Simplify / Remove**
proposal for human approval.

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
