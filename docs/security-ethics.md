---
title: Security & Ethics
description: Scope, data handling, responsible publication, and public/private split.
---

# Security & Ethics

## Scope

This was **personal security research on a personally owned device** — a
Samsung Galaxy Note10+ 5G (SM-N976U). The project followed a strict scope:

- No third-party devices, accounts, or networks.
- No financial or commercial use.
- No modification of the bootloader, partitions, or firmware/baseband.
- The live root environment is RAM-only; a reboot returns the device to a
  clean state.

## Public vs. private material

This repository is deliberately **documentary**. The public content is
limited to:

- High-level architecture and design decisions.
- Validation results and sanitized UI captures.
- Engineering lessons learned and known limitations.
- Ethical and responsible-publication statements.

The following remain **private** and are not distributed:

- Exploit code, binaries, payloads, offsets, kernel symbols, or
  step-by-step offensive details.
- Raw device logs, debug artifacts, and internal research notes.
- Device-specific identifiers and personal data.

## Data handling and screenshot sanitization

- No serial numbers, IMEI, accounts, location data, or personal files are
  included in this repository.
- Screenshots were cropped to remove the status bar (time, battery, network)
  and the personal app list; package names, per-app UIDs, internal daemon
  process details, and SELinux context lines were redacted. Redacted regions
  are flattened pixels in re-encoded PNGs, and image metadata is stripped.
- The app UI labels are in Spanish; the documentation provides English
  translations in captions.
- The public repository contains only Markdown, Jekyll configuration, SVG
  diagrams, and sanitized PNG captures.
- See [`SECURITY.md`](../SECURITY.md) for the reporting policy.

## Responsible disclosure

- The technical material required to reproduce the privilege escalation is
  kept in a private environment and is not published here.
- This repository is not a tutorial, a rooting toolkit, or an exploitation
  guide. It documents outcomes and engineering practices at a conceptual
  level.
- Any future sharing of technical details should be coordinated responsibly
  and avoid putting other users at risk.

## Device safety and recovery

- **Temporary environment.** The live root environment and the `/system/bin`
  mirror live in RAM; a normal reboot clears them.
- **Automatic re-application.** After a reboot, the manager starts from
  `BOOT_COMPLETED` and re-applies the setup automatically.
- **Failure fallback.** If the SELinux policy worker cannot complete, the
  device stays Permissive and logs the failure instead of leaving a partial
  policy state.
- **No physical modification.** No partitions, bootloader, or firmware are
  touched.

## Limits of the security claim

Restoring `getenforce = Enforcing` does **not** mean the device is hardened
against all attacks. In this iteration:

- The privileged root domain remains permissive while the rest of the
  system and apps are enforced.
- The manager and the `su` client are user-space services; their security
  depends on the allowlist and local-socket authentication.
- The project is a research prototype on one device, not a production-grade
  root solution.

These limits are stated openly rather than hidden behind the Enforcing
label.
