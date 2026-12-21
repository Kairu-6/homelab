# Laptop to laptop connection test

Testing a connection between the [laptop](../devices/laptop.md) and the [HP Laptop 14-bs0xx](../devices/hp-14-bs0xx.md) fully through the [D-Link DGS-1210-20](../devices/dlink-dgs-1210-20.md).

![Switch on the rack](../assets/dgs1210-rack-cabling.jpg)

## 1. Connect both laptops to the switch
Once both are plugged in, the yellow LED lights up for both ports.

## 2. Open a raw TCP connection with nc
```bash
# from old laptop
nc -lnvp 1234

# from my laptop
nc 10.90.90.2 1234
```

Text typed on either side shows up on the other.

![nc listening on the HP laptop](../assets/hp-laptop-nc-listen.png)
![nc connecting from the laptop](../assets/laptop-nc-connect.png)
