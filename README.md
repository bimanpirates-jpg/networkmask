# NetworkMask

Monitoring, backups and automation for switches, routers and OLTs. It watches over SNMP, read only. It changes a device only after an admin has seen the commands and said yes.

There are two versions: **Windows** and **Linux**.

[Pictures](#pictures) · [What it does](#what-it-does) · [Vendors](#vendors) · [Changes](CHANGELOG.md)

![Dashboard](pictures/dashboard.jpg)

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

## Pictures

The devices, addresses and customers in these pictures are made up.

| | |
|---|---|
| **Network map**, with live traffic on every link ![Network map](pictures/map.jpg) | **Dashboard** in dark. Drag the boxes where you want them ![Dashboard in dark](pictures/dashboard-dark.jpg) |
| **Devices** and what is wrong now ![Devices](pictures/devices.jpg) | **One device**: its ports, processor, memory and disk ![One device](pictures/device.jpg) |
| **Graphs**, in groups of your own ![Graphs](pictures/graphs.jpg) | **Port monitoring**: only the ports you choose ![Port monitoring](pictures/ports.jpg) |
| **ONU monitoring** ![ONU monitoring](pictures/onu.jpg) | **ONU map** ![ONU map](pictures/onumap.jpg) |
| **ODP (splitters)** ![ODP](pictures/odp.jpg) | **IP management** ![IP management](pictures/ipam.jpg) |
| **One subnet** ![One subnet](pictures/subnet.jpg) | **Alerts** ![Alerts](pictures/alerts.jpg) |
| **Automation** ![Automation](pictures/automation.jpg) | **On a phone** <br><img src="pictures/phone.jpg" alt="Dashboard on a phone" width="260"> |

## What it does

**Watching**

- Devices and ports up or down, traffic, errors and discards every 60 seconds, over SNMP v2c or v3
- Live traffic, about every 2 seconds, while you look at a port, device or map
- Processor, memory, disk and temperature, where the device gives them
- Graphs from the last hour to a year, in groups of your own
- Port monitoring: only the ports you choose, with your own names and groups
- Network maps: drag devices and ports, links found through LLDP and CDP or drawn by hand
- Network discovery: tells you when a device or port appears that was not there before, with the maker's name from its MAC (the list is built in, so it works offline)
- Loop check, and an alert when a port comes close to its capacity
- Alerts in three levels, on the page and to Telegram
- Reports of up and down time and port use, as CSV or to print
- Ping any address from this computer or from one of your MikroTik routers (answers, milliseconds, loss)

**FTTH**

- ONUs of an OLT: online, LOS or power off, light in dBm, distance, serial or MAC, customer
- ODPs (splitters) with their ports and customers, and a map of all of them

**IP management**

- IPv4 and IPv6 subnets in sections, how full each is, every address and who has it
- VLANs, VRFs, NAT, racks, requests for an address, a ping scan and an IP calculator
- Addresses of your devices come in by themselves

**Configuration and automation**

- Interfaces, VLANs, IP addresses, firewall and more, for one device or many at once
- You see the exact commands for every device first. Nothing is changed until an admin says yes, and a backup is made before
- Bring a new device live through a MikroTik that is already on the network
- Backups of each device's configuration by day, week or month, with what changed between two of them
- Ansible playbooks, SSH and Telnet terminal, and the web page of a device

**Users and security**

- Admins, people who only look, and groups with their own menu options, to read or to change
- Two-step sign-in, a list of addresses that may open the page, and an audit log
- Open it to your local network from the Windows installer (a firewall rule, the address others use); the first admin is made on this computer only
- Passwords of devices are kept encrypted
- Light and dark, your own colours, and a dashboard you arrange yourself

## Vendors

| | Watching | Configuration |
|---|---|---|
| MikroTik | Yes | Yes |
| Cisco (IOS, IOS XE), Juniper, Huawei | Yes | Yes, over SSH |
| BDCOM, VSOL, C-Data, ZTE | Yes, OLTs with their ONUs | Backups, and access lists on BDCOM |
| Any other SNMP switch | Yes, with standard MIBs | No |

Watching was tried on real MikroTik routers, and configuration on a MikroTik test router. The others were built from the makers' own MIBs and manuals and tested against simulated devices, so try them on one device first and tell us what you see.

## 90 days free, then a license key

NetworkMask works for 90 days after it is installed, with everything in it. Then it asks for a license key and shows the code of your computer. Send that code to who gave you NetworkMask and you get a key back. Until you enter it, monitoring goes on and your data is kept. The day it first started is remembered on the computer, on Windows in your account under `HKCU\Software\NetworkMask`, also after it is removed.

## Updates

NetworkMask looks here for new versions. An admin sees **Update available** and presses **Update**. Every version is signed. The database is copied first, and the version before comes back by itself if the new one does not start. Running the installer again also updates it. Your devices, users, history and backups stay.
