# What changed

## 1.4.2, 29 December 2026

- Active PPPoE: a page of its own that shows every PPPoE user connected right now across the MikroTik routers that end PPPoE, with the live total and a search box. The page of such a router also shows its active-client count, which opens without a click.
- A contact line at the bottom of every page: WhatsApp +8801721493367.

## 1.4.1, 29 December 2026

- Adding a device to a map now lists the devices you already monitor, so you pick the ones to place from a search box with tick-boxes. A "Monitor a new device" button is there too, for a device that is not in NetworkMask yet.

## 1.4.0, 27 December 2026

- Ping: a Ping button on every device, and a Ping page of its own. Ping any address from this computer, or from one of your MikroTik routers that has a login, and see the answers, the time in milliseconds and the loss at once. Nothing is changed on any device.
- Maker names without the internet: the public IEEE list of who makes which hardware now ships inside NetworkMask, so a device's maker shows from its MAC address from the first minute, with nothing about your network sent out. The Network discovery page can still fetch a newer list.
- Let your network in: the Windows installer can open NetworkMask to the other computers on your local network. It adds a Windows Firewall rule (Windows asks once) and shows the address they open. The first admin account is still made on this computer only, and the access list on the Security page decides who may come in. On Linux: `sudo networkmask allow 192.168.1.0/24`.
- A device's subnets appear in IP management by themselves, within about half a minute of adding it, under the right section with the device's name. Names and notes you type are never overwritten.

## 1.3.0, 27 December 2026

- 90 days free instead of 30: every installed copy now works for 90 days without a license key, counted from the day it was first installed. Copies that already ran their first days get the longer time once they update.
- A folder for backups: the Windows installer asks where to keep them, and you can change it on the Backups page. The configuration of each device is written there by month and day, and a copy of the whole database every day, so your backups survive if the computer's disk breaks. On Linux: `sudo networkmask backup-folder /mnt/disk/networkmask`.
- The spider web is no longer drawn behind the pages all the time. A neon web now appears only where you click, then fades. It can be turned off under Design.
- The web pages that ship are shorter and harder to read: their comments and layout are taken out at build time, while the readable source stays with the maker. The program's own code is machine code already.

## 1.2.2, 27 December 2026

- The dashboard can be arranged: drag a box by its heading to another place, pull its right edge to change its width, hide it with the cross. "Boxes" brings hidden ones back or puts everything back as it was.
- Each person has an order of their own, kept with their account, so it is the same on every computer.

## 1.2.1, 27 December 2026

- **Graphs look like those of Cacti**: In as a green area, Out as a blue line, with Current, Average, Maximum and Total under them.
- The page of a port shows its daily, weekly, monthly and yearly graph.
- **No templates**: processor, memory, connections and temperature have their graphs on the Graphs page by themselves, beside the ports.

## 1.2.0, 27 December 2026

- **30 days free**: a new installation works for 30 days without a license key.
- **Add OLT** on the ONU monitoring, ONU map and ODP pages. A device whose type is FTTx counts as an OLT.
- **IP management**: IPv4 and IPv6 have a menu each, with their subnets and all their addresses.
- **Ping scan** of an IPv4 subnet that you choose, now or once an hour.
- **IP requests**: who may only look can ask for an address.
- **VRFs, NAT notes and racks** in IP management.
- **Graph groups**: the devices and ports whose graphs you need, under a name of your own.
- IP management with sections, a subnet tree, usage, owners, favourites and a calculator.
- Harder sign-in: the password once more before large changes, longer waits after wrong ones, a notice for a new place, an encrypted page for other computers, and a sealed audit log.
- The database starts again by itself after a power cut.

## 1.1.0

- License keys, updates from inside the page, the installers for Windows and Linux.
