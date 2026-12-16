# Shortcut Guide - Calculator first-slot fixture

`scripts\pt-shortcut-guide-taskbar.ps1` opens one installed Windows Calculator window (no dummy app,
no pin/unpin, no Taskband registry writes, no Explorer restart). Its taskbar identity is
`Appid: Microsoft.WindowsCalculator_8wekyb3d8bbwe!App`; localized captions are not identifiers.
Calculator must be installed and have no existing open window; never close a user window.
Read [observation rules](../shortcut-guide.md#observation-rules) and
[fixtures and restoration](../shortcut-guide.md#fixtures-and-restoration).

## Public APIs

| API | Contract |
|---|---|
| `New-PtTaskbarFixture -Workspace` | Captures taskbar/pins/desktop baselines, opens one Calculator, tracks exact top-level `Identity` and `ContentProcess` separately (ignoring shared `ApplicationFrameHost`). |
| `Get-PtTaskbarSlots` | Direct read-only UIA observation of primary single-row horizontal taskbar slots (`Slot`, `AutomationId`, `AppId`, physical bounds/centers). |
| `Move-PtTaskbarFixtureToSlot -Fixture [-AppIndex 1] [-Slot 1] [-DragMethod Native]` | `Native` (default, 40-byte physical `SendInput` with 60-step verified delivery and pointer parking off-taskbar) or explicit `WinApp`. Moves only Calculator; already-correct placement is a no-op. |
| `Invoke-PtTaskbarSlot -Fixture [-Slot 1] [-WhileWindowsHeld] [-WindowsKey 0x5B] [-AllowedForegroundTarget <identity>]` | Sends only the digit when `-WhileWindowsHeld` is set; rejects already-foreground target, held modifiers/buttons, or foreign foreground. Returns observed facts, **not a product PASS**. |
| `Remove-PtTaskbarFixture -Fixture` or `-ReceiptPath` | Restores any pre-existing pinned Calculator slot, closes only the test-created HWND, restores conflict-free desktop/pointer, and runs `Assert-PtShortcutGuideTaskbarRestored`. |

## Setup, held Win+1, and guards

1. Choose a stable original foreground window that survives the entire scenario and cleanup
   (not a Settings window the scenario replaces).
2. Call `New-PtTaskbarFixture -Workspace $workspace`, then `Move-PtTaskbarFixtureToSlot -Fixture $fixture -Slot 1`.
   Observe `Get-PtTaskbarSlots`: Calculator must be slot 1 (excluding Start/Search), with at least
   two other existing app slots present (never move or close foreign apps).
3. Before and after dragging, the foreign app set and relative order must match the baseline;
   persistent conflicts fail closed without adopting a new baseline. Only a fully exposed,
   single-row horizontal primary taskbar is supported (no auto-hide/overflow/vertical taskbar).
4. Start each Win+1 hold from the original foreground window (not Calculator). Inside
   `Invoke-PtShortcutGuideHold -Mode Indicators`:

```powershell
Invoke-PtTaskbarSlot -Fixture $fixture -Slot 1 -WhileWindowsHeld `
    -WindowsKey $windowsKey -AllowedForegroundTarget $session.GuideTarget
```

Observe the exact Calculator HWND foreground, Windows still held, indicator content visible,
and Start absent after releasing the digit, then release Windows and observe hidden indicators
and Start absence. Repeat three cycles. Keep the pointer off the taskbar so hover thumbnails
do not interfere. If Calculator routes while Windows is held but the SG host is already hidden,
retain that as a product retention failure rather than a setup blocker.

## Restore and acceptance

In `finally`, release owned input and dismiss owned SG surfaces before `Remove-PtTaskbarFixture`
(or `-ReceiptPath` after interruption). Cleanup never kills Calculator or `ApplicationFrameHost`,
never reorders foreign apps, and retains receipts/errors on concurrent conflicts for explicit recovery.

Offline contract test: `pwsh -NoProfile -File "$skill\scripts\tests\Test-PtTaskbarFixture.ps1" -Workspace <new-folder>`.
Live desktop checks: `Test-PtTaskbarFixtureDesktop.ps1` and `Test-PtShortcutGuideTaskbarFlow.ps1`.
