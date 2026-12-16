---
title: FAQ
description: Common questions about the project, validation, limitations, and publication policy.
---

# FAQ

### Is root permanent?

No. The live root environment is RAM-only. A reboot clears it, and the
manager re-applies the setup automatically on the next boot.

### Does this repository contain the exploit or a rooting tool?

No. This is a documentary repository only: architecture, validation,
diagrams, and sanitized screenshots. No exploit code, binaries, offsets, or
step-by-step offensive material are published.

### Why does the app UI show Spanish labels?

The manager app was developed in Spanish. The documentation is in English and
translates the relevant labels in the screenshot captions.

### What does "SELinux Enforcing restored" mean here?

After the root services are ready, a detached worker compiles and loads a
minimal extended policy on-device and switches SELinux back to Enforcing.
System services and applications follow the device policy. The privileged
root domain itself remains permissive in this iteration, which is documented
as a limitation.

### How is `su` restricted?

The root daemon checks the caller's UID against a persistent allowlist. The manager
UI shows installed apps and lets the user toggle each UID between allow and
deny. Every request is written to an audit log.

### Does it work on other devices or Android versions?

No claim is made for other devices. The setup depends on the specific
device, Android version, kernel, and policy sources. Porting would require
dedicated validation.

### How repeatable is the boot flow?

The self-contained clean-boot flow passed 4/4 clean Enforcing boots with the
test-harness build and 2/2 clean Enforcing boots with the integrated manager;
automatic Enforcing restoration passed 2/2 clean boots. Those counts show
repeatable success for this build and device, not a statistical guarantee for
every boot condition.

### Does it support KernelSU modules, supercalls, or kernel-level root frameworks?

No. Compatibility is limited to the user-space `su` interface (allow/deny,
`-c`, standard I/O, and exit codes). Kernel-level modules, supercalls, and
framework-specific APIs are out of scope.

### How do I use `su` from Termux?

Open the manager, find the Termux entry in the allowlist, and tap
**Permitir** (Allow). Then run `su -c id` from Termux; it should return
`uid=0(root)`.

### Is the device modified permanently?

No bootloader, partition, or firmware changes are made. The `/system/bin`
mirror and the root services exist only in RAM and disappear on reboot.

### Why does the UI add a `/system/bin` mirror?

The mirror makes the `su` binary visible to all applications and shells
through standard paths. It is mounted in the init mount namespace so the
change propagates across apps, and it is discarded on reboot.

### What happens if the policy worker fails?

It logs the failure and leaves SELinux Permissive instead of loading a
partial policy. The system remains usable, and the `su` services continue to
work in Permissive mode.

### Where is the evidence?

The validation page summarizes the clean-boot checks, repeatability,
stability window, and `su` results from three clients (manager, test app,
and Termux). Screenshots are cropped from the real device UI and sanitized
for publication.

### Can I contribute or report an issue?

This is a personal documentary project, not a maintained tool. If the
repository is opened for discussions or issues, keep contributions focused
on documentation quality and security/ethics, and do not post exploit
details or personal data.
