# Laptop

Admin / config machine for the switch.

## Network
| Field | Value |
|---|---|
| Switch-facing interface | `enp3s0f3u1` (USB NIC, altname `enx00e04c6800c0`) |
| NetworkManager profile | `to-switch` |
| IPv4 | 10.90.90.1/24, manual |
| Default route | No (`ipv4.never-default yes`) |
| IPv6 | Disabled |

The `to-switch` profile applies automatically whenever the cable to the switch is plugged in. Setup steps: [Switch first access](../docs/switch-first-access.md).
