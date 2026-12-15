# Frozen module assertion inventories

Every supplied module checklist has a reviewed, versioned Scenario A inventory:

| Module | Revision | Scenarios | Required children |
|---|---|---|---|
| Advanced Paste | 2 | 29 | 32 |
| Always On Top | 5 | 16 | 56 |
| Awake | 6 | 15 | 43 |
| Color Picker | 5 | 13 | 20 |
| Crop And Lock | 4 | 9 | 10 |
| Environment Variables | 10 | 22 | 119 |
| FancyZones | 9 | 31 | 138 |
| File Locksmith | 7 | 10 | 10 |
| Hosts File Editor | 7 | 18 | 45 |
| Image Resizer | 2 | 12 | 18 |
| Keyboard Manager | 7 | 24 | 123 |
| New+ | 2 | 9 | 9 |
| Peek | 2 | 18 | 18 |
| Power Display | 4 | 34 | 137 |
| PowerRename | 3 | 16 | 17 |
| PowerToys Settings | 5 | 25 | 50 |
| Quick Accent | 5 | 18 | 56 |
| Registry Preview | 8 | 13 | 28 |
| Shortcut Guide | 5 | 17 | 90 |
| Text Extractor | 4 | 15 | 41 |
| Workspaces | 7 | 34 | 65 |
| ZoomIt | 4 | 36 | 36 |

`Import-PtAssertionInventory` validates schema, revision, source SHA256, scenario coverage,
IDs, nonempty descriptions and retention of named source assertions. The hash is over
UTF-8 checklist text with CRLF normalized to LF, not over a generated run script.
The loader never creates IDs based on a driver's grouping. The full source block remains
each scenario's description, including parameter matrices, setup and restoration requirements.

All current definitions are explicit `{Id, Description}` objects. Legacy string children
remain readable for recorded old inputs, but new checklists do not repeat the detailed child
list in Markdown. A child covering several required inputs passes only after **all** those
inputs are observed. Keep individual parameter observations even when they share one child.
`Sources` on new definitions retains original requirement aliases where supplied; it is
provenance, not a substitute for observing the described behavior.

Quick Accent revision 2 groups arrow/Space activation under `QA-ARROWS` and short-list
descriptions/overflow visibility under `QA-DESCRIPTIONS`, with 18 scenarios and all 57
original child IDs and descriptions retained. `PreviousScenarioIds` records both mappings.
Trigger paths and description-off/on observations for each list size remain independent.
Historical reports are unchanged.
Each conditional prerequisite is part of that child's Description, not an optional flag.
The source hash binds the complete input/Unicode matrices; the shared template requires
the original Items, ResourcePlan and CleanupPlan.

Settings revision 4 groups Home/Quick Access sorting under `SET-DASHBOARD-SORT` and
secondary-window return/lifetime under `SET-WHATS-NEW-ENTRY`. Their original children and
descriptions remain independent, including both sorting surfaces, distinct reopen boundaries,
Home/General entry origins and process lifetime. The standalone `SET-RESTART-MEDIUM` scenario
is covered by its retained child in `SET-LOCALIZATION`, where the actual language-change
Restart supplies the entry path. `PreviousScenarioIds` records all three mappings;
all 50 child IDs remain.
The diagnostic-package policy case now names the visible Diagnostic data/Generate package
controls and restores the original policy state, rather than requiring an unmanaged result.
Historical reports are unchanged.

Settings reports navigation details, all 12
attribution pages, opposite/live theme conditions, immediate update-check isolation and
shortcut-conflict startup as independent children. Static/reopened theme observations and
final restoration cannot replace live-window transitions or pre-cleanup isolation evidence.

Color Picker revision 2 and Shortcut Guide revision 2 move the original named expectations
into JSON without changing child IDs or scenario membership. Workspaces revision 2 merges
WS14/WS15 and WS17/WS18 under WS14 and WS17, retaining all 72 child IDs/descriptions.
`PreviousScenarioIds` records those two case mappings. Other scenario IDs are not renumbered.
The nine new inventories retain each original checkbox as a required child, including the
independent constituents of merged workflows. Their initial counts are not comparable to
ad-hoc child groupings from earlier reports.

PowerRename revision 2 corrects unchanged Titlecase preview to an empty/no-op row.
File Locksmith revision 2 expects independently established locking PIDs rather than a
fixed installer process count. Shortcut Guide revision 3 expects the physical work-area
host rectangle, not full monitor bounds. Shortcut Guide revision 4 retires the clean-profile `L46` scenario (`L46.naming`,
`L46.disabled`, `L46.persistence`) and the standalone `SG-COMMAND-PALETTE` integration
scenario (`L47.command-palette`, `L47.disabled-palette`, `L47.reenable-palette`) from
module-only coverage, leaving 17 scenarios and 90 required assertions. Historical reports
remain unchanged.
File Locksmith revision 3 tests large-list scrolling only in non-elevated File Locksmith.
The shield-button transition remains covered by `FL-RESTART-ADMIN`.
File Locksmith revision 4 requires an elevated test shell for `FL-MEDIUM-VISIBILITY`.
File Locksmith itself remains non-elevated and scans the folder containing the verified elevated Runner.
Revision 5 permits a disposable non-elevated Runner to be closed during fixture setup when the authorized
final state is stopped. Cleanup closes the elevated Runner started by the test, not a pre-existing elevated Runner.
Revision 6 moves the [Runner fixture procedure](../modules/file-locksmith.md#elevated-runner-fixture)
to the module profile without changing the assertions or their admin requirements.

Environment Variables follows the Workspaces layout: functional prose cases in Markdown,
explicit child IDs/descriptions here. Revision 3 changes presentation and order only:
all 29 scenario IDs, 135 child IDs and their expectations are retained from revision 2,
without Markdown label wrappers in child descriptions. The shared input table in the
checklist defines P01/P02/P04 matrix rows; each surface/input still needs an observation.
Non-admin/System input scopes and originally-absent/existing-value applied edits remain
separate. Historical reports are not relabeled or rescored.

The 72/96 counts are the first **checked-in mapping revision**, not inferred loss/improvement
relative to the old run-local 120/103/115 child groupings. Historical archives remain unchanged.
Compare old/new requirements by source text and actual observations, not child count or
ordinal correspondence. No old verdict/evidence is copied into the new inventories.

Keyboard Manager retains the classic editor's Type/hold-Enter/hold-Esc
conditions separately from the unified new editor. Its remapping matrices retain
tap/hold and modifier-release-order requirements; additional app, elevation, locale,
DSC and diagnostic conditions are not implied by a bounded ordinary-key run.
Revision 2 preserves all 135 IDs/descriptions and removes an unnecessary clipboard-backup
prerequisite only for builds independently established to insert text directly.
Actual paste and clipboard-based text paths still require complete preservation.
Revision 7 retires `KM-ALTGR` (`ctrl-release`, `shortcut`, `character`),
`KM-EDITOR-MODES.{missing,explicit-false}`, `KM-APP-SCOPE.code`, `KM-APPEARANCE.localization`,
and `KM-DSC.{replace,reload}` (9 blocked assertions), leaving 24 scenarios and 123 required
assertions. Historical archives remain unchanged.

```powershell
$inventory = Import-PtAssertionInventory `
    -InventoryPath "$skill\references\assertion-inventories\workspaces.json" `
    -ChecklistPath "$skill\references\release-checklist\workspaces.md"
$items = $inventory.Items
# Pass Items to the existing run/template; record both input files.
```

Power Display revision 1 derives its 33 scenarios and 138 children from included merged
PR claims, not a missing release-baseline section. Hardware, recovery, migration,
policy and elevated conditions remain separate from bounded flyout/CLI discovery.
The inventory does not include unshipped VCP restrictions, the reverted diagnostics-copy
button or a proposed Command Palette integration. See the [fixture boundaries](../power-display-fixtures.md).
Revision 2 retains those IDs and memberships, adds fixed condition tables, and makes
single-monitor selector precedence and differential startup observations explicit.
Confirmed power-off writes remain in `PD-CLI-WRITE.set`; `power-guard` separately covers
the confirmation rejection. JSON placement and malformed-input rows are distinguished.
These source-aligned clarifications apply only to new inputs; historical results are unchanged.

FancyZones revision 2 groups creation/geometry/commit checks under `FZ-CREATE`, drag activation
and display under `FZ-DRAG`, history/unsnap under `FZ-HISTORY`, window reopening/active-monitor
placement under `FZ-LAST-ZONE`, and wheel/indicator checks under `FZ-WHEEL`.
`PreviousScenarioIds` records all five mappings. All 171 original child IDs and descriptions
remain unchanged; the 42 former scenarios become 35 shared-fixture workflows. Revision 5 moved
2-monitor assertions into a dedicated `### Multi-monitor (2+ displays)` subsection; revision 6
consolidates those 8 multi-monitor items (21 assertions) into 3 high-signal scenarios
(`FZ-MM-LAYOUTS`, `FZ-MM-NAVIGATION`, `FZ-ROTATION`, 10 assertions) and retires low-value/redundant
multi-monitor permutations (`FZ-HISTORY.monitors`, `FZ-LAST-ZONE.both-monitors`,
`FZ-LAST-ZONE.unsnapped-desktop`, `FZ-ACTIVE-MONITOR.same/other-monitor/other-desktop`,
`FZ-ROTATION.binding`). Revision 7 retires `FZ-DIAGNOSTICS` (`telemetry`, `logs`, `shutdown`)
and `FZ-RESET` (`lock`, `reboot`, `defaults`). Revision 8 retires the two superseded legacy
spec assertions (`FZ-INDEX.legacy-boundary` and `FZ-QUICK.legacy-digit`). Revision 9 retires
unattended-host-incompatible and low-value checks (`FZ-WHEEL.too-few`, `FZ-CLI-READ.localized`,
`FZ-LOCALIZATION`, `FZ-RECOVERY.{rdp,wake,unlock}`, `FZ-DISPLAY`, `FZ-LAYOUT.fit`, and
`FZ-LAST-ZONE.vscode-menu`), leaving 31 scenarios and 138 required assertions. Share an action's
observations only when initial state and parameters match; no condition or commit boundary is
removed, and no new Cartesian product is implied. Historical reports keep their original mappings.

FancyZones retains both editor and runtime requirements, including the repeated spanning-off/on
conditions in 73 children. Children with direction, locale, layout-type or input matrices require
each described condition, not one representative observation. Legacy bare-digit quick switching,
index-boundary wording and separate-monitor assertions under a combined work area retain explicit
specification/applicability questions rather than silently changing the baseline. Its inventory
does not certify those questions resolved or the full conditional scope executable.

Always On Top retains ordinary pin/border behavior separately from opacity, system-menu,
audio, Game Mode, virtual-desktop and conditional release-integration observations.
Revision 2 removes the exact fresh-profile thickness assertion `AOT-DEFAULTS.fresh`;
`AOT-DEFAULTS.existing` retains user-configured thickness persistence under the same scenario ID.
Revision 3 removes `AOT-TELEMETRY` and its sole event-collection assertion from the module UX
checklist; telemetry instrumentation belongs in targeted integration coverage.
Revision 4 removes `AOT-CMDPAL` and its four Command Palette integration assertions from
AOT's module-only scope; this does not establish that the removed integration checks passed.
Earlier execution inventories remain historical; a reassessment must identify the corrected
checklist and retained evidence rather than claim new runtime execution.

Awake retains the vague release-baseline exploration separately from concrete shipped
mode, tray, CLI and integration claims. Real lock/resume, power-source, policy, telemetry,
OS-servicing and failure-injection conditions remain conditional, not silently optional.
An inventory is not proof that those fixtures or the profile are execution-ready.
Revision 2 clarifies the disabled-Settings reload conflict and its cleanup prerequisite;
all 50 child IDs and expectations remain unchanged. Earlier archives retain revision 1.

Registry Preview retains the full editor/Settings release section, its Registry Editor
export/import fixture and cross-cutting localization/diagnostic conditions. Title/theme,
clean-install and guarded-teardown claims are separate children.
The effective-default association expectation is retained pending specification review;
OpenWith registration alone cannot satisfy it. Conditional matrices and inventory
availability do not establish execution readiness.
Revision 2 clarifies that the live caption-button check changes Windows default app mode,
not PowerToys Settings' own theme. All 19 scenario IDs, 39 child IDs, descriptions and
memberships remain unchanged, including effective-default and conditional expectations.
The updated source hash applies only to new inputs; historical revision-1 inventories,
reports and cumulative results are not rewritten or rescored.

Hosts File Editor retains live-file and external-editor observations separately,
ordinary/elevated entry paths, startup warning choices, filtering, additional content
and isolated backup-retention policies. Language, startup and shared Settings conditions
remain explicit. Its inventory does not grant permission to replace the system hosts file,
weaken permissions or modify unrelated mappings/backups.

Module-only scope retirement (Command Palette integration): Awake rev 3 (`AWAKE-CMDPAL`),
Color Picker rev 3 (`CP-CMDPAL` and the extension portion of `CP15`), Crop And Lock rev 2
(`CAL-CMDPAL-*`), Environment Variables rev 4 (`EV-CMDPAL`, `EV-CMDPAL-LOCALIZATION`),
FancyZones rev 3 (`FZ-CMDPAL`), Hosts File Editor rev 2 (`HFE-CMDPAL`, `HFE-CMDPAL-CUSTOM`,
`HFE-LOCALIZATION.extension`), Keyboard Manager rev 4 (`KM-ENTRY.cmdpal`, `KM-ENTRY.pin`),
Registry Preview rev 3 (`RP-CMDPAL`, `RP-CMDPAL-PIN`, `RP-CMDPAL-LOCALIZATION`),
Text Extractor rev 2 (`TE-CMDPAL`), Workspaces rev 3 (`WS38`, `WS39`, `WS05.disabled-palette`,
and Command Palette mention in `WS05.reenabled`) and ZoomIt rev 2 (`ZI-CMDPAL-*`) retire
Command Palette integration checks from module-only checklists, matching Always On Top rev 4
and Shortcut Guide rev 4. Historical archives remain unchanged; retiring these checks does
not establish that Command Palette integration passed.

Binary elevation metadata (`[ADMIN: COND]` retirement): all 21 checklists that previously
carried `[ADMIN: COND]` legends or scenarios now use strictly `[ADMIN: NO]` or
`[ADMIN: YES]` so an unattended run can skip elevated scenarios cleanly without partial
per-item skipping. Mixed scenarios were split into separate non-admin and elevated items
while preserving all 1,234 original assertion IDs and descriptions unchanged (`AOT-SOUND` /
`AOT-SOUND-FAILED`, `AWAKE-DIAGNOSTICS` / `AWAKE-POLICY`, `EV-CJK-STARTUP` /
`EV-CJK-STARTUP-ADMIN`, `EV-UTF8-STARTUP` / `EV-UTF8-STARTUP-ADMIN`, `HFE-LAUNCH` /
`HFE-LAUNCH-ADMIN`, `HFE-TITLE` / `HFE-TITLE-ADMIN`, `KM-APP-SCOPE` /
`KM-APP-SCOPE-ADMIN`, `KM-PROGRAM` / `KM-PROGRAM-ADMIN`, and `PD-PROFILE-ORDER` /
`PD-PROFILE-ORDER-ADMIN`); the remaining formerly-`COND` scenarios were reclassified to
`[ADMIN: NO]` or `[ADMIN: YES]`. Historical archives remain unchanged.

CJK startup retirement (pending dedicated CJK test environment): Environment Variables rev 6
retires `EV-CJK-STARTUP` (`EV-P09.cjk-normal`) and `EV-CJK-STARTUP-ADMIN` (`EV-P09.cjk-admin`),
Hosts File Editor rev 4 retires `HFE-TITLE.cjk-standard` and `HFE-TITLE.cjk-elevated`, and
Registry Preview rev 5 retires `RP-STARTUP.cjk`. Ordinary non-CJK startup title checks remain;
historical archives remain unchanged.

Clean-install disabled-default retirement (PR #47144 module-parity checks): Crop And Lock rev 4
(`CAL-CLEAN-DEFAULT`), Environment Variables rev 7 (`EV-CLEAN-INSTALL`), Hosts File Editor rev 5
(`HFE-FIRST-RUN`), Power Display rev 4 (`PD-ENABLE.default`), Registry Preview rev 6
(`RP-FIRST-RUN`), and Workspaces rev 5 (`WS06`) retire clean-install default-disabled first-run
checks from module-only checklists, matching Always On Top rev 2 and Shortcut Guide rev 4.
Historical archives remain unchanged.

Module telemetry retirement (Diagnostic Data Viewer checks): Environment Variables rev 8
(`EV-TELEMETRY`), Hosts File Editor rev 6 (`HFE-TELEMETRY`), Keyboard Manager rev 6
(`KM-TELEMETRY`), Registry Preview rev 7 (`RP-TELEMETRY`), and Text Extractor rev 4
(`TE-TELEMETRY`) retire module-level Diagnostic Data Viewer telemetry checks from module UX
checklists, matching Always On Top rev 3. Historical archives remain unchanged.

Non-English OS localization retirement (pending dedicated localized test environment):
Environment Variables rev 9 (`EV-LOCALIZATION`), Hosts File Editor rev 7 (`HFE-LOCALIZATION`),
and Registry Preview rev 8 (`RP-LOCALIZATION`) retire cross-cutting OS localization checks
from these three module checklists. Historical archives remain unchanged.

UTF-8 startup encoding retirement (covered by PR #50688 unit tests): Environment Variables
rev 10 retires `EV-UTF8-STARTUP` (`EV-P10.unicode-normal`) and `EV-UTF8-STARTUP-ADMIN`
(`EV-P10.unicode-admin`), since `WindowProcedureTests.cs` covers the Unicode WndProc and
localized title round-trips while ACP 65001 requires a system code-page change and reboot.
`EV-NOTIFICATIONS` remains in the module checklist; historical archives remain unchanged.

Color Picker rev 5 retires `CP-REFRESH-RATE` (`CP19`), `CP-LOCALIZATION` (`CP15`), and
`CP-ATTRIBUTION` (`CP24`), leaving 13 scenarios and 20 required assertions. Quick Accent
rev 5 retires `QA-RENDER-RTL` (leaving 18 scenarios and 56 required assertions) and updates
`QA-HOOKS` (`QA-HOOKS-KEYUP`, `QA-HOOKS-INJECTION`) to use `Show-PtDesktopFixture.ps1` and
`Invoke-PtQuickAccentLlKeyCapture`. Workspaces rev 7 aligns the checklist with the WinUI 3
migration (`#49077`, verified on `0.103.3431.0`): updates `WS11` to title-bar `AutoSuggestBox`
suggestions, `WS13` to editing-page `DeleteWorkspaceButton` + confirmation dialog, `WS16`/`WS27`
for removed card More/Cancel buttons, and `WS24` to title-bar `PART_BackButton`; retires the
removed WPF `WS14.menu-edit` and `WS25` (`WS25.breadcrumb`), leaving 34 scenarios and 65 required
assertions. Historical archives remain unchanged.

Awake rev 5 retires the contradictory `AWAKE-CLI-CONFIG.reload` assertion (Settings intentionally
disables Awake behavior controls whenever integrated Awake is off; `AWAKE-CLI-CONFIG.precedence`
remains) and the oracle-less `AWAKE-EXPLORATORY` stub (`AWAKE-EXPLORATORY.oracle`), leaving 16
scenarios and 45 required assertions. Awake rev 6 retires `AWAKE-DIAGNOSTICS`
(`AWAKE-DIAGNOSTICS.modes`, `AWAKE-DIAGNOSTICS.cli` Diagnostic Data Viewer telemetry checks,
matching the module telemetry retirement in AOT/EV/HFE/KM/RP/TE), leaving 15 scenarios and 43
required assertions. ZoomIt rev 4 updates `ZI-TRAY-ACTIONS` to expect the 6-item
hosted tray menu restored in `#51466` / `#51726` (`Settings`, `Break Timer`, `Draw`, `Zoom`,
`Record`, `Exit`, verified on `0.103.3431.0`) and replaces the hard-coded `v0.100` pin in
`ZI-STANDALONE` with the installed ZoomIt executable. Historical archives remain unchanged.

The thin template rejects different run-local Items for all 22 Scenario A modules
and snapshots both source files. Direct recorder callers must record both as inputs too.
Only Color Picker, Workspaces, Shortcut Guide, Environment Variables and Quick Accent currently require
the aligned `ResourcePlan`/`CleanupPlan` integration. Adding an inventory does not certify
another profile's ownership/restoration implementation or silently impose that adapter on it.
Change the mapping only through review: increment `Revision`, retain stable IDs where
meaning is unchanged, document semantic splits/merges, and update the source hash when
the checklist changes. Rebuilding an inventory to conceal missing coverage is not review.

`color-picker-cielab-fixture.json` supplies the independent CP16 near-gray input
`RGB(128,128,127)`. Its negative, greater-than-minus-half Lab `a` component rounds to
integer `0`, not `-0`; red/white-only samples cannot exercise that branch.
`Test-PtAssertionInventory.ps1` independently computes sRGB/D65 Lab to check the fixture
and checks deterministic IDs, counts, newline tolerance and invalid-input rejection.

Use the recorder's producing attempt and observation sequence for delayed review.
Inventories do not relax its cross-attempt evidence, diagnostic or archive-integrity gates.
