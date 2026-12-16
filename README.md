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

## Network
### Topology
_To be determined (TBD)._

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
