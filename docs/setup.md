# Setup guide

How I set up Proxmox and TrueNAS on the laptop. Change the IP addresses, VM number and drive name to match your own.

[Back to the project page](../README.md)

## 1. Check the BIOS

Virtual machines need **Virtualization Technology** set to **Enabled**. On this laptop it's on the **Configuration** page.

![The HP BIOS Configuration page](../images/07-bios-configuration.jpg)

## 2. Install Proxmox

1. Write the Proxmox installer to a USB stick with Rufus.
2. Start the laptop from it and install. **This erases the drive you install it on.**
3. When it asks for network settings, use the **router's** address as the gateway.
4. From another computer, open `https://192.168.1.200:8006`.

The "No valid subscription" popup is only a reminder. Click **OK**.

![The Proxmox subscription reminder](../images/01-subscription-popup.jpg)

The server can be controlled from its own screen or from the web page. These are two separate logins to the same machine, so they don't mirror each other.

![The server's own screen](../images/05-server-console.jpg)

![The Shell in the Proxmox web page](../images/04-web-shell.jpg)

## 3. Test the internet connection

```
ping -c 3 192.168.1.1
ping -c 3 8.8.8.8
ping -c 3 download.proxmox.com
```

- **The first fails:** check the cable and the server's IP address.
- **The second fails:** check the gateway.
- **Only the third fails:** check the DNS servers.

Then, in **Updates** > **Repositories**, disable the `enterprise` entries and add **No-Subscription**.

## 4. Keep it running with the lid closed

```
mkdir -p /etc/systemd/logind.conf.d
nano /etc/systemd/logind.conf.d/lid.conf
```

Paste in the contents of [lid.conf](../config/lid.conf), save, then run:

```
systemctl restart systemd-logind
```

The section name must be `[Login]`, with a capital L. Leave space around the vents, because the laptop runs warmer when closed.

## 5. Create the TrueNAS VM

The free Community Edition is enough. The "Virtualization Integration" it lacks is a business feature, and isn't needed to run TrueNAS inside a VM.

![TrueNAS Enterprise and Community compared](../images/09-truenas-editions.jpg)

Download the TrueNAS ISO under **local** > **ISO Images**, then click **Create VM**.

![The first page of Create VM](../images/10-create-vm-general.jpg)

| Page | Setting |
|---|---|
| General | Name `truenas`, VM ID `100` |
| OS | The TrueNAS ISO |
| System | Machine `q35`, BIOS `OVMF (UEFI)`, **Pre-Enroll keys** unticked, **Qemu Agent** ticked |
| Disks | `32` GB on `local-lvm` |
| CPU | `2` cores (type `host` is an option if you want the real processor's full features) |
| Memory | `8192` MB, **Ballooning** unticked |
| Network | `vmbr0` |

![The Disks page of Create VM](../images/11-create-vm-disks.jpg)

## 6. Install TrueNAS

1. If the console shows stripes, set **Hardware** > **Display** to **VMware compatible**.
2. Choose **Install/Upgrade** and select the 32 GB disk.
3. Set a password for `truenas_admin`.
4. Shut the VM down, remove the ISO from **CD/DVD Drive**, and start it again.
5. Open the address shown on the VM's **Summary** page.

## 7. Attach the 2 TB drive

Shut the VM down, then list the drives in the Proxmox Shell:

```
ls -l /dev/disk/by-id/ | grep -v part
```

Attach the right one by its ID:

```
qm set 100 --scsi1 /dev/disk/by-id/YOUR-DRIVE-ID,serial=HDD2TB
```

Check the name twice. The laptop's own drive is in the same list.

## 8. Create the storage and share it

1. **Storage** > **Create Pool**, with a **Stripe** layout for a single drive. **This erases the drive.**
2. **Credentials** > **Users** > **Add**, with SMB access on.
3. **Datasets** > **Add Dataset**, with the **SMB** preset.
4. On a Windows PC, open `\\` followed by the TrueNAS IP address.
