# 2026-12-17: Switch initial config

- Connected the laptop to the [D-Link DGS-1210-20](../devices/dlink-dgs-1210-20.md) and reached the web UI at 10.90.90.90 ([steps](../docs/switch-first-access.md)).
- Ran the setup wizard (IP information, new password, SNMP).
- Found where to save the config and where Configuration Backup & Restore is.
- Set the system time manually (clock source: local).
- Made the laptop's switch IP permanent with the `to-switch` nmcli profile ([laptop](../devices/laptop.md)).
