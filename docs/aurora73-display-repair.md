# External display repair candidate after the Aura migration

Status: all three native packages built, dependency-resolved and installed with owner approval. Next-boot consistency passed; the repaired stack booted and the owner confirmed Samsung output. Limited checks passed; this is not broad hardware qualification. The preserved November baseline is unchanged. This candidate targets Mac15,10 / J514M / T6034 on OS firmware 14.7; it does not establish support for other Macs, firmware or docks.

## Observed regression

On December 5, the standard update replaced local kernel `7.2.11.aurora16-1.2` with Aurora 7.3 and replaced patched m1n1 with Aura. At investigation time the system ran kernel/headers `7.3.0.aurora11-1`, Aura `1.0.0b18.r20261203-2`, Omarchy `4.6.1-1` and Mesa `1:26.3.0_devel.20261205.235444.2ca4e495d9e-1`. The legacy T6034 external opt-in survived, but external DCP nodes were disabled with no external memory-ready markers. DRM exposed only the internal eDP connector. This is earlier than monitor mode selection; reapplying a Hyprland monitor rule cannot supply missing kernel/bootloader handoffs.

GPU acceleration still passed with the live Apple M3 Max renderer and `aurora-g15`. Aura now reports a descriptive DMI product_name and the exact Apple model in product_sku. The updated read-only hardware verifier uses an exact Apple identifier from either field, rejects conflicting identifiers, and retains independent board/SoC/OS checks. GPU verification admits the new driver name only together with a live Apple M3 Max renderer. Tests cover these changes.

## Matched candidate

- Kernel/headers `7.3.0.aurora11-1.1`: [kernel PR #605](https://github.com/omacom/linux-aurora/pull/605), pinned at `f02466c74a1bd4336c33e996a5bd51801dd7fd72`, based directly on the installed kernel source `1a7ab9adbe321f7491ca94cb550efcf697375a3e`.
- Aura `1.0.0b18.r20261203-2.1`: installed source `bddf45414bcf6b0245da67db8477ef111ad3df29` plus the [reviewed adapted patch](../patches/aura-b18-t6034-external.patch), derived from [Aura PR #721](https://github.com/aurora-silicon/aura/pull/721), commit `a0847d256e54cfd5e3f19c37cd79dc405f139419`. Runtime label ends in `j514m-ext1`.

Upstream reported earlier J516M testing; neither that report nor host tests qualifies this rebased/adapted build on our J514M and Surface TB4 dock. No Mesa, Apple firmware, U-Boot, Stage 1 enrollment, sleep-policy or live display-configuration change is part of this proposal.

The current Aura PR depends on later 27.2 handoff and chosen-property naming changes. The backport retains the installed 14.7 validation and adds per-SoC tables, exact-chip dispatch, IRQ4/DART/PMGR data and legacy flag fallback. Review caught retained T6030-only publisher checks and hardcoded UUID assumptions that the mocked dispatcher test missed. The final patch uses the already validated panel UUID, exact UUID string length and ready marker; both actual external publishers are covered by new full handoff regressions. A rejected intermediate package was set aside privately and is not an installation artifact.

## Reproduce preparation

[Candidate metadata](../manifests/aurora73-display-candidate.json) owns source/recipe pins, hashes and validation status. Original source packages and logos are not redistributed here.

1. Fetch all recipe files from `pkgbuilds/linux-aurora` at omacom/omarchy-pkgs `1c1143f503d0a240b25959d339f812978c50f3fd`, and `pkgbuilds/aura` at `f896391b220489889b147afcaee7871da7da2eb4`, into two fresh directories outside this checkout. Review their source and licensing first.
2. In each directory apply its matching recipe patch with `patch --fuzz=0 -p1`: [kernel recipe delta](../patches/linux-aurora-73-repair-recipe.patch) or [Aura recipe delta](../patches/aura-73-repair-recipe.patch).
3. Copy the adapted Aura source patch into its recipe directory as `aura-t6034.patch`; copy [candidate qualification metadata](../build/aura73-build-qualification.json) there as `build-qualification.json`. Preserve the original recipe's other inputs and hashes. Ensure `bindgen-kernel.py` has executable mode `0755` when recipe files were downloaded without Git.
4. Run `makepkg --verifysource` and inspect the prepared recipe hash against candidate metadata. Build as a regular user without `-i`/`--install`. Kernel uses LLVM 20.1.8, Rust 1.85.0 and private bindgen 0.73.2 (built with Rust 1.99.0); Aura uses system clang/lld 23.1.5 and Rust 1.99.0. Eight build jobs were used locally.
5. The local build used checksum-pinned source archives rather than Git checkouts and privately extracted, signature-verified LLVM20 packages. The public recipe deltas use the same immutable Git source pins. These equivalent input methods are not a claim of bit-for-bit reproducibility or a separately verified clean Git build.
6. Verify the candidate J514M DTB names both external aliases, defaults `aurora,t6034-dispext` to `1`, and retains disabled nodes until validated handoff/gate activation. Check module release, config, complete package dependencies and artifacts before requesting installation approval.

Validation: focused Aura Python suites passed (280, one expected failure), as did the ASan/UBSan production display handoff harness after a fresh rebuild. New actual-publisher tests first failed on the incomplete port, then passed for both processors, checking memory UUID, AIC4 IRQs 1047/1083, exact power-domain phandles, DART compatibles and disabled DART/scanout nodes. Wrong external firmware is refused without breaking the panel. The full native kernel/headers build passed; module release and packaged J514M DTB aliases were verified. Eight kernel host suites passed, including G15 selftests. Effective kernel CONFIG assignments matched the running kernel. No hardware runtime validation or suspend test is implied.

## Proposed installation and recovery boundary

Installation requires approval of the exact three-package transaction and final archive hashes. Before pacman, verify current versions and exact hardware, preserve matched current packages, capture fresh private package database/config and complete `/boot` including mounted EFI contents, verify archive entries/checksums, and create a root snapshot. Abort before installation on a backup failure. Existing signed kernel/headers/Aura archives have been preserved privately; fresh privileged boot/EFI/config/package-database backups and a root snapshot were captured before the owner-approved installation. Required boot archive entries and archive checksums passed.

Normal package hooks rebuild initramfs, UKI and Stage 2; they do not enroll Stage 1. Run the installed next-boot consistency check and verify sleep protections afterward. Do not reboot automatically. Following a separately approved reboot, verify internal panel, GPU, brightness and the Samsung at the established 3840×1080/~60 mode through the dock. Keep suspend disabled.

Rollback to the preserved December package set restores the pre-repair state (internal display works; external display remains unavailable). Restore all three together with normal hooks and next-boot checks. Do not reinstall the November kernel alone across Aura's 7.3 boundary. Root snapshots do not restore separate boot/EFI or Apple boot policy; use the independently captured boot backups if package-based recovery is unavailable, with an appropriate recovery operator. Disaster recovery has not been rehearsed. See [recovery](recovery.md). This document grants no installation, reboot or baseline-promotion approval.

Update protection remains report-only. A future normal update can replace these candidate packages too; review protected changes before maintenance. This preparation does not activate an interception hook or introduce IgnorePkg.

## Installation receipt

Owner approved the exact three-package operation. Aura `1.0.0b18.r20261203-2.1` and kernel/headers `7.3.0.aurora11-1.1` installed successfully. Normal hooks regenerated boot files and preserved `chosen.asahi,t6034-dispext=1`. The installed next-boot check passed; all five sleep targets remain masked and policy/config checksums are unchanged. Post-install GPU verification still passed on the old running kernel `7.3.0-11-1-ARCH`; this is not runtime validation of the newly installed stack. At that installation checkpoint, reboot and Samsung/dock testing remained pending; results from the subsequent boot are below. No baseline promotion.

## First repaired boot

Kernel `7.3.0-11-1.1-ARCH` and Stage 2 `1.0.0b18-gbddf4541-j514m-ext1` are confirmed running. Hardware gate and live GPU verification pass (`Apple M3 Max (G15C B1)`, `aurora-g15`). The Samsung C49J89x is active on DP-3 at 3840×1080@119.974 Hz, scale 1.25, and the owner confirmed the picture. This is the observed selected mode, not a measured presentation frame rate or a newly applied monitor rule. The lid is closed; eDP-1 retains a selected 3024×1964@120 mode, scale 2, and is intentionally disabled. The display verifier passes for this clamshell state. All five sleep targets remain masked. Hotplug, internal-panel reopening, other displays and suspend remain untested on this repaired build. No baseline promotion.
