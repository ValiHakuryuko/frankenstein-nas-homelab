# Build Log

## Build Date

- Initial build: `2026-04-18`

## Starting Point

The project began with two unused parts:

- an old Omantel-branded router with a USB port
- a 1TB hard drive already inside a powered enclosure

The goal was to build a LAN-only NAS-like share with no new hardware spend.

## Phase 1 - Physical Bring-Up

1. Connect the powered enclosure to the router's USB port.
2. Confirm the router detects the drive.
3. Open the router dashboard and enable USB sharing.
4. Create a local user for share access.
5. Change access from read-only to full access.

## Phase 2 - Windows 11 Access

The first major issue appeared during drive mapping:

- Windows returned `0x80004005`

The likely cause was SMB version mismatch between a modern OS and an older router implementation. Enabling the SMB 1.0 client resolved the share visibility problem, but then Windows tried Microsoft account credentials instead of the router-local credentials.

Once local credentials were used, the share mounted, but only exposed a tiny portion of the drive.

## Phase 3 - Storage Cleanup

Disk Management showed leftover partitions from the drive's earlier use. The router was mounting a tiny partition instead of the full disk.

The fix:

1. Remove the old partitions.
2. Recreate the drive as one full NTFS volume.
3. Use an MBR partition table for compatibility with older hardware.
4. Restart the router so it re-detects the drive.

## Phase 4 - Mobile Access

The iPhone Files app initially failed with a socket error. Generic discovery was unreliable, so the direct SMB path worked better.

After that, mobile access still came up read-only. The router was holding stale permission bindings from before the reformat, so the user permissions had to be rebound to the current partition path.

## Final State

The result was a working local storage share:

- visible from Windows 11
- reachable from iPhone
- full 1TB capacity exposed
- local-only, no cloud dependency

## Why I Kept This As A Project

The build was useful because it forced several layers of troubleshooting at once:

- hardware assumptions
- storage layout
- legacy protocol compatibility
- client auth behavior
- permission state after disk changes
