# Recording and report workflow

Dot-source `scripts\pt-verification-report.ps1` in PowerShell 7. It only defines
functions: no desktop access, product changes, processes, downloads or module imports.
Use it alongside the driving and paired-state helpers, not instead of them. The
[reporting format](reporting-format.md) remains the report-shape contract.

This is a **single-writer, synchronous recorder**, not a test scheduler. Start recording
before discovery/preflight. Record every attempt, including failed probes and recovery.
An action completing or a native command returning zero **never assigns product PASS**.

## Smallest execution loop

Keep one run for one checklist assessment. Do not start replacement full runs to repair a
local observation or make the report cleaner. Use
[`templates\verification-run.ps1`](../templates/verification-run.ps1) for the common
initialize/preflight/cases/finally-cleanup/export lifecycle. Supply actual callbacks and
include the template, caller script and every loaded helper in the input snapshots.
The template does not invent case steps or restoration claims.

`Preflight` now runs **before** the template prepares Settings/desktop baselines and must be read-only.
Keep identity, permission and input-availability observations there. Put navigation, fixture creation and
baseline-dependent operations in `Cases`, after the original Settings state is captured. Existing callers
that used an automatically captured Settings snapshot inside Preflight must move that work into Cases.
For already-visible UIA-only Settings, use the resource plan's `NoActivate=$true`; do not disable guards to
avoid an unavailable foreground. See [session safety](session-safety.md).

For Color Picker, Workspaces and Shortcut Guide Scenario A runs, load the
[frozen assertion inventory](assertion-inventories/README.md); the template rejects
run-local regrouping. It also enables the [resource-session contract](session-safety.md).
Declare Settings targets before navigation, explicit `-CleanupPlan` dependencies,
and the original snapshots/comparisons for all resources this run touches.
These augment the existing recorder; they do not replace its provenance or verdict gates.

The aligned three-module Scenario A entry now requires an explicit `ResourcePlan` and
`CleanupPlan`; Settings HWNDs are derived from the declared resources, and other resources
map to explicit cleanup Action/Verify steps. See the
[mandatory wiring schema](session-safety.md#mandatory-wiring-for-aligned-module-runs).
Do not invoke the old free-form cleanup entry to bypass these checks. Restore and verify this
run's own baseline; the next module uses its own preflight, not another report's state.
For a normal pause between case groups, keep the run active and use incremental review
rather than throwing to force full cleanup/export.
Before final sealing, collect the required
[agent-origin statistics](reporting-format.md#agent-origin-execution-statistics).
They count requests directly submitted by the executing agent, not nested calls recorded
inside a script. The run template's `-Report` callback is the reporting-only slot after
cleanup and before export; it receives a Diagnostic attempt and cannot stand in for cleanup.

### Minimal template composition

Use the same lifecycle for each module. The variables below are the caller's already prepared finite
callbacks, frozen inventory, input files and cleanup plan, not another dispatcher. `$driveAndReview`
uses `Invoke-PtVerificationCase` as shown below; do not manually reproduce Start/Stop around every action.
Include any separate callback source files in `$inputs`.

```powershell
$report = {
    param($attempt)
    $journal = @(Read-PtReportEvents $attempt.Run)
    $cleanup = @($journal | Where-Object {
        $_.Type -eq 'AttemptStopped' -and $_.Phase -eq 'Cleanup'
    } | Select-Object -Last 1)[0]
    if (-not $cleanup) { throw 'Execution/cleanup cutoff is not available.' }
    Add-PtAgentExecutionStatistics -Attempt $attempt `
        -SessionLogPath $sessionLogPath -SessionId $executionSessionId `
        -EntryToolCallId $entryToolCallIds `
        -ExecutionSegments @(@{
            StartUtc = $journal[0].Timestamp
            EndUtc = $cleanup.Timestamp
        }) | Out-Null
}
& "$skill\templates\verification-run.ps1" -Skill $skill -Workspace $workspace `
    -Module $module -Bits $bits -Scenario A -Items $inventory.Items -Inputs $inputs `
    -ResourcePlan $resources -CleanupPlan $cleanupPlan `
    -Preflight $readOnlyChecks -Cases $driveAndReview -Report $report `
    -Retrospective $retrospective
```

`$sessionLogPath` is the exact current execution session's authorized log, and `$executionSessionId` must
match its observed identity. `$entryToolCallIds` contains runtime-observed outer execution request IDs,
not invented IDs or inner function calls. No session-store directory scan or conversation retrieval is needed.
The single segment above suits a continuous run. Supply separate explicit segments when reporting and
later recovery divide execution. If a still-running outer entry started before the segment, supply its
known `-EntryToolCallId` rather than dropping it or guessing which older pending call owns the run.
Use `-CaseByToolCallId` only for known direct-call mappings; shared entry calls remain MULTI-CASE and unknown
requests remain UNASSIGNED. Per-case driver metrics come from recorder steps, not expanded helper calls.

The template protects reporting with `Invoke-PtVerificationCase` too. A statistics exception therefore closes
its reporting attempt and preserves the original execution/cleanup errors. If reporting needs repair, open
the unsealed run and use a reporting-only `Invoke-PtVerificationCase -Context Diagnostic -Kind Diagnostic`
to regenerate/register statistics, then finalize normally. Do not rerun UI or use the template's execution
`-Resume` merely to fix a report. A truly interrupted gesture still needs explicit state recovery.

### Minimal Scenario B composition

Use the same template with the PR-derived checklist, not a full frozen module inventory.
`$prItems` contains the explicit Description/Admin/Clarity/UserVisible and child assertions
described below. The source paths and finite callbacks are prepared by the caller; this is
composition guidance, not a ready-made build switch or a claim of live acceptance.
Prepare `$videoPlan` using the contract below; it accounts for every assertion in `$prItems`.

```powershell
$inputs = @(
    @{Name='pr-checklist.md';Role='Checklist';Path=$prChecklistPath}
    @{Name='pr.json';Role='Other';Path=$prMetadataPath}
    @{Name='pr.diff';Role='Other';Path=$prDiffPath}
    @{Name='driver.ps1';Role='Other';Path=$driverPath}
)
if ($profilePath) {
    $inputs += @{Name='profile.md';Role='Profile';Path=$profilePath}
}
& "$skill\templates\verification-run.ps1" -Skill $skill -Workspace $workspace `
    -Module $module -Bits $bits -Scenario B -Items $prItems -Inputs $inputs `
    -VideoPlan $videoPlan `
    -ResourcePlan $resources -CleanupPlan $cleanupPlan `
    -Preflight $readOnlyChecks -Cases $driveAndReview -Report $report `
    -Retrospective $retrospective
```

The template snapshots the skill/helpers automatically. Include any other used source/callback
files and already available build provenance as inputs; register later build logs/output identities
from their recorded setup steps. Build/deployment with effects belongs after the declared
preservation boundary, not inside the read-only Preflight callback.

Follow the [PR artifact route](scenarios/pr-validation.md): preinstalled bits only for merged,
confirmed-included changes; otherwise a fresh worktree and the existing minimum local build,
without introducing a VM dependency. Baseline non-reproduction does not gate subsequent target
checks; retain its separate identity/evidence and report the limitation without fabricating a fix.
Do not import baseline observations as Normal-path proof of the target build.
Use the [scripted baseline lifecycle](baseline-installation.md) for authorized release
replacement, with private state adapters before mutation. Record its sanitized selection,
installation, reproduction and recovery outcomes separately; unsafe partial recovery
gates dependent mutations, not report generation.

### Video-first Scenario B plan

New `New-PtVerificationRun -Scenario B` calls freeze `VideoPolicy.Version=1` in the
integrity-covered metadata. The template accepts and forwards the same `-VideoPlan`.
Without a supplied plan, each item becomes a Required flow covering all its assertions.
This conservative default cannot be disabled by setting `UserVisible=false`: provide
an explicit, justified exemption for genuinely nonvisual work instead of making a movie
of internal tests. Scenario A and InfrastructureAcceptance do not accept this parameter.

Each flow has `Id`, `Description`, `Requirement=Required|Exempt`, and `Assertions` containing
exact `ItemId/AssertionId` references. Exempt also requires a concrete `Reason`. Every
inventory assertion must appear exactly once across the plan; unknown, duplicate or omitted
references are rejected before creating a workspace. A flow can group assertions across
items, and many flows/assertions can use the same video. Exemptions concern video only:
they never make a product assertion optional or waive its other validation.

Example shape (use the actual IDs from the PR-derived inventory, including other claims):

```powershell
$videoPlan = @(
    @{ Id='pick'; Description='I starts picking and selection returns to the editor'
       Requirement='Required'; Assertions=@('PICK/activate','PICK/select') }
    @{ Id='delete'; Description='Delete handles the claimed selection variants'
       Requirement='Required'; Assertions=@('DELETE/single','DELETE/multiple','DELETE/repeat') }
    @{ Id='unit'; Description='Internal input validation'
       Requirement='Exempt'; Reason='Test-only internal validation with no visual or UX change.'
       Assertions=@('UNIT/input-validation') }
)
```

Default to all changed claims in the requested PR, not only the latest discussion topic.
Review exemptions against the diff: convenience, duration pressure, existing screenshots
or a missing baseline reproduction do not justify them. Quote an explicit caller exclusion
when that is the reason. Resume retains the frozen plan; supplying a different plan or
retrofitting a legacy run is rejected. Do not edit `run.json` to change the decision.

Use the existing observation/judgment `-MediaRanges` below to establish Produced coverage.
Every mapped Required assertion must have a reviewed PASS or FAIL judgment with a relevant
range referencing an integrity-checked, non-synthetic Video from a completed Normal producing
step in this run. Raw observations awaiting review, Diagnostic-only clips, unregistered
movies and screenshots do not qualify. A shared same-run video can support several assertions;
cross-attempt references still cannot establish a fresh product PASS by themselves.
Rendering/combining older footage does not create new Normal observations.

When recording is actually unavailable, record the observed obstacle through a Normal
preflight/case attempt (a stopped review handle is also accepted):

```powershell
Add-PtVerificationVideoBlocker -Attempt $attempt -FlowId 'pick' -Category BLK-ENV `
    -Reason 'Recorded session probe shows a disconnected input desktop; reconnect/unlock to capture I.' `
    -Evidence @($sessionProbe)
```

The flow must be Required, the reason concrete, and evidence registered. `BLK-INCOMPLETE`
is not a capture obstacle: unperformed video work stays Missing. A blocker never stops
later driving or changes product judgments. It remains in history; complete later coverage
changes the flow to Produced. Do not invent a blocker just to explain missing footage.

`Get-PtVerificationReview` exposes **PR-wide** `VideoCoverage`, even when `-ItemId` filters
the product rows; it caches all dirty item projections needed for that map. As before,
unchanged items are not reprojected and the review does not validate artifact bytes.
Exports validate the full evidence and withhold overall signoff for Missing or Blocked
required flows while preserving independently supported product PASS/FAIL/BLOCKED results.
Always export incomplete reports and continue independent verification.

### Video ranges and unused reservations

`Add-PtVerificationObservation` and `Add-PtVerificationAssertion` accept optional
`-MediaRanges @(@{Path=$video.Path;Label='After';StartSeconds=2.0;EndSeconds=8.5})`.
The referenced `Video` must be in `-Evidence`, and the finite interval must be within
its measured MP4 duration. Judgments using `-ObservationSequence` inherit the ranges.
Many assertions can share a video/interval; one assertion can have several labeled
intervals. Incremental review exposes `MediaRanges`, and exports retain all explicit
cue links rather than applying the ordinary two-evidence-link cap to them.

After the producing steps/workers stop, use
`Reject-PtVerificationArtifact -Attempt $attempt -Path $unusedPath -Reason $reason`
for a reserved path whose file was never produced or was already safely removed.
Add `-RemoveFile` only to remove that exact unused reserved file. This records
append-only rejection history; it cannot remove registered evidence, hide errors or
erase product judgments. Rejected outputs no longer count as pending reservations;
unexplained reservations still hold signoff. See the [capture lifecycle](visual-evidence.md#explicitly-reject-an-unused-take).

### Recorded case and review

`Invoke-PtVerificationCase` handles attempt creation, nested command recording and closure.
Its callback receives the attempt first. Review in groups of 3-5 cases; a successful callback
only means data was collected. The returned handle supports review after the attempt closes:

```powershell
$case = Invoke-PtVerificationCase -Run $run -ItemId L1 -Name 'Normal reopen' `
    -Command 'Run the documented normal reopen and record its actual observation' -Action {
        param($attempt)
        # Perform the actual case, register evidence, and inspect capture quality.
        Add-PtVerificationObservation -Attempt $attempt -AssertionId opens `
            -Actual $actualObservation -Evidence @($proof)
    }
# After reviewing the recorded observation/pixels, not merely the exit code:
Add-PtVerificationAssertion -Attempt $case.Attempt -AssertionId opens `
    -ObservationSequence $case.Output[0] -Verdict PASS -Category 'Reviewed normal reopen' `
    -Reason $reviewedReason
Complete-PtVerificationItem -Run $run -ItemId L1 -Reason $itemReason
```

Use `Get-PtVerificationReview -Run $run [-ItemId L1,L2]` for daily review, not
`Get-PtReportState`. It consumes newly appended events and reprojects only changed items
through the same verdict logic as export. The returned `Sequence`, `ProcessedEvents` and
`RecomputedItems` expose what was updated. `IntegrityValidated=false` is intentional:
this view does not reread artifact bytes and must never be used as archive approval.
Export and `Test-PtVerificationArchive` still replay and validate the complete evidence.

Review text uses `ActualPreview`/`ReasonPreview` with an explicit `Truncated` flag;
the default is 512 characters (`-MaxTextCharacters` adjusts it). At most two evidence
references are shown, with the full count and observation sequence. Full observations
and all references remain in the journal/export. The view does not return nested raw
UIA trees, run handles or a signoff value.

Use `-ScriptFile` instead of `-Action` for an existing case script; do not serialize/rebuild
attempt handles or invent evidence-transfer scripts. On error, the wrapper closes the attempt
and rethrows the original error. Decide whether a bounded local recovery is justified; do not
turn every exception into another module restart. `Open-PtVerificationRun` reloads the run
in another process; start a new attempt for the affected item, never resume mid-gesture.
For post-capture review after the driving process exits, retrieve its stopped handle with
`Get-PtVerificationAttempt -Run $run -AttemptId <recorded-id>`; it cannot execute new steps.
The thin template's `-Resume` continues only an unsealed run with the same frozen inventory
and stopped attempts. It reruns the supplied preflight/cases/cleanup callbacks, not an interrupted
gesture. Supply only the intended remaining/local cases; it is not a checkpoint scheduler.

## Initialize once, before driving

Pass a **nonexistent** workspace. Do not pre-create it, reuse an old archive or rely on
Git HEAD: the files actually supplied may contain uncommitted changes.
Finish [tool preparation](winapp-toolchain.md) first. Add version-matched downloaded
upstream docs and used help/schema snapshots as explicit `Other` inputs; retain the tool's
actual executable/package identity, version and binary hash in preflight evidence. The
source helper below does not discover or download those external tool inputs automatically.

```powershell
. "$skill\scripts\pt-verification-report.ps1"
$inputs = @(Get-PtVerificationInputs -Skill $skill -Inputs @(
    @{ Name = 'profile.md'; Role = 'Profile'; Path = $profilePath }
    @{ Name = 'checklist.md'; Role = 'Checklist'; Path = $checklistPath }
    @{ Name = 'driver.ps1'; Role = 'Other'; Path = $driverPath }
))
$run = New-PtVerificationRun -Workspace $workspace -Module $module -Bits $bits `
    -Scenario A -Inputs $inputs -Items @(
        @{
            Id = 'L1'; Description = $verbatimChecklistDescription
            Admin = 'NO'; Clarity = 'CLEAR'; UserVisible = $true
            Assertions = @(
                @{ Id = 'opens'; Description = $verbatimOpeningAssertion }
                @{ Id = 'content'; Description = $verbatimContentAssertion }
            )
        }
    )
```

`Get-PtVerificationInputs` includes the actual `SKILL.md` and top-level `.ps1`/`.cs` helper
sources, deduplicating already supplied paths and rejecting conflicting names/sources.
It does not discover which additional references/assets or driver scripts the run will use;
include those explicitly. The thin template applies the same helper automatically.

`Scenario` is `A`, `B`, or `InfrastructureAcceptance`. Supply the complete BITS contract
as text, not merely a checkout revision. The last scenario is **verification-infrastructure
acceptance only** (including synthetic fixtures), never a product signoff. Supply **all** checklist items and individually
identifiable subassertions, preserving their original descriptions, Admin and Clarity.
IDs must be unique within their item/run, respectively. The recorder does not parse or
invent a checklist from prose; the caller owns completeness of this initial inventory.

Inputs are real files, not directories or guessed paths. `Skill`, `Checklist` and at
least one `Helper` are required roles; include the `Profile` when one applies, all helpers
actually used, PR description/diff files for scenario B, and other source inputs as `Other`.
Each gets an immediate byte snapshot and SHA256. Input names must be unique, ASCII-safe
basenames; identifiers and generated paths reject traversal, reserved device names and
redirecting reparse points (symlinks/junctions). Cloud Files placeholders used by OneDrive
are allowed because they hydrate in place rather than redirecting the path.
Original source paths are informational; reports reference snapshots.
Changing a source later cannot change the snapshot. Runtime revisions need new step source
snapshots, not replacement files. Run timestamps and source hashes live in the artifacts,
not in reusable skill/profile content.

## Public API

Use named parameters in automation. Functions other than `Invoke-PtVerificationStep`
that return objects are noted below; mutation-only functions emit no success output.
`Get/Read/Write/Assert/Convert/Format/Add-PtReport*` functions are implementation details.

| API | Contract |
|---|---|
| `New-PtVerificationRun -Workspace -Module -Bits -Scenario -Items -Inputs` | Creates immutable inventory/input snapshots and an append-only journal; returns a run handle. |
| `Invoke-PtVerificationCase -Run -ItemId/-Context -Name -Command -Action/-ScriptFile [-ArgumentList] [-Kind] [-Stage] [-Cleanup/-CleanupArgumentList]` | Thin lifecycle; callback gets the attempt first. Stage/cleanup work without an operation key. Each invocation is recorded independently, with no key locks or cumulative limits. Returns Attempt and Output, closes on errors and never infers verdicts. |
| `Open-PtVerificationRun -Workspace [-JournalName]` | Reloads a run after interruption or moving it. A nondefault journal is a read-only partial-export snapshot. It does not recreate or complete interrupted attempts. |
| `Get-PtVerificationReview -Run [-ItemId] [-MaxTextCharacters]` | Cheap incremental item/child projection with bounded previews and pending review sequences; no artifact rehash or signoff. Uses the same verdict rules as full export. |
| `Get-PtVerificationAttempt -Run -AttemptId` | Returns a recorded stopped attempt for later review; no new driving or resumption of interrupted steps. |
| `Start-PtVerificationAttempt -Run -ItemId -Kind -Name [-Activate]` | Starts a UUID item attempt, `Kind Normal` or `Diagnostic`; returns its handle. No default path kind. |
| `Start-PtVerificationAttempt -Run -Context -Kind -Name [-Activate]` | Non-item `Preflight`, `Cleanup` or `Diagnostic`; does not add invented checklist items. Diagnostic context requires Diagnostic kind. |
| `Get-PtActiveVerificationAttempt` / `Set-PtActiveVerificationAttempt -Attempt` | Runspace-local ambient context across script boundaries. Use `-Activate`/the setter for top-level calls, or `$null` to clear. Each recorded step temporarily selects its explicit attempt and restores the caller context afterward. |
| `Stop-PtVerificationAttempt -Attempt -Reason` | Records the end and clears this attempt if active. Does not assert product success. Cannot stop a running step. |
| `Invoke-PtVerificationStep -Attempt -Name -Command -Action [-ArgumentList] [-Implementation]` | Writes exact command/action/arguments before execution, records raw streams and completion/error, returns original success-stream objects. Records failure and rethrows the original error. |
| `Invoke-PtVerificationStep -Attempt -Name -Command -ScriptFile [-ArgumentList]` | Snapshots the source, then executes the original path with a read lease and a matching SHA256. Preserves original script scope and relative dependencies; revisions get distinct snapshots. |
| `New-PtVerificationArtifactPath -Attempt -Name` | Reserves a unique nonexistent absolute output path; returns it. Reusing a friendly name never reuses its path. |
| `Add-PtVerificationArtifact -Attempt -Path -Kind -Description [-StepId] [-Synthetic] [-Name]` | Registers evidence or reuses an unchanged same-attempt reference. Cross-attempt files are linked as ReferenceOnly with original attempt/step provenance, never fresh PASS proof. |
| `Add-PtVerificationObservation -Attempt -AssertionId -Actual [-Evidence] [-Detail]` | Records a concise observation without a verdict; `Detail` stores full text or JSON as immutable evidence rather than embedding it in the journal. Returns the observation sequence. |
| `Add-PtVerificationAssertion -Attempt -AssertionId -Verdict -Category -Reason [-Evidence] [-ObservationSequence]` | Commits a reviewed judgment, including on a closed attempt. With ObservationSequence, defaults to that raw observation's evidence. The latest Normal attempt addressing each assertion supplies its result; unrelated assertions retain theirs. |
| `Complete-PtVerificationItem -Run -ItemId -Reason [-Caveats]` | Records reviewed item completion. Unfinished coverage still blocks. |
| `Reopen-PtVerificationItem -Run -ItemId -Reason` | Reopens only one completed item in an unsealed run; does not erase observations or failures. |
| `Invalidate-PtVerificationAssertion -Attempt -Sequence -Cause -Reason -Evidence` | Marks an earlier same-item judgment invalid with fresh Normal evidence; cause is InvalidObservation or IncorrectJudgment. Does not assign replacement PASS. |
| `Add-PtVerificationRestoration -Attempt -Verdict -Reason [-Evidence]` | Only a Normal Cleanup context can record restoration. PASS requires fresh registered `Restoration` evidence. Final acceptance uses the latest complete cleanup scope; historical failures remain visible. |
| `Add-PtVerificationArtifactBundle -Attempt -Path -Name -Description [-StepId] [-Synthetic] [-MaxFiles] [-MaxBytes]` | Copies a quiescent directory under one unique run-owned root, preserving internal paths and registering every file as `Evidence`. Returns `Path` (canonical run-relative root) and `Files`; use those paths, not the unregistered source tree. Unsafe names/links and limit violations are rejected, not renamed. |
| `Export-PtVerificationReport -Run` | Writes uniquely named compact report/full details/results/manifest/journal snapshot without completing the run. Returns Report, Details, Results, Manifest and Signoff. |
| `Complete-PtVerificationRun -Run -Retrospective` / `-NoFriction` | Validates evidence, explicitly ends the run, writes `report.html`, `details.md`, `results.json`, `artifact-manifest.json`; returns export paths and Signoff. May finalize a **WITHHELD** run. |
| `Export-PtVerificationReport -Run -Final` | Final export only after recorded completion; refuses to overwrite any final file. Useful if completion was recorded but no final files were written. |
| `Test-PtVerificationArchive -Workspace [-ManifestName]` | Replays the recorded journal and verifies required manifest coverage, relative paths, every file's size/SHA256 and input snapshots. Throws on invalidity; returns Valid, RunId, FileCount and Signoff. |

`Admin` accepts `NO`, `COND`, `YES`; `Clarity` accepts `CLEAR`, `REWRITTEN`, `VAGUE-*`.
Every registered assertion requires an explicit outcome. New inventories need only
the assertion's `Id` and `Description`; there is no optional-assertion choice.
Old callers supplying `Required=$true` remain accepted, but `Required=$false` is rejected
before creating the run. Do not use an optional flag to hide a prerequisite or missing work.

| Situation | Assertion outcome |
|---|---|
| Executed and matches the expectation | `PASS`, supported by observed evidence. |
| Executed and contradicts the expectation | `FAIL`, with the supported cause and evidence. |
| A declared condition/prerequisite prevents execution or observation | `BLOCKED`, with the concrete condition and its evidence. |
| No usable observation was collected or the work is unfinished | `NOT-OBSERVED` / explicit incomplete coverage; not a product failure. |

All assertions remain visible when another assertion fails or a condition is unsatisfied.
Record script/observer errors as execution errors, not invented product FAILs. Legacy
`Required=false` metadata can still be read in historical records, but never excludes an
assertion from the current item verdict, category or coverage calculation, including when
continuing an older run. Existing archived reports and inventory bytes are not rewritten.
Structured projections retain the historical field (defaulting to `true` when absent) for
consumer compatibility only; new callers and human reports offer no optional/required choice.

## Automatically record every winapp call

`Invoke-PtWinApp` in `pt-desktop.ps1` already integrates the recorder. Pass arguments
**after** `winapp ui`: `@('inspect','--depth','8','-w',"$hwnd",'--json')`, not
`@('ui','inspect',...)`. It records the exact command, loaded wrapper implementation,
arguments and raw output before returning or rethrowing. `-SkipRecording` is internal:
it prevents only
the wrapper's recursive self-call; **do not clear ambient context** while a helper runs.
Consequently nested discovery, list-windows, readiness, internal inspect probes and failed
winapp calls each get their own command row/source/output files. An outer script alone
is insufficient. Do not call the native `winapp` executable directly during a recorded run.
This recorder cannot intercept arbitrary native calls, another process/runspace, or
uninstrumented legacy helpers; route those through the wrapper or explicit steps.

Use non-item contexts for bootstrap and cleanup too:

```powershell
$preflight = Start-PtVerificationAttempt -Run $run -Context Preflight `
    -Kind Normal -Name 'Environment and input discovery' -Activate
# Invoke-PtWinApp calls, including those inside helpers, are now recorded automatically.
# Record non-winapp probes with Invoke-PtVerificationStep as well.
Stop-PtVerificationAttempt -Attempt $preflight -Reason 'Preflight probes recorded'
```

`-ScriptFile` runs in a new PowerShell script scope. Load the required helper functions
once in the caller: the Named Event catalog no longer depends on caller `$script:` data,
and each recorded step binds its attempt across nested script invocations. Re-loading
helpers or manually setting the attempt inside every script is unnecessary. This is
runspace-local state, not cross-process persistence; a new PowerShell process still needs
normal initialization. File paths resolve against the caller's PowerShell location.
`$PSScriptRoot`, `$PSCommandPath` and `$MyInvocation.MyCommand.Path` refer to the original
script, so sibling scripts and fixture files resolve normally. The recorder does not change
the caller's working directory.

Script/implementation sources are stored under `sources\<SHA256>\executed.ps1` or
`implementation.ps1` and referenced by every producing step. Reuse saves copies, not
history: commands, arguments and output streams remain per-step. A shared source is
checked before reuse and again at final validation. Immediately before file execution,
the recorder opens the original source read-only, excludes writers/deletion for that call,
and verifies that its bytes still match the snapshot. A mismatch stops before executing
the script and records `ActionStarted=false`; the read lease is released in `finally`.
The original absolute path is recorded as the step's `ScriptFile`. Dependencies are not
automatically frozen: include the sibling scripts/helpers and fixtures actually used in
the input snapshots. Source reuse never converts another attempt's observation artifact
into fresh evidence.

Run/attempt objects passed as callback arguments are recorded as explicit
`VerificationRun`/`VerificationAttempt` identities, not recursive copies of their mutable
event/review caches, including inside arrays, dictionaries and custom-object properties.
Scriptblock arguments retain their text as `RecordedType=ScriptBlock`, without serializing
runspace state. The callback still receives the original objects. Other argument values
retain empty/false/zero/null and collection shape; cycles outside recognized handles and
unsupported JSON depth throw before execution. Refer to the journal for the state at that
step's sequence. Wrappers must pass actual arguments to `Invoke-PtVerificationStep`, never
embed serialized callback state into `Command` to bypass this boundary.

The recorder accepts actual `Format-Table`/`Format-List` streams from the diagnostic
without an `Out-String` workaround. It renders formatting packets through one stateful
pipeline while retaining their serialized data and returning the original output objects.
Use caller-side `Out-String` only when the caller intentionally wants text.

Record meaningful names, exact commands with resolved arguments, and actual probe output
(including admin/runner/settings/desktop evidence required by the reporting format).
Do not reconstruct missing commands from memory afterward. Prefer parameterized `-Action`
and `-ArgumentList` to reliance on caller-local variables. `-Implementation` captures the
loaded helper function body; initial helper snapshots alone do not identify a later edited
or reloaded implementation.

## Evidence and explicit observations

Keep `Actual` and reviewed assertion `Reason` within **4096 UTF-8 bytes**. Oversized
values throw before the observation/judgment is appended; they are never silently
shortened. Write the fact relevant to the assertion, not an entire serialized UIA tree.
Use an existing registered evidence file, or let the helper retain full detail:

```powershell
$sequence = Add-PtVerificationObservation -Attempt $attempt -AssertionId content `
    -Actual 'The realized list contains the two expected rows.' -Detail $rawInspectText
```

String detail is stored byte-for-byte as UTF-8 text; object detail is JSON with explicit
serialization-depth failure handling. The resulting artifact is registered in the same
attempt and attached to the observation. It is not another product judgment. Prefer the
original single tree over a flattened array whose nodes still contain nested children.
Old archived observations are read unchanged; this limit applies only to new writes.

Allocate screenshot/video destinations before capture. Register finalized evidence immediately,
never overwrite a sealed artifact. Visual evidence must be associated with its producing step:
registration inside an action uses that step automatically; registration afterward uses
the attempt's `LastStepId` explicitly.

Output reservations still require safe logical names. Imported files may have real Windows
basenames such as `+Package.en-US.yml` or a long generated `.png.state.json` suffix:
the recorder chooses a bounded ASCII storage alias, keeps `OriginalName` in the sealed
reference, and copies bytes without renaming the source. Long names retain a name hash and
short extension. Use `-Name 'token-fixture.yml'` for an explicit import alias; traversal and
device names remain invalid aliases. Choose a reserved output's name when allocating it,
not when sealing it. An unchanged same-attempt file reuses the first sealed reference, including
its original metadata. Changed bytes under a sealed path are still an error. An external source
that changes gets a new immutable copy. Cross-attempt reuse links the original file with
`OriginAttemptId`, `OriginStepId` and `ReferenceOnly=true`; it is historical/contextual evidence,
not proof that a new Normal path ran. Never make temporary copies to erase that provenance.

```powershell
$attempt = Start-PtVerificationAttempt -Run $run -ItemId L1 -Kind Normal `
    -Name 'Normal reopen without recovery' -Activate
$imagePath = New-PtVerificationArtifactPath -Attempt $attempt -Name 'opened.png'
$quotedImagePath = $imagePath.Replace("'", "''")
Invoke-PtVerificationStep -Attempt $attempt -Name 'Passive observation' `
    -Command "Save-PtPassiveScreenshot -Path '$quotedImagePath' -Observe { (Get-PtNativeWindow -Hwnd $hwnd).Visible }" `
    -Implementation ${function:Save-PtPassiveScreenshot} -ArgumentList @($imagePath,$hwnd) -Action {
        param($capturePath, $targetHwnd)
        Save-PtPassiveScreenshot -Path $capturePath -Observe {
            (Get-PtNativeWindow -Hwnd $targetHwnd).Visible
        }
    } | Out-Null
$image = Add-PtVerificationArtifact -Attempt $attempt -Path $imagePath `
    -Kind Screenshot -Description 'Describe the behavior actually visible' `
    -StepId $attempt.LastStepId
Add-PtVerificationArtifact -Attempt $attempt -Path "$imagePath.state.json" `
    -Kind Evidence -Description 'Capture before/after state comparison' `
    -StepId $attempt.LastStepId | Out-Null

# Only after inspecting the capture and corresponding behavior:
Add-PtVerificationAssertion -Attempt $attempt -AssertionId opens -Verdict PASS `
    -Category 'Normal reopen + inspected screenshot' `
    -Reason $observedOpeningReason -Evidence @($image)
# Record content separately. If not observed:
Add-PtVerificationAssertion -Attempt $attempt -AssertionId content `
    -Verdict NOT-OBSERVED -Category not-observed -Reason $specificCoverageGap
Stop-PtVerificationAttempt -Attempt $attempt -Reason 'Opening observed; content remains unobserved'
Complete-PtVerificationItem -Run $run -ItemId L1 -Reason 'Partial coverage; cannot pass'
```

PASS requires explicit evidence; user-visible PASS additionally requires a Normal-path
`Screenshot` (PNG/JPEG) or `Video` (finalized MP4) reference attached to a completed producing
step and a PASS observation. Video alone is sufficient; an extra still is not mandatory.
These are the underlying behavior gates. New Scenario B runs additionally enforce the
[video plan](#video-first-scenario-b-plan): screenshots alone do not satisfy Required flows.
Video coverage can also demonstrate a reviewed FAIL; Produced is not a product verdict.
Image header and MP4 box checks reject malformed containers, but do not decode media or
judge behavior. Review playback, actual frames, timing and independent observations.
Use `-Synthetic` for generated fixtures; synthetic and history-only media cannot establish
fresh product coverage. Existing MP4s registered only as `Evidence` are not retroactively relabeled.
See [PR visual evidence](visual-evidence.md) for a video/bundle registration example.

Frame bundles must retain directory relationships. Use `Add-PtVerificationArtifactBundle`
after the recorder finishes, then validate index references against its returned `Files`.
Each file at the returned `Path` is covered by ordinary archive hashing, including after a move.
The helper preserves bytes and paths; it does not interpret arbitrary manifests or validate
their semantic references. Do not individually import a bundle into unrelated filename aliases.
Synthetic images cannot satisfy a user-visible product PASS; they only exercise that gate
in `InfrastructureAcceptance`, conspicuously labeled as **not product signoff**.

Allowed observation taxonomy:

| Verdict | Category |
|---|---|
| PASS | Nonempty verification method, as in the reporting format; no PASS subtype. |
| FAIL | `product`, `checklist-stale`, `checklist-ambiguous` only. |
| BLOCKED | `BLK-ENV`, `BLK-HARDWARE`, `BLK-DRAG-REQUIRED`, `BLK-DESTRUCTIVE`, `BLK-VISUAL-RENDER`, `BLK-OVERLAY-INPUT-BLOCK`, `BLK-EXTERNAL-APP`, `BLK-INFRASTRUCTURE`, `BLK-INCOMPLETE`. The last is a coverage gap, not an environment or product diagnosis. |
| NOT-OBSERVED | `not-observed`, with a specific reason. This is child coverage, not a new product verdict. |

Unfinished inventory is reported as item **BLOCKED / BLK-INCOMPLETE**. Script/command
errors are execution **Error / BLK-INFRASTRUCTURE**, never inferred product FAILs.
For an explicitly dispositioned unfinished subcase, both forms below are accepted and
withhold item approval. They preserve the supplied child status rather than converting
missing work into an infrastructure failure:

```powershell
Add-PtVerificationAssertion -Attempt $attempt -AssertionId customBinding `
    -Verdict NOT-OBSERVED -Category not-observed -Reason 'The custom-binding subcase was not executed.'
Add-PtVerificationAssertion -Attempt $attempt -AssertionId restartPersistence `
    -Verdict BLOCKED -Category BLK-INCOMPLETE -Reason 'Restart persistence remains unfinished.'
```

For several children with **no existing observation or judgment**, use the collection-safe
recording helper, not a run-local callback loop:

```powershell
$missing = @(
    @{Id='launch';Verdict='BLOCKED';Category='BLK-ENV';Reason='Authorized elevation is unavailable.'},
    @{Id='token';Verdict='BLOCKED';Category='BLK-ENV';Reason='No elevated editor was launched.'}
)
Add-PtVerificationDispositions -Run $run -ItemId $itemId -Dispositions $missing `
    -EvidencePaths @($recordedPrerequisitePath) | Out-Null
```

It validates the entire batch, records every row in a real step, and refuses to overwrite
existing evidence or invent PASS/FAIL. Review observed children through their producing
attempt instead. Passing `-ArgumentList @(@($missing))` to `param($attempt,$records)` does
**not** preserve a list as one argument: it binds the first row and leaves the others in
`$args`. For other collection callbacks, use a single named packet object with a collection
property, and read that property inside the callback.

`BLK-INFRASTRUCTURE` records an execution obstacle; it is not proof of its cause.
Separate the diagnosis in the reason/evidence: a proven driver/selector/recorder mistake
is a test bug, a missing required external condition is an infrastructure issue, and an
unexplained observation error remains untriaged. Only trustworthy contrary product
observations justify `FAIL/product`. Do not call an unexecuted subcase a failed test.

Valid Normal product/checklist failures remain failures even if another attempt passes.
Diagnostic recovery cannot replace Normal behavior. A product/checklist change belongs to a
new run with new inputs; a faulty observer or mistaken judgment does not require repeating
unrelated items.

For a demonstrated observation/judgment error, reopen only the affected completed item with
`Reopen-PtVerificationItem`. Repeat the affected assertions in a fresh Normal attempt, register
evidence explaining why the old observation was invalid, then use
`Invalidate-PtVerificationAssertion -Sequence <old-judgment-sequence>` with an explicit cause
and reason. All original data/judgments and the correction remain in the journal/details.
Invalidation never grants PASS or revives an older PASS for the corrected assertion:
record its replacement Normal observation/judgment. Unrelated valid assertions keep their
results; the item must still satisfy every assertion and its screenshot-or-video gate.
Diagnostic evidence, another item's evidence and
ReferenceOnly imports cannot justify invalidation. Do not misuse InvalidObservation to
discard an inconvenient real failure; inspect the original observation against the correction
evidence. Frozen archives remain immutable.

Driver errors are different: stop the failed attempt with its reason, repair the driver,
then start a new **Normal** attempt for the affected coverage. Results are selected per
assertion, from the latest Normal attempt that observed or corrected that assertion.
A partial attempt does not clear other assertions. A later BLOCKED/NOT-OBSERVED replaces
that assertion's earlier PASS; a pending raw observation needs review and remains visible
even after an unrelated continuation. Delayed review of an old attempt cannot replace
newer evidence. Valid failures still remain until an evidence-backed correction.

The result and incremental review retain each assertion's `AttemptId`, judgment `Sequence`
and `ObservationSequence`; the human report links to that origin. Use distinct assertion
IDs for distinct expected configurations, rather than mixing incompatible observations
under one ID. Changed product bits or checklist expectations require new run inputs.
Earlier closed driver failures and diagnostic probe errors remain in the report but do
not permanently block a successful Normal rerun. Open attempts, interrupted steps and
unresolved latest-Normal errors still withhold signoff.

For operation/error history and paired cleanup across scripts/items, use the
[operation boundary](operation-boundaries.md) rather than writing a retry/cleanup wrapper
inside each run. It neither retries nor invents another entry path or product verdict.

```powershell
$case = Invoke-PtVerificationCase -Run $run -ItemId L1 -Name 'Observe the shared host' `
    -Stage Observe -Command 'Run supplied observation helper' `
    -ArgumentList @($target) -Action {
        param($attempt,$trackedTarget)
        # Use the fixed driver and record concise facts/evidence here.
    } -CleanupArgumentList @($baseline) -Cleanup {
        param($capturedBaseline)
        # Restore the specifically owned state even if the action failed.
    }
```

New callers omit `OperationKey`: each operation has its own invocation ID.
The old key is accepted only as a historical label, never as an execution gate.
The old `MaxFailures`/`MaxRecoverySeconds` parameters warn and are ignored, including
when continuing an old unsealed run. Old policies/rejections remain visible without
controlling new actions or rewriting archives. Cleanup has separate arguments and runs
on action/recording failure; an action returning successfully never proves restoration.

The fixed report includes an operation-status/event table in `details.md` and a short
link in `report.html`. A pending or possibly executed invocation with missing completion
evidence withholds signoff, but never locks other invocations by label. A known
pre-execution error does not become an unknown action. A completed driver error does not
prove other operations unavailable; record the actual affected coverage rather than
automatically marking every item.

## Cleanup, failure handling and final export

### Statistics before final sealing

The executing agent performs Task 1 (verification and cleanup), then Task 2 (statistics,
report and retrospective) in the same session. Fix the Task 1 session-log event/time cutoff
before extracting statistics; the ongoing session does not need to end. Follow the
[counting, attribution and duration rules](reporting-format.md#agent-origin-execution-statistics).
Use the [actual log schemas and timezone-safe parsing examples](reporting-format.md#log-schemas-and-timezone-safe-parsing),
then check known tool-call IDs and reconcile the per-case/non-case counts before publishing.
The complete verification journal still records internal operations for behavioral evidence.
Group agent requests by actual tool type; use outer case steps for driver durations/errors,
without adding nested calls or loops to either workload counts or duration sums.

For the common template, supply `-Report` with the statistics extraction/registration action.
This callback runs after the cleanup attempt, including on a failed run, and before final
sealing. It receives a reporting-only Diagnostic attempt. Explicitly report partial data
if execution was interrupted. Do not drive the product or repeat cleanup inside it.
For a manual recorder lifecycle, create the equivalent Diagnostic attempt only after
actual cleanup. Never attach statistics by creating another Cleanup context.
Use `Invoke-PtVerificationCase -Context Diagnostic -Kind Diagnostic -ScriptFile $reportScript`
with a real `-Name` and `-Command`; the script receives the attempt and performs extraction
and registration. The template's `-Report` callback already provides that recorded step.
Do not separately start/stop an empty "source" or "statistics" attempt merely to attach files:
artifact registration alone is not an executed command/probe and correctly withholds signoff.
Attach source material inside the actual producing/reporting step instead. Existing empty
attempts remain history; do not add fake no-op steps or weaken the completeness gate.

After extraction, register the **sanitized** JSON within that reporting attempt:

```powershell
# Inside the Report callback, whose first argument is $attempt:
Add-PtVerificationArtifact -Attempt $attempt -Path $statisticsJsonPath `
    -Name statistics.json -Kind Evidence -Description 'Agent tool distribution, case execution metrics, source ranges and limitations'
```

That `-Name` form imports an external file. If `statisticsJsonPath` was already returned by
`New-PtVerificationArtifactPath -Attempt $attempt -Name statistics.json`, register that exact
reserved path **without `-Name`**; do not allocate or alias a second artifact.

The caller's extraction action creates this file from its accessible logs. There is no
automatic session-log collector hidden in the template or renderer. When logs or attribution
are unavailable, still supply a statistics artifact with null values and concrete limitations,
not invented zeros. Avoid storing raw prompts, command arguments, environment values or
session-log payloads in the report. Record the extraction code as ordinary execution source.
Execute an external extractor with `Invoke-PtVerificationStep -ScriptFile`, or register its
exact source as evidence; a recorded wrapper alone does not freeze the called script.
`Get-PtReportState` loads the latest registered statistics JSON with hash/run-ID validation;
exported `results.json` includes that data as `ExecutionStatistics`. The pure compact renderer
uses it to put module totals, tool distribution and case tables **inside `report.html`**,
under expandable Execution statistics.
A separate `statistics.md` is unnecessary. Normal archive validation covers both the JSON
artifact and report bytes; earlier sealed reports are not retroactively edited.

Use the measured data to prepare the retrospective, then call the existing final exporter.
Missing statistics are a reporting limitation, not a new product assertion.
Artifact/link validation proves packaging, not that the counts are correct. A zero total
contradicting a known controller launch must be diagnosed or marked unavailable.

### Actual restoration and export

Record baseline/restoration comparisons from the paired-state helpers as artifacts in a
Normal Cleanup context. A cleanup function returning successfully is not restoration
evidence. The receipt must explicitly describe the mutations and matching restore results;
for no mutations, attach a baseline comparison proving that claim. Every final Normal
Cleanup attempt must cover the complete mutation scope, not only the last repaired
resource. Missing receipts, any unsuccessful current receipt, an unfinished attempt or
current cleanup errors still withhold signoff. The recorder does not restore state itself
or infer which mutations an uninstrumented helper made.
After a cleanup failure, a new Normal Cleanup attempt must supply its own fresh successful
restoration evidence for that complete scope. Earlier PASS/FAIL/BLOCKED receipts remain
history; they neither prove the final state nor permanently veto a verified recovery.
Importing an earlier receipt as ReferenceOnly cannot establish a fresh restoration PASS.

Preserve the root exception across cleanup **and recording** errors:

```powershell
$rootError = $null
try {
    # Recorded driving and observations.
} catch {
    $rootError = $_
} finally {
    try {
        # Start a Normal Cleanup context; perform paired restoration in recorded steps.
        # Register restoration artifacts, Add-PtVerificationRestoration, stop the context.
    } catch {
        if ($rootError) {
            $rootError.Exception.Data['CleanupFailure'] = $_.Exception.Message
            [Console]::Error.WriteLine("Cleanup failed: $($_.Exception.Message)")
        } else { $rootError = $_ }
    }
    Set-PtActiveVerificationAttempt -Attempt $null
}
# Export even on failure, without inventing observations or successful restoration.
try { $partial = Export-PtVerificationReport -Run $run }
catch {
    if (-not $rootError) { throw }
    $rootError.Exception.Data['ReportFailure'] = $_.Exception.Message
    [Console]::Error.WriteLine("Report failed: $($_.Exception.Message)")
}
if ($rootError) { throw $rootError }
```

`Invoke-PtVerificationStep` makes nonterminating errors terminating and records before
rethrowing. Native failures must throw (the winapp wrapper already does); on runtimes
supporting it, the step also enables `PSNativeCommandUseErrorActionPreference`. On older
PowerShell 7 runtimes, explicitly check native `$LASTEXITCODE` in custom actions.
Use synchronous actions; do not launch unawaited child work. Avoid passing secrets:
commands, arguments, streams, source text and exception details are intentionally retained.

For normal completion, supply actual retrospective rows with `Friction`, `Source`,
`Severity`, `Cost`, `SuggestedFix` per reporting-format section G, or explicitly
`-NoFriction`. Do not default to a frictionless claim. Complete every item and stop every
attempt before finalization. Finalizing incomplete/failed coverage is permitted, but
signoff remains **WITHHELD**. Signoff is also withheld for unresolved command errors, pending artifacts,
missing recorded preflight, cleanup failure, and interrupted steps/attempts.
Non-passing Diagnostic observations also withhold overall signoff even when all Normal
observations passed; they remain separate from the Normal item verdict.

```powershell
$export = Complete-PtVerificationRun -Run $run -Retrospective $frictionRows
Test-PtVerificationArchive -Workspace $run.Workspace
# Move the entire folder using the parent's archive workflow; do not merge/overwrite archives.
Test-PtVerificationArchive -Workspace $movedWorkspace
```

## On-disk contract and limitations

`run.json` is the mandatory verbatim inventory/metadata. `inputs\` contains byte snapshots.
`events.jsonl` contains append-only, sequenced, hash-chained event envelopes with run,
item/attempt/step IDs, phase, timestamps, command, duration, errors and artifact references.
`DurationMs` spans start/end; `ActionDurationMs` separately measures the invoked action,
excluding source preparation and completion hashing.
Each `StepStarted` is durable before executing the action; absent `StepEnded` is visibly
**INCOMPLETE**, with null end/duration, not silently omitted. After interruption, reopen
the run and export it; do not fabricate completion of the lost attempt.

UUID attempt/step/artifact paths prevent friendly-name collisions. Each step retains
`command.txt`, `executed.ps1`, `arguments.json`, optional `implementation.ps1`,
`stdout.txt`, `streams.jsonl` and `error.txt`. String stdout is retained without newline
rewriting; `streams.jsonl` preserves record boundaries/type/stream for multiple outputs.
Non-string objects use PowerShell's textual representation for the raw log, while the
wrapper returns the original objects. Binary commands need an explicit binary output
file registered as evidence, not a PowerShell text pipeline.
For PowerShell formatting packets, `streams.jsonl` retains CLIXML in `Text` with the original
packet type; `stdout.txt` contains the rendered table/list. Formatting does not replace
ordinary return objects with strings, and caller context is restored on exceptions too.

Markdown uses encoded code spans for unsafe command characters and `<br>` for line
breaks; its adjacent raw-command link is authoritative for exact copy/paste. Long scripts
link their snapshots in `details.md`. `report.html` is the primary review view: every item and
child remains visible, with key evidence and a link to the complete trace. `results.json`
retains exact unescaped strings and every observation,
including unobserved children of a failed item. The fixed report is rendered from records,
not a new per-run generator. No raw inspect dumps are stuffed into Markdown.

`artifact-manifest.json` hashes inputs, evidence, source/output files, the journal, report, details
and results; it never hashes itself or other hash-dependent manifests. A partial export
has unique root filenames and its own journal snapshot, so later journal appends do not
invalidate it. Unsealed interrupted outputs are labeled as such and never become PASS
evidence. Do not export while an action is still writing its outputs. All evidence links
are relative to the workspace, so moving the whole folder preserves them.
Validation with a partial manifest reads only that manifest's frozen journal; later corruption
or loss of the live journal does not invalidate an intact partial export.

Exports/finalization reject missing or changed referenced files. Existing raw records
remain intact, and a unique `export-failure-*.txt` or `finalization-failure-*.txt` preserves
the failure when storage is writable. Secondary recording failures are attached to the
original exception and surfaced, never substituted for it. Final output files are
create-new only; a report without its valid manifest is **not** a completed deliverable.

Hashes detect accidental corruption, not malicious rewriting of both files and hashes;
this is not a signed audit ledger. Do not concurrently write a workspace from multiple
handles/processes, edit sealed evidence, resume a completed item, or use the ambient
context across runspaces. `-ScriptFile` preserves the original script path and locks only
that source file against changes during execution; it does not isolate dependency files
or prevent the script itself from changing application state. Unknown/unrecorded external
commands cannot be recovered automatically.
The live single-writer handle caches already-parsed events and detects journal size/time
changes. Export and archive validation always bypass that cache and replay every event/hash.

## Offline acceptance

No Pester, installs, desktop session, PowerToys process or settings access is required.
The standalone script creates only its own named workspace and preserves it as evidence:

```powershell
pwsh -NoProfile -File "$skill\scripts\tests\Test-PtVerificationReport.ps1" `
    -Workspace "$env:TEMP\pt-report-acceptance-$([Guid]::NewGuid().ToString('N'))"
pwsh -NoProfile -File "$skill\scripts\tests\Test-PtInvocationContracts.ps1"
```

The fixtures include a clearly synthetic PNG, mixed verdicts, interrupted child PowerShell,
throw/rethrow and recorder-finally failures, nested fake winapp discovery/probes, script
revisions, corrupt evidence/journals, Markdown/Unicode, input edits and moved archives.
Expected injected errors/warnings are recorded; the script fails immediately on an
unexpected result and writes `acceptance-results.json`. It never runs historical scripts.
The invocation-contract suite additionally exercises grouped formatting, the documented
read-only preflight, inherited helpers in an original-path recorded script, a uniquely owned local kernel
event, real CLI help with an empty argument, and module-style evidence names. It does not
signal PowerToys events or drive product UI.
