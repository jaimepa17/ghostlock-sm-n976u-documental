<h1 align="center">GhostLock SM-N976U</h1>

<p align="center">
  <strong>Documentary notes on autonomous on-device root management,<br>
  visual administration, and SELinux Enforcing restoration</strong>
</p>

<p align="center">
  <img alt="Documentation only" src="https://img.shields.io/badge/content-documentation%20only-2563eb">
  <img alt="No exploit distributed" src="https://img.shields.io/badge/exploit-not%20distributed-0d9488">
  <img alt="Device specific research" src="https://img.shields.io/badge/scope-device--specific%20research-7c3aed">
</p>

> **Documentary repository only.** This project contains no exploit code,
> binaries, offsets, kernel addresses, or step-by-step offensive material.
> It describes the architecture, validation, and engineering lessons from a
> personal security research project on a personally owned device.

## Overview

This repository documents a personal research project on a **Samsung Galaxy
Note10+ 5G (SM-N976U, Android 12, kernel 4.14.190)** using
**CVE-2026-43499 (GhostLock)** as a starting point.

The goal was to turn a locked-down, stock device into a self-contained root
environment managed from a visual Android app: no PC, no ADB, and no Shizuku
after a reboot, with a user-space `su` compatible with normal apps and
Termux, and with SELinux returned to **Enforcing** once root is available.

## At a glance

| | |
|---|---|
| **Device** | Samsung Galaxy Note10+ 5G (SM-N976U) |
| **Platform** | Android 12 · kernel 4.14.190 · locked stock firmware |
| **Starting point** | CVE-2026-43499 (GhostLock) |
| **Autonomy goal** | Root available after a clean boot without PC, ADB, or Shizuku |
| **Result** | Visual manager app, boot-time autonomous root setup, `su` for authorized apps, Termux support, SELinux Enforcing restored |
| **Root lifetime** | Temporary (RAM-only); a reboot clears it and the manager re-applies automatically |
| **Public content** | Documentation, diagrams, and sanitized UI captures only |
| **Private content** | Technical research artifacts remain private and are not distributed |

## What was built

- **Visual root manager** — Android app with daemon status, one-tap `su`
  test, refresh/log controls, and a per-UID allowlist with allow/deny
  toggles.
- **Autonomous boot flow** — `BOOT_COMPLETED` starts a foreground service
  that runs the on-device flow and reports progress in logs.
- **User-space root service** — a root daemon exposing a
  command-line-compatible `su` protocol, an allowlist by UID, audit logging, and a
  `/system/bin` mirror visible to all apps.
- **App and Termux support** — `su -c id` returns `uid=0(root)` from the
  manager, a dedicated test app, and Termux once their UID is allowed.
- **SELinux Enforcing restoration** — a detached policy worker compiles and
  loads a minimal extended policy on-device and returns SELinux to Enforcing
  automatically after the root handoff.
- **Evidence-driven validation** — clean-boot runs, repeatability checks,
  stability checks, daemon logs, and real UI captures (sanitized for
  publication).

## Architecture

<p align="center">
  <img src="assets/diagrams/architecture.svg" alt="High-level architecture diagram showing boot orchestration, user-space root services, SELinux restoration, and clients" width="100%">
</p>

*High-level architecture. The diagram is intentionally conceptual and omits
implementation details.*

## Validated outcomes

| Area | Observed result |
|---|---|
| Clean-boot autonomy | Manager starts from `BOOT_COMPLETED` and completes the on-device flow with no PC, ADB, or Shizuku; validated on 2/2 clean Enforcing boots with the integrated manager (4/4 with the earlier test-harness build) |
| Root access | `su -c id` returns `uid=0(root) gid=0(root) groups=0(root)` from the manager, a test app after it is allowed, and Termux; unlisted callers stay denied |
| Allowlist | Default deny per UID; decisions persist across reboots; Termux was authorized from the manager UI |
| SELinux | `getenforce` returns `Enforcing` about eight seconds after the policy worker completes (2/2 clean Enforcing boots) |
| Stability | Longer than 2 minutes continuously in Enforcing on the same boot; no kernel panic in the final configuration |
| Repeatability | 4/4 clean boots with the test-harness build; 2/2 clean boots with the integrated manager; 2/2 clean boots for Enforcing restoration |
| Visual UI | Daemon status, `su` test, logs, and allowlist controls verified on-device |
| Caveats | Root is temporary; the privileged root domain remains permissive while the rest of the system and apps are enforced |

## Gallery

<p align="center">
  <img src="assets/screenshots/manager-su.png" alt="LS Root Manager showing the daemon active and a successful su test returning uid=0(root)" width="46%">
  &nbsp;&nbsp;
  <img src="assets/screenshots/test-app-su.png" alt="Test app showing su -c id returning uid=0(root)" width="46%">
</p>

*Left: LS Root Manager — daemon active and **Probar su** (Test su) returning
`uid=0(root)`. Right: dedicated test app running `su -c id`. Internal process
details and SELinux context lines were redacted for publication.*

<p align="center">
  <img src="assets/screenshots/allowlist.png" alt="Per-UID allowlist entries for LS Root Manager and LS Su Test with allow buttons" width="78%">
</p>

*Per-UID allowlist view. **Permitir** = Allow; **uid oculto** = UID hidden
(package names and UIDs redacted for publication), **modo=deny** = deny mode.
Both entries start in deny mode. The original app UI is in Spanish; the status
bar and personal app list were cropped for publication.*

## Documentation map

| Document | What you will find |
|---|---|
| [Overview](docs/overview.md) | Purpose, scope, device profile, design principles |
| [Architecture](docs/architecture.md) | Components, boot-to-root flow, user-space root services, SELinux worker |
| [Validation & results](docs/validation.md) | Validation timeline, results table, screenshot gallery, limits |
| [Security & ethics](docs/security-ethics.md) | Scope, data handling, responsible disclosure, public/private split |
| [Security policy](SECURITY.md) | Private reporting route for data/redaction or documentation concerns |
| [Engineering notes](docs/engineering-notes.md) | Research workflow and lessons learned |
| [FAQ](docs/faq.md) | Short answers about scope, limitations, and reproducibility |

## Scope and ethics

- Personal research on a personally owned device; no third-party devices.
- No bootloader, partition, or firmware modifications; the live root
  environment is in RAM and disappears on reboot.
- No exploit code, binaries, offsets, or offensive instructions are
  distributed. The public repository is documentary.
- See [Security & ethics](docs/security-ethics.md) for the full statement.

---

<p align="center"><sub>Documentary release v1 · device-specific research · not a general-purpose rooting tool</sub></p>
