# D-Link DGS-1210-20

Core L2 switch. Bought used for RM300 ([why this one](../docs/switch-selection.md)).

## Specs
| Field | Value |
|---|---|
| Device type | DGS-1210-20 Gigabit Ethernet Switch |
| Ports | 16 gigabit + 4 SFP |
| Management | Smart managed, web UI (VLANs, LACP, mirroring, ACLs, 802.1X) |
| Hardware version | F1 |
| Firmware version | 6.20.007 |
| Boot version | 1.01.001 |
| Management IP | 10.90.90.90 |

![Device information](../assets/dgs1210-device-information.png)

## Access
- Web UI at http://10.90.90.90. The admin machine needs an IP in the same subnet, see [laptop](laptop.md).
- Login is password only. Default credentials: `admin`.
- First login opens a setup wizard for IP information (address, network mask, gateway), a new password and SNMP (enable/disable).
- Steps: [Switch first access](../docs/switch-first-access.md).

## Current settings
From the Device Information page and Time Settings, 2026-12-17.

| Setting | State |
|---|---|
| RSTP | Disabled |
| Port mirroring | Disabled |
| Storm control | Disabled |
| SNMP | Disabled |
| 802.1X | Disabled |
| Safeguard Engine | Enabled |
| Clock source | Local, set manually (no SNTP servers set) |
| Asymmetric VLAN | Disabled |

## VLANs
From 802.1Q VLAN Settings, 2026-12-22. One static VLAN.

| VID | Name | Untagged ports | Tagged ports | Purpose |
|---|---|---|---|---|
| 1 | default | 1-5 | none | Private/local VLAN for practicing |

Ports 6-20 are removed from the default VLAN.

![802.1Q VLAN Settings](../assets/dgs1210-vlan-settings.png)

## Where things are in the web UI
| Task | Location |
|---|---|
| Save config so it survives reboots | Tool Bar > Save > Save Configuration |
| Back up / restore config (HTTP or TFTP) | Tools > Configuration Backup & Restore |
| System time / SNTP | L2 Functions > SNTP > Time Settings |

![Save menu](../assets/dgs1210-save-menu.png)
![Configuration Backup and Restore](../assets/dgs1210-config-backup-restore.png)
![Time Settings](../assets/dgs1210-time-settings.png)

## References
1. [Official guide: Web-based Switch Configuration (DGS-1210 F1)](https://www.dlinktw.com.tw/online_manual/Switch/DGS-1210%20Series%20ver%20F1/images/pdf/4%20Web-based%20Switch%20Configuration.pdf)
