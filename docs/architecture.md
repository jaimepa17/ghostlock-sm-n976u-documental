---
title: Architecture
description: High-level architecture of the autonomous root manager, user-space root services, and SELinux policy worker.
---

# Architecture

<p align="center">
  <img src="../assets/diagrams/architecture.svg" alt="High-level architecture diagram" width="100%">
</p>

The architecture is deliberately app-centric: a visual Android manager owns
the complete lifecycle, from clean boot to `su` access and SELinux Enforcing
restoration. The diagram is conceptual and omits implementation details.

## Components

| Component | Responsibility |
|---|---|
| **LS Root Manager (UI)** | Visual control surface: daemon status, one-tap `su` test, refresh, logs, and per-UID allowlist toggles. |
| **Boot service** | Runs in the foreground after `BOOT_COMPLETED`; prepares packaged resources, starts the on-device flow, and retries clean failures. |
| **On-device flow** | Prepares the device and performs the privilege handoff entirely from the app. No PC, ADB, or Shizuku is needed. |
| **Root handoff** | Launches a root script that configures the user-space services and support files needed after the handoff. |
| **Root daemon** | User-space root service. Applies the UID allowlist, writes an audit log, and serves `su` requests over a local socket. |
| **su client** | Command-line `su` client (`su -c`, standard I/O descriptors, exit status reporting). |
| **`/system/bin` mirror** | A RAM-only mount mirror created at setup so the `su` binary is visible to all applications and shells. |
| **Policy worker** | Detached process that compiles a minimal extended SELinux policy on-device, loads it, and restores Enforcing. |

## Boot-to-root flow

<p align="center">
  <img src="../assets/diagrams/validation-timeline.svg" alt="Clean boot validation timeline" width="100%">
</p>

1. **Clean boot.** Android starts with SELinux in Enforcing mode.
2. **`BOOT_COMPLETED`.** The manager's receiver starts a foreground service,
   which prepares the packaged assets in private app storage.
3. **Autonomous flow.** The app completes the on-device privilege flow. The
   device is briefly Permissive while the handoff is in progress.
4. **Root handoff and user-space services.** The root script starts the
   root daemon, creates the `/system/bin` mirror in the init mount namespace,
   and launches a detached policy worker.
5. **SELinux restoration.** The worker compiles and loads the extended
   policy, applies the required file labels, and switches the device back to
   **Enforcing**. If the worker fails, it leaves the device Permissive and
   records the failure.
6. **Validation.** The manager, a test app, and Termux can call `su -c id`
   and receive `uid=0(root)` while Enforcing is active.

## User-space root services

### The daemon and `su` protocol

The root daemon is a root process started during the handoff. It listens on a local
abstract socket and receives `su` requests through the `su` client.

- Requests are authenticated using peer credentials from the local socket.
- The allowlist is keyed by **UID** and persists across reboots.
- The manager UI can toggle each app between allow and deny.
- Every request is written to an audit log (`daemon.log`).
- The daemon forks a child and hands over standard I/O so commands such as
  `su -c id` behave like a normal shell.

### Persistent allowlist

The allowlist and manager UID are stored in persistent device storage. This
means a previously authorized app keeps working after a reboot, while the
live root environment is recreated from scratch. Reinstalling an app with a
different UID requires allowing it again from the manager UI.

### The `/system/bin` mirror

To make `su` available to other apps, the setup creates a RAM-only tmpfs
mirror of `/system/bin` inside the **init mount namespace** and bind-mounts
the original entries back into place. Only the `su` binary is added. Because
the mount is applied in the init namespace, the change propagates to
application namespaces and the ADB shell. It is discarded on reboot.

## SELinux restoration

After the handoff, the manager starts a detached policy worker:

1. Compiles a minimal extension together with the device's own policy
   sources and compatibility mappings.
2. Applies dedicated labels to the `su` binary and the `/system/bin` mount
   root so the rest of the system can traverse it normally.
3. Loads the compiled policy and switches SELinux from Permissive back to
   **Enforcing**.

The extension adds only the permissions required for authorized application
domains to execute `su` and communicate with the daemon's local socket. The
privileged root domain itself remains **permissive** in this iteration; this
is a documented limitation. All system services and applications follow the
device policy and remain enforced.

## Failure handling and recovery

- **Flow retry** — the foreground service retries up to three times when a
  clean attempt does not finish successfully.
- **Policy fallback** — if compilation, labeling, or policy loading fails,
  the worker keeps the device Permissive and logs the reason instead of
  leaving a partially applied policy.
- **Reboot recovery** — the root environment is RAM-only. A reboot clears
  the live changes and the manager re-applies the flow automatically on the
  next boot.

## Boundaries

- The project does not modify the bootloader, partitions, or firmware.
- Public artifacts contain diagrams and documentation, not exploit code or
  binaries.
- The architecture is specific to this device and platform version; porting
  requires dedicated validation.

<p align="center"><sub>See also: <a href="overview.md">Overview</a> · <a href="validation.md">Validation &amp; results</a> · <a href="engineering-notes.md">Engineering notes</a></sub></p>
