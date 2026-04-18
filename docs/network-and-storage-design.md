# Network And Storage Design

## Topology

The design is intentionally small:

```text
Home LAN
  |
  +-- Windows 11 desktop
  +-- iPhone Files app
  |
  `-- old ISP router
        |
        `-- 1TB HDD in powered USB enclosure
```

## Why LAN-Only

The project goal was local access, not remote access. That matters because the hardware is old and the share appears to depend on legacy SMB compatibility. LAN-only keeps the setup within a smaller trust boundary and avoids pretending it is a secure internet-facing appliance.

## Filesystem Choice

I chose a full NTFS volume after clearing the old partition layout because:

- Windows is a primary client
- the drive was already being handled from a Windows machine
- compatibility with the router was acceptable after the rebuild

## Partition Table Choice

MBR was used rather than GPT because older consumer hardware often behaves more predictably with MBR. This is a compatibility-first decision, not a modern-design preference.

## Client Access Model

Desktop access:

- mapped network drive
- router-local username and password
- full read and write access

Mobile access:

- iOS Files app
- direct SMB path
- full access after ACL rebinding

## Design Limitations

- no redundancy
- no snapshots
- no structured user management beyond what the router offers
- no confidence in drive-health visibility
- throughput limited by the router, not the disk
