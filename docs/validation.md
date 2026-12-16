---
title: Validation & Results
description: Validated behaviors, sanitized UI captures, evidence approach, and known limitations.
---

# Validation & Results

## What was validated

| Area | Observed result |
|---|---|
| **Clean-boot autonomy** | Manager starts from `BOOT_COMPLETED` and completes the on-device flow with no PC, ADB, or Shizuku; 2/2 clean Enforcing boots with the integrated manager (4/4 with the test-harness build) |
| **Root from manager** | **Probar su** (Test su) returns `exit=0` and `uid=0(root) gid=0(root) groups=0(root)` |
| **Root from another app** | `LS Su Test` is denied by default; after allowing its UID in the manager UI it returns `exit=0` and `uid=0(root)` |
| **Root from Termux** | `su -c id` returns `uid=0(root)` after allowing the Termux UID in the manager UI |
| **Allowlist persistence** | Allowed UIDs remain allowed after a reboot; unlisted callers remain denied |
| **SELinux restored** | `getenforce` returns `Enforcing` after the detached policy worker completes, about eight seconds after the boot flow (2/2 clean Enforcing boots) |
| **Stability** | More than two minutes continuously in Enforcing on the same boot; no kernel panic in the final configuration |
| **Repeatability** | 4/4 clean boots with the test-harness build; 2/2 clean boots with the integrated manager; 2/2 clean boots for Enforcing restoration |
| **Visual UI** | Daemon status, one-tap `su` test, refresh, logs, and allowlist toggles verified on-device |

## Validation timeline

<p align="center">
  <img src="../assets/diagrams/validation-timeline.svg" alt="Timeline from clean boot through root setup and Enforcing restoration to su validation" width="100%">
</p>

## Screenshot gallery

All captures are from the real device UI. The status bar and personal app
list were cropped out for publication; internal process details, package
names, UIDs, and SELinux context lines were redacted. The app UI labels are in
Spanish and translated in the captions.

### LS Root Manager — daemon active and `su` test

<p align="center">
  <img src="../assets/screenshots/manager-su.png" alt="LS Root Manager showing daemon active and su test output uid=0(root)" width="72%">
</p>

- **Daemon activo** = Daemon active (green status line; process details
  redacted for publication).
- Buttons: **Probar su** = Test su · **Refrescar** = Refresh · **Logs** = Logs.
- Result: `exit=0`, `uid=0(root) gid=0(root) groups=0(root)`.

### Per-UID allowlist

<p align="center">
  <img src="../assets/screenshots/allowlist.png" alt="Allowlist rows for LS Root Manager and LS Su Test with allow buttons" width="78%">
</p>

Each row shows the app label, current mode (`deny` or `allow`), and an
allow/deny button; package names and UIDs are redacted for publication
(`uid oculto` = UID hidden). Both entries are shown in `deny` mode with a
**Permitir** (Allow) button. Toggling a row updates the daemon policy
immediately and persists it across reboots.

### LS Su Test — root from another app

<p align="center">
  <img src="../assets/screenshots/test-app-su.png" alt="LS Su Test app running su -c id and showing uid=0(root)" width="72%">
</p>

**Ejecutar su -c id** = Run `su -c id`. Output confirms `exit=0` and
`uid=0(root) gid=0(root) groups=0(root)`; the SELinux context line was
redacted for publication.

## How validation was performed

- **Clean-boot tests.** Each final check started from a fresh reboot with
  SELinux Enforcing and no manual host commands after boot completion.
- **Repeatability.** Clean boots were repeated to distinguish reliable
  behavior from one-off success: 4/4 clean boots with the test-harness build,
  2/2 with the integrated manager, and 2/2 for automatic Enforcing restoration.
- **Independent clients.** `su` was exercised from three places: the manager
  UI, a dedicated test app, and Termux over SSH.
- **State checks.** `getenforce` and the daemon log verified that SELinux
  returned to Enforcing and that `su` requests were allowed with a root
  child.
- **Stability window.** The final Enforcing state was left running for more
  than two minutes on the same boot while checking that the boot identity
  and services remained healthy.

## SELinux behavior

| Check | Result |
|---|---|
| Boot starts in Enforcing | Yes |
| Policy worker completes | Yes (policy compiles and loads; Enforcing re-enabled) |
| Final `getenforce` | `Enforcing` |
| `su` under Enforcing | Works from manager, test app, and Termux |
| Privileged root domain | Permissive in this iteration (documented limitation) |
| System services and apps | Enforced by the device policy |

## Known limitations

- **Temporary root.** The live root environment is in RAM and disappears on
  reboot; the manager re-applies it automatically on the next boot.
- **Privileged domain permissive.** SELinux Enforcing is restored for the
  system and apps, but the privileged root domain itself remains permissive.
  A dedicated hardened root domain is future work.
- **Device-specific.** Behavior depends on the exact device, Android
  version, and kernel. It is not a portable rooting tool.
- **Setup time.** Reaching a ready root state takes tens of seconds after
  boot because the on-device flow and policy compilation run at startup.
- **No exploit distributed.** This repository is documentary only; the
  technical artifacts needed to reproduce the privilege flow are not
  published.

<p align="center"><sub>See also: <a href="architecture.html">Architecture</a> · <a href="security-ethics.html">Security &amp; ethics</a></sub></p>
