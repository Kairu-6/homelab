# HP Laptop 14-bs0xx

Old HP laptop being reused as a server.

## System
| Field | Value |
|---|---|
| Model | HP Laptop 14-bs0xx |
| OS | Ubuntu 24.04 |
| APT mirrors | `https://my.archive.ubuntu.com/ubuntu`, `https://security.ubuntu.com/ubuntu` (switched from http, see [setup](../docs/hp-laptop-server-prep.md#1-fix-apt-403-errors)) |

## Network
| Field | Value |
|---|---|
| Network management | NetworkManager (netplan renderer), systemd-networkd disabled |
| Switch-facing interface | `eno1` |
| NetworkManager profile | `to-switch` |
| IPv4 | 10.90.90.2/24, manual |
| Default route | No (`ipv4.never-default yes`) |
| IPv6 | Disabled |
| Old netplan config | Backed up to `~/netplan-backup` |

## Firewall (ufw)
| Rule | Source |
|---|---|
| Allow TCP 1234 (planned debug port) | 10.90.90.0/24 |

## Services
| Service | Details |
|---|---|
| [Phonebox](https://github.com/ersinkoc/phonebox) v0.12.0 | Config UI on 127.0.0.1:8765 only, reach it over an SSH tunnel. Redmi phone (2020) connected over USB (ADB). |

Setup steps: [HP laptop server prep](../docs/hp-laptop-server-prep.md), [Phonebox setup](../docs/phonebox-setup.md). Connection test over the switch: [laptop to laptop](../docs/laptop-connection-test.md).
