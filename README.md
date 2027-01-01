# Pavilion NAS

A home NAS built on my old HP Pavilion laptop. It runs Proxmox, with TrueNAS in a virtual machine and a 2 TB USB hard drive for storage.

I started out wanting simple network storage. Along the way I learned how virtual machines, network bridges, gateways and Linux services fit together, mostly by fixing what went wrong. This page covers the build, what went wrong and what comes next.

![The old laptop's BIOS page, showing an i7-1255U and 16 GB of RAM](images/06-bios-main.jpg)

## Status

- [x] Proxmox installed and online
- [x] TrueNAS installed in a VM and reachable on my home network
- [x] 2 TB drive set up as a storage pool with a shared folder
- [x] Immich installed and backing up photos from my phone
- [x] Tailscale installed for private remote access
- [ ] Immich tested from my phone away from home

![The TrueNAS dashboard, showing version 25.10.10 running with 2 cores and 8 GB of RAM](images/16-truenas-dashboard.png)

## Hardware and software

| Part | What I used |
|---|---|
| Server | HP Pavilion 15-eg2xxx laptop, Intel Core i7-1255U, 16 GB RAM |
| System drive | The laptop's own NVMe SSD |
| Storage | 2 TB WD Elements USB hard drive |
| Hypervisor | Proxmox VE 9.3.1 |
| NAS system | TrueNAS Community Edition 25.10.10 |
| TrueNAS VM | 2 CPU cores, 8 GB RAM, 32 GB virtual disk |
| Apps in TrueNAS | Immich 4.0.1 and Tailscale |

## How it fits together

```
Home router (192.168.1.1)
  |
  |-- my PC, phone and other devices
  |
  '-- Pavilion laptop running Proxmox (192.168.1.200)
        |
      vmbr0 (virtual switch, linked to the Ethernet port)
        |
      TrueNAS VM (gets its own IP from the router)
        |-- 32 GB virtual disk: TrueNAS itself
        '-- 2 TB USB drive: my files
```

TrueNAS gets its own address, so other devices see it as a separate machine on the network.

**Why Proxmox and not just TrueNAS?** For a NAS alone, I could have installed TrueNAS straight onto the laptop. I first planned to use a separate device for each service, then decided to run everything on this one. Proxmox makes that possible.

The full steps are in the [setup guide](docs/setup.md).

## Photos with Immich and Tailscale

[Immich](https://immich.app) is my own photo library, and [Tailscale](https://tailscale.com/kb/1483/truenas) is how I plan to reach it from anywhere. Both run as apps inside TrueNAS.

![Immich and Tailscale running in TrueNAS](images/17-immich-tailscale-running.png)

My phone backs up to it automatically. When I took this screenshot, 4,498 of 13,652 photos and videos were already on the server.

<img src="images/18-immich-phone-backup.png" alt="The Immich app on my phone, with 4,498 of 13,652 photos and videos backed up" width="320">

My iPhone and the NAS are both in my private Tailscale network:

![My iPhone and TrueNAS listed in Tailscale, with emails and addresses hidden](images/19-tailscale-devices.png)

- **Why Tailscale:** it's a private VPN, so only devices signed in to my account can connect. I don't have to open any ports on my router. Immich's own docs [warn against](https://docs.immich.app/guides/remote-access/) forwarding its port straight to the internet.
- **Watch out for RAM:** Immich [needs at least 6 GB and recommends 8 GB](https://docs.immich.app/install/requirements/). The whole TrueNAS VM has 8 GB, so this is tight.

## Challenges

### 1. The server had no internet

Proxmox's first package update failed. At first the missing subscription looked like the cause, but the task had run for 54 seconds before failing, which looked more like a timeout than a rejection.

![The failed update task, which ran from 03:44:33 to 03:45:27](images/03-failed-update.jpg)

**Cause:** I had entered `192.168.1.18` as the gateway. That was my own laptop's Wi-Fi address. The gateway has to be the router, which was `192.168.1.1`.

![The Proxmox network page with the wrong gateway, 192.168.1.18](images/02-network-gateway.jpg)

**Fix:** I corrected the gateway. Website names still wouldn't resolve, so I corrected the DNS servers too.

**What I learned:** test one layer at a time. Ping the router, then an internet address, then a name. The first one to fail shows where the problem is.

### 2. Closing the lid put the server to sleep

A laptop sleeps when its lid closes, which takes a server offline. This is set in Linux, not in the BIOS, so I added a small settings file. It still went to sleep.

![The log showing "Unknown section 'login'. Ignoring."](images/08-lid-config-typo.jpg)

**Cause:** one letter. I had typed `[login]` instead of `[Login]`, so the whole file was ignored. The log said so: `Unknown section 'login'. Ignoring.`

**Fix:** a capital L, then restarting the service. The working file is [config/lid.conf](config/lid.conf).

**What I learned:** a setting can fail without showing an error on screen. Check the log with `journalctl`.

### 3. The TrueNAS installer showed only stripes

The VM started normally, but its screen was nothing but vertical lines.

![The VM console filled with vertical stripes](images/12-console-stripes.jpg)

**Cause:** a display problem between the installer and the VM's virtual screen, not a broken install. [Other people](https://forum.proxmox.com/threads/truenas-25-installation-on-proxmox-9.177962/) have hit it with TrueNAS 25 on Proxmox 9.

**Fix:** setting the VM's display to **VMware compatible** for the install.

### 4. TrueNAS looked frozen, but wasn't

After installing, the console stopped partway through starting up.

![TrueNAS startup messages, stopped after finding the disks](images/13-truenas-boot.png)

**Cause:** only the picture had stopped. The VM's **Summary** page in Proxmox already showed an IP address, so TrueNAS was running.

**What I learned:** a frozen screen doesn't always mean a frozen machine. Check whether it's on the network before reinstalling anything.

### 5. Attaching the right drive

The VM needed the whole USB drive. Picking the wrong one could have wiped the laptop's own SSD, with Proxmox on it.

![The list of drives by ID, with serial numbers hidden](images/14-drive-list.png)

**Fix:** I used the drive's name from `/dev/disk/by-id/`, not `/dev/sda`. Short names like `sda` can change after a restart, but the ID is built from the drive's own model and serial number.

### 6. TrueNAS didn't come back after a restart

I shut the laptop down and started it again. Proxmox came back by itself, but TrueNAS didn't.

**Cause:** the VM was still stopped. Proxmox only starts a VM by itself if **Start at boot** is turned on for it.

**Fix:** I pressed **Start**, and TrueNAS began booting. It found both disks: the 32 GB system disk and the 2 TB drive. Turning on **Start at boot** in the VM's **Options** makes this automatic.

![TrueNAS starting again in Proxmox, with the 32 GB and 2 TB disks listed](images/15-truenas-restarting.png)

## Future plans

### Immich from anywhere

Both apps are installed. Next I want to connect my phone to Tailscale and check that Immich opens when I'm away from home.

### More RAM

The laptop has 16 GB in two slots. I'd like to go to 32 GB so Immich and a few more VMs can run side by side.

### A separate lab network

I plan to add a pfSense firewall VM and a DNS server, `ns1`. My test VMs will sit behind pfSense on a second virtual switch, away from my home devices.

## Known limits

- **One drive means no protection.** If the 2 TB drive fails, everything on it is lost, so anything important needs a second copy somewhere else.
- **USB is less reliable than an internal drive.** It can disconnect.

## Contact

Yashraj Bhardwaj, [yashrajbly@gmail.com](mailto:yashrajbly@gmail.com)

## About the photos

Serial numbers, hardware IDs and the server's name are hidden. The `192.168.1.x` addresses only work inside my home network.
