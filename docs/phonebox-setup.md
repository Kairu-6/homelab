# Phonebox setup

Running [phonebox](https://github.com/ersinkoc/phonebox) on the [HP Laptop 14-bs0xx](../devices/hp-14-bs0xx.md) with an old Redmi phone (2020) connected over USB.

## 1. Install
Linux install script from the repository:

```bash
curl -fsSL https://raw.githubusercontent.com/ersinkoc/phonebox/main/setup.sh | bash
```

The script installs ADB so the phone connects through USB instead of over wifi. When it finishes, the config web interface is only exposed locally at http://127.0.0.1:8765.

## 2. Open the config UI from the admin laptop
Tunnel the port over SSH, then open http://localhost:8765 on the [laptop](../devices/laptop.md):

```bash
ssh -L 8765:127.0.0.1:8765 kai@10.90.90.2
```

![Phonebox config UI](../assets/phonebox-config-ui.png)

## 3. Install the app on the phone
Installing the app through USB failed even with ADB. Redmi has several security layers for installing unknown apps over USB, one of which enforces a 24-hour delay. Instead, install the apk manually from the GitHub repository.

![Phonebox on the phone](../assets/phonebox-phone-dashboard.jpg)
