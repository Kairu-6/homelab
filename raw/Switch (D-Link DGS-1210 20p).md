## 1. Used switch options
I went on carousel to look for some affordable switches i can start with. Here are some of the options and their details.

| Name                      | Price      | Upsides                                                                                     | Considerations                                                               | Why not                                                                   |
| ------------------------- | ---------- | ------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Cisco 2960-48TT-L         | RM150      | - Real Cisco for practice                                                                   | - The 48 ports are only 100mbps<br>- Its EOL<br>- Loud, draws a lot of power | - 100mbps<br>- Im not studying for CCNA                                   |
| TOTOLINK SG16             | RM88(+16)  | - 16 gigabit ports<br>- Quiet metal desktop box                                             | - Budget brand                                                               | - Unmanaged switch                                                        |
| H3C S5130S-28P-EL         | RM350      | - 24 gigabit ports + 4 SFP<br>- Fully managed<br>- Basic L3 routing<br>- ACLs and mirroring | - H3C Comware commands, not Cisco                                            | - Old listing, seller unresponsive                                        |
| Cisco 3850 24-port PoE+   | RM500      | - IOS-XE, PoE+                                                                              | - Jet-engine loud<br>- 60-100 W idle, heavy<br>- EOL                         | - Too loud and power-hungry                                               |
| HP/3Com 4500 26-port      | RM200      | - Early Comware                                                                             | - 100mbps ports, no updates                                                  | - The oldest and worst value by far                                       |
| Cisco 2960X-48LPS-L       | RM500      | - 48 gigabit PoE+ ports<br>- Static routing between VLANs                                   | - Fans, around 40-50 W idle                                                  | - Im not studying for CCNA so the price, noise and power weren't worth it |
| Dell PowerConnect 24-port | RM500      | - 24 gigabit, web-managed with VLANs and LAG<br>- can switch to unmanaged mode              | - 2008 design<br>- Firmware not updated over a decade<br>- Has a fan         | - Overpriced                                                              |
| HP ProCurve 2810-24G      | RM200(+30) | - 24 gigabit ports<br>- Real CLI with VLANs, LACP, ACLs, mirroring and ssh                  | - Old firmware<br>- Well-used condition                                      | - It was already sold :(                                                  |
So i went with `D-Link DGS-1210-20` for RM300 for reasons:
- 16 gigabit + 4 SFP
- Smart managed: VLANs, LACP, mirroring, ACLs, 802.1X
- Web-managed (Want to focus on networking concepts, no need to memorize CLI commands)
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
### Private VLAN
For security practices, i kept only port 1 to 5 in the default VLAN, and others are removed. This will function as a private/local VLAN i use for practicing.
![Pasted image 20261222033847](../assets/dgs1210-vlan-settings.png)
## References
1. [Official Guide](https://www.dlinktw.com.tw/online_manual/Switch/DGS-1210%20Series%20ver%20F1/images/pdf/4%20Web-based%20Switch%20Configuration.pdf) 