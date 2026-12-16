# Switch first access

Getting from a fresh [D-Link DGS-1210-20](../devices/dlink-dgs-1210-20.md) to its web UI from the [laptop](../devices/laptop.md).

## 1. Connect the laptop
Plug the laptop into a switch port. A new interface shows up (`enp3s0f3u1`) with only an IPv6 link-local address, no IPv4:

```bash
11: enp3s0f3u1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq state UP group default qlen 1000
    link/ether 00:e0:4c:68:00:c0 brd ff:ff:ff:ff:ff:ff
    altname enx00e04c6800c0
    inet6 fe80::2bfd:ac63:85c6:b2ac/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

Without an IPv4 address in the switch's subnet, http://10.90.90.90 does not load.

![Web UI unreachable](../assets/dgs1210-web-unreachable-no-ip.png)

## 2. Set a temporary IP
```bash
sudo ip a add 10.90.90.1/24 dev enp3s0f3u1
sudo ip a show enp3s0f3u1
```
The interface now shows `inet 10.90.90.1/24`, and the login page at http://10.90.90.90 loads.

![Login page](../assets/dgs1210-login.png)

## 3. Log in and run the setup wizard
Log in with the default credentials (`admin`). The setup wizard asks for:
- IP information (address, network mask, gateway)
- New password
- SNMP (enable/disable)

After the wizard, the web interface opens.

## 4. Make the laptop IP permanent
The `ip a add` address is lost on reboot. Save it as a NetworkManager profile instead:

```bash
sudo nmcli con add type ethernet ifname enp3s0f3u1 con-name to-switch ipv4.method manual ipv4.addresses 10.90.90.1/24 ipv4.never-default yes ipv6.method disabled
sudo nmcli con up to-switch
```

Now the IP is set automatically every time the cable is reconnected.
