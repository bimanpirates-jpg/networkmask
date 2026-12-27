# NetworkMask

Monitoring, backups and automation for switches, routers and OLTs. It watches over SNMP, read only. It changes a device only after an admin has seen the commands and said yes.

There are two versions: **Windows** and **Linux**.

## 1. Windows 10 and 11 (64-bit)

1. Download [NetworkMask-Setup.exe](https://github.com/bimanpirates-jpg/networkmask/releases/latest/download/NetworkMask-Setup.exe).
2. Double-click it. It needs no administrator rights. Windows may say that it does not know the publisher: choose **More info**, then **Run anyway**.
3. NetworkMask opens in your browser and asks you to make an admin account.

## 2. Linux (Ubuntu 22.04 or Debian 12 and newer, x86-64)

```bash
curl -fsSL https://github.com/bimanpirates-jpg/networkmask/releases/latest/download/install.sh | sudo bash
```

It runs as a service and starts with the computer. At first only the computer itself can open it. To open it to your office network, use your own network here:

```bash
sudo networkmask allow 192.168.1.0/24
```

`sudo networkmask help` shows the other commands.

## 30 days free, then a license key

NetworkMask works for 30 days after it is installed, with everything in it. Then it asks for a license key and shows the code of your computer. Send that code to who gave you NetworkMask and you get a key back. Until you enter it, monitoring goes on and your data is kept. The day it first started is remembered on the computer, on Windows in your account under `HKCU\Software\NetworkMask`, also after it is removed.

## Updates

NetworkMask looks here for new versions. An admin sees **Update available** and presses **Update**. Every version is signed. The database is copied first, and the version before comes back by itself if the new one does not start. Running the installer again also updates it. Your devices, users, history and backups stay.
