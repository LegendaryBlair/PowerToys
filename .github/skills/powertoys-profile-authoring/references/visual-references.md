# Visual evidence and capture boundaries

Keep screenshots, recordings, frame bundles and sidecars in the **private run archive**.
Write durable visual landmarks and observation methods in the profile. Do not create
static galleries, a visual index or a per-module asset directory as an authoring output.
An approved image is not a prerequisite for testing an unambiguous claim.

## Choose evidence for the claim

| Claim | Suitable evidence | Not enough by itself |
|---|---|---|
| Selection, focus or navigation | Current scoped UIA properties and destination window identity | An input call returned successfully |
| Visible glyph, color, clipping or layout | Inspect actual pixels at the relevant scale; use lossless native resolution for exact colors | Control bounds, accessible name or saved settings |
| Popup, overlay or held-key state | Passive capture with stable foreground, identity and visibility throughout the observation | An image after release or a capture that dismissed the surface |
| Timing or sequence | Correlated input and observation timestamps, frames or a native event timeline | One settled screenshot |
| Persistence | Compare saved values and behavior on the required ordinary reopen or restart path | The edit control still displays the value |

For Scenario A, collect the evidence the assertion needs, not a screenshot quota.
For Scenario B, use the pinned engine's `references\guides\visual-evidence.md`: freeze the
video plan, review actual recordings for visual claims and retain time ranges.
Document genuine exemptions or capture blockers. Screenshots and old clips cannot
replace required current video.

## Capture safely

1. Resolve current process and window identities, ownership, physical bounds, display
   scale and foreground. Prepare disposable content. Never adopt a borrowed surface
   as owned to satisfy a capture helper.
2. Check the candidate helper's required parameters. Prefer a scoped control or region.
   For transparent surfaces, use an owned opaque backdrop covering the entire crop.
   For example, `Save-PtSgEntryCapture` needs `-Region` and `-OpaqueBackgroundIdentity`
   in addition to the attempt, name, target probe and readiness check.
3. Check the scene before and after capture. Reject unrelated overlapping windows,
   out-of-bounds regions, identity changes or unexpected focus changes. Do not publish
   unsafe pixels, even as diagnostics. Preserve safe rejection details. Close unused
   artifact reservations only after the producing step stops.
4. For video, use the shared recorder with the pinned CLI. Confirm first-frame readiness
   before the action; a temporary MP4 only proves encoder setup. Stop in `finally` and
   check the completed media. Never repeat the action just to improve a capture.
5. If capture cannot be made safe, use a nonvisual observer only for claims it proves.
   Record the remaining gap and continue independent checks. A separate owned-window
   test can validate the crop helper, not the appearance of a borrowed product window.

## Review and retain

Inspect original pixels or frames, not just file existence. Record the assertion ID,
action, build, environment, region or time range, limitations and archive-relative
evidence link. Keep source hashes and original errors with the run. Do not expose
private backups, user documents, unrelated windows or clipboard contents.

Never turn an observed screenshot into the expected result merely because it repeats.
If reference creation or publication is separately requested, establish the independent
expectation, applicable build/theme/locale/DPI, approval and disclosure scope first.
Do not replace a prior reference to conceal a discrepancy.
