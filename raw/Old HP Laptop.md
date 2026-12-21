I turned on my old laptop (that carried 3 generations) which has the ubuntu 24.04 os installed. I remember playing around with some of its configurations and networking but i forgot the details so the first step of reusing this as a server was to clean them up. I tried to upgrade the packages but encountered some `403` errors, similar to the one i got in System and Networking Administration subject.
![[Pasted image 20261221235421.png]]
The fix was to change both http mirrors to https in `/etc/apt/sources.list.d/`
```text
http://my.archive.ubuntu.com/ubuntu -> https://my.archive.ubuntu.com/ubuntu

http://security.ubuntu.com/ubuntu -> https://security.ubuntu.com/ubuntu
```
```bash
sudo apt update && sudo apt upgrade -y
```
Then i looked around for the old network config i did. 
```bash
systemctl list-units --type=service --state=running | grep -Ei 'network|netplan|dhcpcd|wpa|connman|wicd'
```
It shows that `netplan` had some config files including for the network interface im aiming for.
```bash
# make backup for old config file
mkdir -p ~/netplan-backup && sudo cp -a /etc/netplan/. ~/netplan-backup/

# replace netplan with NM
sudo rm /etc/netplan/*.yaml
sudo tee /etc/netplan/01-network-manager-all.yaml > /dev/null <<'EOF'
network:
  version: 2
  renderer: NetworkManager
EOF
sudo chmod 600 /etc/netplan/01-network-manager-all.yaml

# let NM manage wired interfaces too
sudo touch /etc/NetworkManager/conf.d/10-globally-managed-devices.conf

# turn off netplan and start NM
sudo netplan apply
sudo systemctl enable --now NetworkManager
sudo systemctl disable --now systemd-networkd.service systemd-networkd.socket systemd-networkd-wait-online.service
sudo systemctl restart NetworkManager

# set permanent ip
sudo nmcli con add type ethernet ifname eno1 con-name to-switch ipv4.method manual ipv4.addresses 10.90.90.2/24 ipv4.never-default yes ipv6.method disabled
```
Then i opened ufw to allow traffic from my local network.
```bash
sudo ufw allow from 10.90.90.0/24 to any port 1234 proto tcp
```