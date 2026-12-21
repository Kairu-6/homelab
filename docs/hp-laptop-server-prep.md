# HP laptop server prep

Cleaning up the old Ubuntu 24.04 install on the [HP Laptop 14-bs0xx](../devices/hp-14-bs0xx.md) and putting it on the switch network.

## 1. Fix apt 403 errors
Upgrading packages failed with `403` errors.

![apt 403 error](../assets/hp-laptop-apt-403-error.png)

Fix: change both http mirrors to https in `/etc/apt/sources.list.d/`:

```text
http://my.archive.ubuntu.com/ubuntu -> https://my.archive.ubuntu.com/ubuntu

http://security.ubuntu.com/ubuntu -> https://security.ubuntu.com/ubuntu
```

```bash
sudo apt update && sudo apt upgrade -y
```

## 2. Find the old network config
```bash
systemctl list-units --type=service --state=running | grep -Ei 'network|netplan|dhcpcd|wpa|connman|wicd'
```
`netplan` had config files, including one for the target interface.

## 3. Replace netplan config with NetworkManager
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
```

## 4. Set a permanent IP
```bash
sudo nmcli con add type ethernet ifname eno1 con-name to-switch ipv4.method manual ipv4.addresses 10.90.90.2/24 ipv4.never-default yes ipv6.method disabled
```

## 5. Allow traffic from the local network
```bash
sudo ufw allow from 10.90.90.0/24 to any port 1234 proto tcp
```
Port 1234 is planned for debugging.
