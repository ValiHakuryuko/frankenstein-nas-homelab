# Frankenstein NAS Homelab

A zero-cost home NAS build using an old ISP router, a powered 1TB hard drive enclosure, and a lot of compatibility troubleshooting across Windows 11 and iPhone clients.

This repo documents the build as a real project rather than a one-paragraph "I plugged in a drive and it worked" post. The interesting part was not the hardware itself. The interesting part was making old consumer hardware behave across modern clients, filesystems, access control, and protocol mismatches.

## Project Snapshot

- Cost: `Rs0` using spare hardware
- Storage: `1TB`
- Scope: local network only
- Clients tested: `Windows 11` and `iPhone Files`
- Share protocol: `SMB`
- Server side: old ISP router with USB sharing

## Why This Is A Real Project

This build touched more than storage:

- hardware compatibility
- drive power and enclosure requirements
- partition table and filesystem behavior
- Windows 11 SMB client compatibility
- client authentication mismatches
- mobile SMB access
- permission rebinding after a reformat
- LAN-only security boundaries

That makes it a useful systems project, not just a spare-parts trick.

## Architecture

```mermaid
flowchart TD
    LAN[Home LAN]
    WIN[Windows 11 Desktop]
    IOS[iPhone Files App]
    RTR[Old ISP Router with USB Share]
    HDD[1TB HDD in Powered Enclosure]

    LAN --> WIN
    LAN --> IOS
    WIN -->|SMB| RTR
    IOS -->|SMB| RTR
    RTR -->|USB| HDD
```

## Core Goals

- build a usable local file server from discarded hardware
- avoid buying a dedicated NAS box for a first homelab iteration
- access the same storage from desktop and mobile
- keep the entire setup local with no cloud dependency
- document every failure and fix instead of only the final state

## Repo Structure

```text
docs/
  bill-of-materials.md
  build-log.md
  network-and-storage-design.md
  troubleshooting.md
  security-and-ops.md
  upgrade-roadmap.md
```

## What Broke

The final working state came after solving several separate issues:

1. Windows 11 would not map the share because SMB 1.0 support was disabled.
2. Windows tried Microsoft account credentials instead of the router-local user.
3. The drive exposed only a tiny leftover partition rather than the full 1TB.
4. The iPhone Files app failed during generic share access.
5. Mobile access stayed read-only until the router ACLs were rebound after the reformat.

## Current State

The build now works as:

- a LAN-only file share
- a simple cross-device storage node
- a homelab proof of concept
- a low-cost way to learn storage and network troubleshooting

It is not:

- a hardened NAS
- a backup strategy
- a redundancy-aware storage stack
- a safe target for internet exposure

## Why The Security Boundary Matters

This build appears to rely on older SMB compatibility. Because of that:

- it stays on the local network only
- it should not have ports forwarded to the internet
- it should not be treated like a remotely accessible home cloud
- important data should exist somewhere else as well

## Best Next Upgrades

- replace the router with hardware that supports modern SMB cleanly
- add a second backup destination
- move toward mirrored storage or scheduled backup jobs
- add better monitoring and health visibility
- eventually layer in proper self-hosted services once the base hardware improves

## Read More

If you want the article version with the full build story and writeup, read more on my website:

- `https://valihakuryuko.github.io/blog/nas-frankenstein-build.html`
