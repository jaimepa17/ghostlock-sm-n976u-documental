---
title: Engineering Notes
description: Research workflow and engineering lessons from building an autonomous on-device root manager and restoring SELinux Enforcing.
---

# Engineering Notes

These notes summarize the working method and the most useful engineering
lessons from the project. They stay at a conceptual level and omit
implementation details.

## Research workflow

The project followed a simple evidence-driven loop:

1. **State a hypothesis** for one specific behavior or failure.
2. **Run one controlled experiment** and collect evidence from logs, state
   checks, and the UI.
3. **Compare with the expected result** before changing anything.
4. **Document the finding** (what happened, why, and what changed).
5. **Repeat on clean boots** to separate real behavior from incidental state.

Two habits proved especially valuable:

- **Clean-boot validation.** A result only counted after a fresh boot with
  SELinux Enforcing and no manual host steps.
- **Honest fallbacks.** If a component fails, it must leave the device in a
  safe, known state (for example, keeping Permissive instead of loading a
  partial policy).

## Lessons learned

### Determinism in kernel memory management

Early attempts could succeed or fail depending on which CPU freed memory and
in which order. Limiting work to always-online CPUs, controlling the order of
free operations, and flushing per-CPU state made the behavior repeatable.
The lesson: **control the allocator and CPU topology, not just the
allocation size**.

### Noisy measurements need validation and retry

Boot-time timing measurements can drift under load or frequency scaling.
Using more samples, checking the consistency of the result, and retrying the
whole flow after a clean failure was far more reliable than trusting a
single measurement.

### SELinux policy versioning matters

Compiling only the main policy sources is not enough when the vendor policy
was built against an older policy version. Compatibility mappings from the
platform, system extension, and product policy must all be included.
Otherwise the policy compiles but produces widespread denials in system and
vendor domains — failures that surface as misbehaving services or watchdog
resets rather than obvious policy errors.

### Mount namespaces are not global by default

Mounting a mirror inside an application's mount namespace does not make it
visible to other apps. Entering the init mount namespace before mounting
propagates the mirror to application namespaces and the shell. The lesson:
**understand who sees a mount, not just that the mount exists**.

### Detach long-running root work

A root script that waited several seconds for an on-device compiler could be
terminated while blocked. Launching slow work as a detached session
(`setsid`) — the same pattern used for the root daemon — let the policy
worker finish reliably while the main script exited.

### Treat the UI as part of the evidence

A visual manager is not just a convenience. The daemon status, `su` output,
and allowlist state in the UI made it easy to spot regressions between
builds and to validate the final experience from a user's point of view.

### Document limitations explicitly

Two limitations are part of the honest record of this project:

- Root is temporary; the manager re-applies it after every boot.
- SELinux Enforcing is restored for system and apps, but the privileged root
  domain remains permissive in this iteration.

Writing these down makes the project easier to understand and prevents the
"Enforcing" label from being mistaken for a complete hardening story.

## Tooling habits

- Keep public documentation sanitized from the start: no exploit details,
  no offsets, no serials, no raw logs.
- Crop screenshots before publishing: remove status bars, notifications, and
  personal app lists.
- Keep diagrams conceptual, with labels that describe responsibilities
  rather than implementation internals.
- Preserve a private research backup separately from the public repository.
