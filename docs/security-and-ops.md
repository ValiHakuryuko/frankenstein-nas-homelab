# Security And Ops Notes

## Security Posture

This build should be treated as:

- a local convenience share
- a homelab learning system
- a useful storage endpoint for non-critical workloads

It should not be treated as:

- a hardened appliance
- an internet-facing personal cloud
- a trustworthy single source of important data

## Why SMB Compatibility Is A Concern

If the router depends on SMB 1.0-era compatibility, the correct response is containment:

- keep the share on the trusted local network
- avoid port forwarding
- avoid exposing it through public tunnels
- avoid connecting it to untrusted network segments

## Operational Practices

- use a strong local password even though the box is local
- keep a second copy of important data somewhere else
- document the exact share path and login flow
- label the drive physically if multiple external disks are in rotation
- expect recovery steps if the router loses config or remounts storage differently

## Reliability Warning

The biggest operational weakness is not speed. It is the lack of redundancy and the lack of structured health visibility. A single external drive behind old consumer firmware is useful, but fragile.

## What A Better Version Would Add

- modern SMB support
- proper backup jobs
- drive health monitoring
- multiple disks or at least scheduled off-device backups
- cleaner auth and permission management
