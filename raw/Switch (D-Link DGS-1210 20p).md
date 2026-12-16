
## 2. Initial configs
After connecting my laptop to the switch's port, a new interface showed up.
```bash
11: enp3s0f3u1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq state UP group default qlen 1000
    link/ether 00:e0:4c:68:00:c0 brd ff:ff:ff:ff:ff:ff
    altname enx00e04c6800c0
    inet6 fe80::2bfd:ac63:85c6:b2ac/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
```
I noticed there's still no ipv4 yet, but i still tried to access the web management site at http://10.90.90.90. As expected, it didn't work.
![Pasted image 20261217005535](../assets/dgs1210-web-unreachable-no-ip.png)
Then i set a temporary IP for my laptop interface within the same subnet. The second check displays the IP and I could access the management site.
```bash
~ ❯ sudo ip a add 10.90.90.1/24 dev enp3s0f3u1

~ ❯ sudo ip a show enp3s0f3u1 
11: enp3s0f3u1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq state UP group default qlen 1000
    link/ether 00:e0:4c:68:00:c0 brd ff:ff:ff:ff:ff:ff
    altname enx00e04c6800c0
    inet 10.90.90.1/24 scope global enp3s0f3u1
       valid_lft forever preferred_lft forever
```
![Pasted image 20261217005941](../assets/dgs1210-login.png)
Using the default credentials (`admin`), the setup wizard pops up for these configurations:
- IP Information (address, network mask, gateway)
- New password
- SNMP (enable/disable)
I could then access the web interface.
![Pasted image 20261217011758](../assets/dgs1210-device-information.png)
Before anything, i looked on how i could save my configs so they don't get lost during reboots. As in the image, it's conveniently placed first on the Tool Bar.
![Pasted image 20261217013316](../assets/dgs1210-save-menu.png)
Under Tools/Configuration Backup & Restore, we can save configs locally or restore from a local config file, whether through http or tftp.
![Pasted image 20261217013659](../assets/dgs1210-config-backup-restore.png)
System time can be configured at L2 Functions/SNTP/Time Settings.
![Pasted image 20261217020529](../assets/dgs1210-time-settings.png)
On my laptop, i configured a permanent ipv4 address using nmcli.
```bash
~ ✗ sudo nmcli con add type ethernet ifname enp3s0f3u1 con-name to-switch ipv4.method manual ipv4.addresses 10.90.90.1/24 ipv4.never-default yes ipv6.method disabled
Connection 'to-switch' (a1806b67-7204-4010-82ca-107c2bc3198d) successfully added.

~ ❯ sudo nmcli con up to-switch
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/11)
```
now every time i reconnect the cable connection to my laptop, it automatically recognizes the interface and sets the ip.
## References
1. [Official Guide](https://www.dlinktw.com.tw/online_manual/Switch/DGS-1210%20Series%20ver%20F1/images/pdf/4%20Web-based%20Switch%20Configuration.pdf) 