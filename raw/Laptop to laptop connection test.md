After setting up both my laptop and the old HP one, i wanted to try connection between them fully through the switch.
![switch on rack image](../assets/dgs1210-rack-cabling.jpg)
I connected them physically and noticed the yellow led light up for both. Then i tried opening a raw TCP connection between them.
```bash
# from old laptop
nc -lnvp 1234

# from my laptop
nc 10.90.90.2 1234
```
And it worked!
![Pasted image 20261222033513](../assets/hp-laptop-nc-listen.png)
![Pasted image 20261222033533](../assets/laptop-nc-connect.png)