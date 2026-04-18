# Bill Of Materials

## Hardware Used

| Component | What it is | Why it mattered |
| --- | --- | --- |
| Old ISP router | Consumer router with a USB port and built-in USB sharing | Acted as the NAS server for SMB sharing |
| 1TB hard drive | Existing spare disk | Became the storage target |
| Powered drive enclosure | USB enclosure with external power | Necessary for reliable operation of the hard drive |
| Windows 11 desktop | Main client machine | Used for mapping the share and validating write access |
| iPhone | Secondary client | Used to validate mobile SMB access through the Files app |

## Software And Interfaces

| Item | Role |
| --- | --- |
| Router web dashboard | User creation, share permissions, and ACL updates |
| Windows Disk Management | Partition cleanup and full-drive reformat |
| SMB | File sharing protocol between the router and clients |
| iOS Files app | Native mobile SMB client |

## Why This BOM Is Interesting

The project did not depend on buying new hardware. The value came from understanding what the existing parts could do, what they could not do, and what compatibility changes were required to make them cooperate.
