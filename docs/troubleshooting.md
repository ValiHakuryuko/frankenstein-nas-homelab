# Troubleshooting Matrix

| Symptom | Root cause | Fix |
| --- | --- | --- |
| Windows mapping fails with `0x80004005` | SMB compatibility mismatch with Windows 11 defaults | Enable SMB 1.0/CIFS Client and reboot |
| Windows keeps using Microsoft account credentials | The router only understands the local user defined in its dashboard | Choose different credentials and use the router-local account |
| Share shows only `256MB` instead of `1TB` | The router mounted a small leftover partition | Remove old partitions, recreate one full NTFS volume, use MBR |
| iPhone Files app says `Socket is not connected` | Generic SMB discovery was unreliable and network state may have been stale | Use a direct SMB path and retry after refreshing network state |
| Mobile access is read-only after the drive reformat | Router ACLs still point to the old partition path | Rebind share permissions to the new partition |

## Recommended Debugging Order

When a build like this fails, the clean order is:

1. confirm the drive powers on correctly
2. confirm the router detects the disk
3. confirm the share exists
4. confirm the user has full access
5. confirm the client can negotiate the protocol
6. confirm the right partition is mounted
7. confirm credentials are local and not inherited from another account flow
8. confirm permissions were rebound after any storage rebuild

## Why This Order Helps

It separates physical failure, protocol failure, auth failure, and storage-layout failure. That matters because all four can produce nearly identical "it does not work" symptoms at the client side.
