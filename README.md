# Homelab

My homelab notes, configs and progress log, kept to learn networking and self-hosting.

## Goals
- Learn VLANs, routing and switching hands-on
- Self-host services
- Document everything so I can rebuild it from scratch

## Hardware
| Device | Model | Role | Mgmt IP | Notes |
|---|---|---|---|---|
| [Switch](devices/dlink-dgs-1210-20.md) | D-Link DGS-1210-20 | Core L2 switch | 10.90.90.90 | HW rev F1, FW 6.20.007 |
| [Laptop](devices/laptop.md) | — | Admin / config machine | 10.90.90.1 | USB NIC enp3s0f3u1 |
| [HP laptop](devices/hp-14-bs0xx.md) | HP Laptop 14-bs0xx | Server | 10.90.90.2 | Ubuntu 24.04, NIC eno1 |
| Phone | Redmi (2020) | [Phonebox](docs/phonebox-setup.md) display | — | USB to HP laptop |

## Network
### VLANs
| VID | Name | Ports (untagged) | Purpose |
|---|---|---|---|
| 1 | default | 1-5 | Private/local practice VLAN |

Details: [switch VLANs](devices/dlink-dgs-1210-20.md#vlans).

### Topology
Current setup, all on 10.90.90.0/24 (the phone is USB only):

```mermaid
graph TD
    SW["D-Link DGS-1210-20<br/>switch<br/>10.90.90.90"]
    LAP["Laptop<br/>admin<br/>10.90.90.1"]
    HP["HP laptop<br/>server<br/>10.90.90.2"]
    LAP -- "enp3s0f3u1 (USB NIC)" --- SW
    HP -- "eno1" --- SW
    PH["Redmi phone<br/>Phonebox"]
    PH -- "USB (ADB)" --- HP
```

Details: [switch](devices/dlink-dgs-1210-20.md), [laptop](devices/laptop.md), [HP laptop](devices/hp-14-bs0xx.md).

## Repo structure
```
.
├── README.md
├── raw/              # my raw written notes, kept as written
├── devices/          # one note per device (specs, setup, settings)
├── configs/          # config backups and exports (no secrets)
├── logs/             # dated progress logs (YYYY-MM-DD-topic.md)
├── diagrams/         # network/topology diagrams (.drawio, .excalidraw, .svg/.png exports)
├── sketches/         # hand-drawn sketches, photos of whiteboards and cabling
├── assets/           # screenshots and images used in notes
├── docs/             # how-tos, guides and reference notes
└── scripts/          # helper scripts (backup, setup, etc.)
```

## Roadmap
- [x] Initial switch setup
- [ ] Firmware update + config backup
- [ ] VLAN plan
- [ ] Router (OPNsense?)
- [ ] Monitoring

## Changelog
- 2026-12-17: Switch first setup
- 2026-12-21: [HP laptop server prep](logs/2026-12-21-hp-laptop-server-prep.md)
- 2026-12-22: [Phonebox on the HP laptop](logs/2026-12-22-phonebox.md)
- 2026-12-22: [Laptop to laptop connection test](logs/2026-12-22-laptop-connection-test.md)
- 2026-12-22: [Switch private VLAN](logs/2026-12-22-switch-private-vlan.md)
