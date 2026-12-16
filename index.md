---
title: GhostLock SM-N976U — Documentary Notes
description: Autonomous on-device root management, visual administration, and SELinux Enforcing restoration on a personal Samsung Galaxy Note10+ 5G.
---

# GhostLock SM-N976U — Documentary Notes

**A personal research journal: autonomous on-device root management, a
visual root manager, and automatic SELinux Enforcing restoration on a
Samsung Galaxy Note10+ 5G (SM-N976U).**

> **Documentary only.** No exploit code, binaries, offsets, kernel addresses,
> or step-by-step offensive material are published here. This site describes
> architecture, validation, and lessons learned from research on a personally
> owned device.

## Explore the documentation

| | |
|---|---|
| **[Overview](docs/overview.html)** | Purpose, scope, device profile, and design principles |
| **[Architecture](docs/architecture.html)** | Components, boot-to-root flow, root services, SELinux policy worker |
| **[Validation & results](docs/validation.html)** | Timeline, results table, sanitized UI captures, and limits |
| **[Security & ethics](docs/security-ethics.html)** | Responsible publication, data handling, and scope |
| **[Engineering notes](docs/engineering-notes.html)** | Research workflow and lessons learned |
| **[FAQ](docs/faq.html)** | Common questions about the project and its limits |

## What this project demonstrates

- **Autonomous clean-boot flow** — after a reboot, the manager starts from
  `BOOT_COMPLETED` and sets up root without a PC, ADB, or Shizuku.
- **Visual root manager** — a native Android UI for daemon status, `su`
  tests, logs, and per-UID allowlist management.
- **User-space root services** — a root daemon with a `su` client, allowlist,
  audit log, and a `/system/bin` mirror visible to applications.
- **Termux and app compatibility** — `su -c id` returns `uid=0(root)` from
  authorized apps, including Termux.
- **SELinux Enforcing restored** — a detached on-device policy worker
  compiles and loads a minimal extended policy and returns the system to
  Enforcing automatically.
- **Temporary by design** — root lives in RAM; a reboot clears it and the
  manager re-applies it automatically.

## Architecture at a glance

<p align="center">
  <img src="assets/diagrams/architecture.svg" alt="High-level architecture of the autonomous root manager" width="100%">
</p>

## Validation at a glance

| Check | Result |
|---|---|
| Clean-boot self-contained root | 2/2 clean Enforcing boots with the integrated manager (4/4 with the test-harness build) |
| SELinux Enforcing restored | 2/2 clean Enforcing boots, about eight seconds after the boot flow completed; stable more than 2 minutes on the same boot |
| `su` from authorized clients | Manager UI, allowed test app, and Termux all return `uid=0(root)`; unlisted callers stay denied |
| Caveats | Root is temporary (RAM-only); the privileged root domain remains permissive while system and apps are enforced |

<p align="center">
  <img src="assets/diagrams/validation-timeline.svg" alt="Validation timeline from clean boot to su verification under Enforcing" width="100%">
</p>

## Gallery

<p align="center">
  <img src="assets/screenshots/manager-su.png" alt="LS Root Manager daemon active and su test returning uid=0(root)" width="46%">
  &nbsp;&nbsp;
  <img src="assets/screenshots/test-app-su.png" alt="Test app running su -c id returning uid=0(root)" width="46%">
</p>

<p align="center">
  <img src="assets/screenshots/allowlist.png" alt="Per-UID allowlist entries with allow buttons and redacted UIDs" width="78%">
</p>

*Captures are from the real device UI. Status bars, personal app lists,
package names, UIDs, internal process details, and SELinux context lines were
cropped or redacted for publication; Spanish UI labels are translated in the
page captions.*

---

**Status:** documentary release v1 · device-specific research · not a
general-purpose rooting tool.
