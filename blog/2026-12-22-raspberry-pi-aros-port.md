---
slug: pragtical-raspberry-pi-aros-port
title: Pragtical v3.16.0 for Raspberry Pi on AROS
authors: jgmdev
---

Another community port to share! [Tomasz Staniak](https://github.com/tomaszstaniak)
has brought Pragtical v3.16.0 to AROS, including a 64-bit AArch64 package for
the Raspberry Pi. This gives Raspberry Pi users running AROS a build of the
editor alongside the port's x86_64 packages.

<!-- truncate -->

This is a build for **AROS**, not Raspberry Pi OS or another Linux distribution.
The Raspberry Pi package targets mainline AROS ABIv1 and needs an AROS nightly
from **November 24, 2026 or later**. Choose the `aros-aarch64-abiv1-raspi`
archive on the [release page](https://github.com/tomaszstaniak/aros-pragtical/releases/tag/v3.16.0-r1);
the x86_64 packages are not interchangeable with it.

The port includes the recent Settings search and reset controls, improved
word wrapping, workspace sessions, and reduced idle CPU use. Installation
instructions and SHA-256 checksums are provided with the release.

One important testing note: the maintainer reports startup, editing, and
saving checks, but the Raspberry Pi build has only been run under QEMU, not
on physical hardware. The full plugin ecosystem and every editor feature
have not been verified.

Thanks to Tomasz for making Pragtical available to more of the AROS community!
Visit the [project repository](https://github.com/tomaszstaniak/aros-pragtical)
for the source patches, build instructions, and current limitations. The port
is also listed under [Third-party Ports on our downloads page](/download).
