---
title: Overview
description: Purpose, scope, device profile, and design principles of the GhostLock SM-N976U documentary project.
---

# Overview

## Purpose

This project explores how far a **self-contained, app-managed root environment**
can go on a locked-down Android device without relying on a PC, ADB, or
Shizuku after boot. The work was done as personal security research on a
personally owned Samsung Galaxy Note10+ 5G, starting from
**CVE-2026-43499 (GhostLock)**.

The project had four concrete objectives:

1. **Autonomous setup** — make root available after a clean boot from an app
   running on the device itself.
2. **Visual management** — provide a native Android UI to inspect the root
   service, test `su`, read logs, and manage an allowlist by UID.
3. **Broad app compatibility** — make `su` work for normal apps and Termux,
   with persistent per-UID permissions.
4. **Return to SELinux Enforcing** — restore Enforcing automatically after
   the root services are ready, while keeping the system and applications
   protected by the device policy.

## Device profile

| Property | Value |
|---|---|
| Device | Samsung Galaxy Note10+ 5G (SM-N976U) |
| Android version | 12 |
| Kernel | 4.14.190 |
| Firmware | Locked stock firmware |
| Starting point | CVE-2026-43499 (GhostLock) |
| Modification scope | RAM-only live environment; no bootloader, partition, or firmware changes |

The device is a personal test unit. No third-party devices, accounts, or
networks were involved.

## What makes this project different

- **No external host after boot.** The manager app receives
  `BOOT_COMPLETED`, runs a foreground service, prepares its packaged
  resources, and drives the on-device flow itself.
- **Visual administration.** Everything the user needs is in the app: daemon
  status, a one-tap `su` test, logs, and an allowlist with allow/deny
  controls per UID.
- **Persistent configuration, temporary privilege.** The allowlist is stored
  in persistent storage and survives reboots. The root environment itself is
  in RAM and is re-applied on every boot.
- **SELinux Enforcing restored.** Instead of leaving SELinux Permissive after
  privilege setup, a detached policy worker compiles and loads a minimal
  extended policy on-device and restores Enforcing.
- **Public documentation, private research.** The public repository is
  documentary only; technical exploit artifacts remain private.

## Design principles

- **App-centric architecture.** The manager is the single entry point for
  setup, status, allowlist management, and logs.
- **Evidence-driven validation.** Each capability was verified on clean boots
  with logs and UI checks before being documented.
- **Minimal device footprint.** No persistent firmware modification; a reboot
  restores a clean state.
- **Honest limitations.** Known constraints — temporary root, device
  specificity, and the permissive privileged domain — are documented openly.
- **Responsible publication.** No exploit code, binaries, offsets, or
  offensive instructions are distributed.

## High-level status

- Autonomous clean-boot setup works from the manager app.
- `su -c id` returns `uid=0(root)` from the manager, a dedicated test app,
  and Termux after allowlisting.
- SELinux Enforcing is restored automatically after setup.
- The live root environment is temporary and re-applied after reboot.

Continue with [Architecture](architecture.md) or
[Validation & results](validation.md).
