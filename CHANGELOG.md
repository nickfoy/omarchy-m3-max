# Changelog

## 2026-12-11 — Aurora 7.3 display-repair candidate

- Documented December replacement of the local kernel/loader and missing external handoffs.
- Built matching 7.3 kernel/headers and a focused Aura b18 backport; preserved source/recipe patches, hashes and upstream attribution. Independent review led to full production T6034 publisher tests and corrected chip/UUID checks.
- Updated read-only hardware/GPU verification for Aura DMI product_sku and aurora-g15; 41 repository tests pass.
- Owner-approved candidates installed after verified private boot/EFI/config/package-database backups and root snapshot. Next-boot checks passed; first repaired boot/GPU checks pass and owner confirms Samsung output at observed 3840×1080/~120 Hz in clamshell. Hotplug and suspend remain untested. Suspend protections preserved; baseline not promoted.


## 2026-11-14 — built-in webcam verification

- Verified 1080p/~30 fps Apple ISP capture and owner-confirmed live preview with existing drivers; no camera media retained. Browser/conferencing integration remains untested.

## 2026-11-14 — keyboard backlight verification

- Owner confirmed MacBook keyboard illumination after raising the existing LED device from zero to 10%; documented existing Ctrl + display-brightness shortcuts. No patch or binding change.

## 2026-11-14 — owner-verified panel brightness

- Confirmed visible panel brightness control from the built-in and external keyboard when the internal screen is focused, on candidate kernel `7.2.11-16-1.2-ARCH`.
- Documented focused-screen routing and the dock external monitor’s missing DDC brightness interface. Actual presentation frame rate remains unmeasured; no baseline promotion.

## 2026-11-14 — candidate panel fix

- Preserved Aurora PR #457 as a separate optional patch with pinned upstream commits and checksum.
- Documented brightness, actual 120 fps presentation and other J514M community candidates without promoting untested changes.

## 2026-11-14 — initial captured baseline

- Documented the transition from disabled J514M GPU / llvmpipe to matched Aurora16, loader and Mesa hardware acceleration.
- Preserved the subsequent opt-in T6034 external-display kernel/loader backport and the exact J514M dispatcher correction.
- Recorded simultaneous displays, cold/startup external operation and clamshell close/open; kept the later reconnect failure visible.
- Added hardware gate, read-only inventory/verifiers, update preflight, private capture, recovery guidance and agent-neutral install/update prompts.
- Kept suspend protections unchanged; no graphics/boot/network update performed during repository preparation.

This records existing changes and this documentation/tooling mission. It does not claim this project authored the upstream GPU or DCP drivers.
