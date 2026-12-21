# 2026-12-21: HP laptop server prep

- Fixed apt `403` errors on the [HP Laptop 14-bs0xx](../devices/hp-14-bs0xx.md) by switching the mirrors to https, then upgraded packages.
- Backed up the old netplan config and replaced it with NetworkManager.
- Gave the laptop a permanent IP (10.90.90.2/24) on `eno1` with the `to-switch` nmcli profile.
- Allowed TCP 1234 (planned debug port) from 10.90.90.0/24 in ufw.

Steps: [HP laptop server prep](../docs/hp-laptop-server-prep.md).
