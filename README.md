# CrumpleOS

CrumpleOS is a Debian-based operating system for a home NAS or small server. Its browser dashboard manages storage, file sharing, network connections, Docker apps, and virtual machines. You can install it on an x86-64 machine using the CrumpleOS live installer.

## Getting started

1. **Install the OS.** If CrumpleOS is already installed, skip to the next step. Otherwise, obtain the CrumpleOS disk image and the matching installer ISO and access details from your distributor. Follow the [live installer guide](installer/README.md) to write the disk image (`.img`, `.img.gz`, or `.img.xz`) to your target disk. Installation replaces the contents of that disk.
2. **Open the dashboard.** Connect the machine to the network and open `https://crumple.local/` if local discovery resolves it. Otherwise, look up the machine's address in your router's DHCP leases and use `https://<appliance-ip>/`. CrumpleOS generates a self-signed certificate on first boot, so verify the appliance's identity before accepting a browser certificate exception.
3. **Complete setup.** On the welcome page, select **Setup**, enter your name, username, and password, then choose the device hostname and optional domain name. On the next screen, choose how to handle automatic updates. The final screen opens the dashboard. Use the appliance's IP address if local discovery has yet to pick up the new hostname.
4. **Prepare data storage.** In **Settings → Storage**, create or select a partition on a data disk and mount it. Open **Locations** to configure where Docker apps, VM disks, and ISO images should live.
5. **Enable services as needed.** The **Services** page controls the Web UI, SSH, SMB, Tailscale remote access, and Shared Folder Sync.

## Using the appliance

### Storage and File Manager

**Settings → Storage** has three tabs.

| Tab | What you can do |
| --- | --- |
| **Disks** | Inspect device names, sizes, and storage types. Create a partition table or erase a selected data drive. |
| **Partitions** | Inspect filesystem labels, total capacity, and used and free space where available. Create, format, mount, unmount, or delete partitions. New partitions support ext4 and Btrfs. |
| **Locations** | Choose mounted volumes for application data and VM disks, and configure the ISO image library. |

Managed partitions mount by filesystem UUID under `/media/<filesystem-label>`. The persistent mount table is `/etc/crumple/storage/fstab`. At boot, `crumple-storage.service` uses it to restore mounts. Pick distinct filesystem labels so mount paths stay unambiguous. Back up a drive before erasing it, replacing its partition table, formatting it, or deleting partitions.

**File Manager** is available to signed-in users. Browse mounted volumes, upload and download files, create folders, and use multiselect, cut, copy, paste, rename, and delete. Uploads and folder creation require a destination inside a mounted volume. Linux ownership and permissions govern access. Uploaded files and newly created folders are owned by the signed-in user who created them.

Use **Search by name** to find files and folders by part of their name. From **Mounted storage**, search covers all mounted volumes. From a folder, it covers that folder and its subfolders. Use the results to download a file, open a folder, or jump to the containing folder. Search follows the same access permissions as browsing.

### Networking and system settings

- **Network** manages NetworkManager interfaces and saved connections. Edit IPv4 assignment (automatic/DHCP or manual), DNS, and adapter MTU where supported. Set the hostname and optional DNS domain. To make a host bridge available to CrumpleVM, select an adapter in Network settings and confirm the change while the dashboard is reachable.
- **Users and groups** manages accounts and memberships used by appliance services. Administrative settings, shutdown, and reboot require an administrator account.
- **System Update** can check crumple-os.com for a release newer than the installed version. Review the version and confirm to download and install it. Automatic updates are disabled by default. Choose **Download only** to stage each new release for manual installation or **Download and install** to apply updates automatically and restart. You can also upload a Rugix `.rugixb` bundle through the browser. This update method skips bundle verification. Use only an update bundle supplied through your trusted distribution channel.
- **Factory Reset** clears persistent appliance state and reboots into first-run setup. Accounts, saved network configuration, and mount entries are removed. Files on separately managed data disks remain on those disks. Back up the settings and data you need before resetting.

### Services

| Tab | What it controls |
| --- | --- |
| **Web UI** | Daemon status, HTTP-to-HTTPS redirection, and TLS certificate reload. |
| **SSH Server** | Whether the appliance SSH service is enabled. |
| **SMB** | Samba enablement, workgroup, supported SMB protocol range, and network discovery. Share a whole mounted volume or an existing directory within one. Assign user or group access with read-only or read/write permissions. Filesystem permissions also apply inside a share. |
| **Remote** | Enable Tailscale and open its web console to connect the appliance to a Tailnet. Disable it when remote access is unnecessary. |
| **Shared Folder Sync** | Create, edit, pause, or remove scheduled rsync jobs. Jobs can push, pull, or run in both directions. |

**Settings → Notifications** lets administrators enable Pushover with an application token and a user or group key. Choose off, failures only, or successes and failures for system updates, storage jobs, app jobs, File Manager jobs, CrumpleVM requests, and Shared Folder Sync. Save the credentials before sending a test notification.

### Apps and virtual machines

- **App Store** uses the maintained CrumpleOS catalog. Configure an application volume before installing apps. CrumpleOS uses Docker Compose to run curated app definitions and stores app data beneath `CrumpleApps` on the selected volume. A desktop app icon opens its web interface. The administrator options menu provides start and stop, autostart, settings, logs, and uninstall with an optional app-data removal checkbox. App settings let you edit environment variables and mount existing folders from your storage. The store marks available updates and lets administrators review and apply them.
- **CrumpleVM** uses libvirt and QEMU. Configure VM storage and the ISO library in **Settings → Storage → Locations**. Create a VM with its basic hardware and boot settings, then edit advanced settings as needed. Use the browser console for interactive access. Choose a host bridge for bridged networking when one has been configured. VM files are stored under `CrumpleVM` on the selected volume.

## Troubleshooting

On the appliance, use the journal to distinguish a web listener problem from an API or privileged daemon problem. Add `-f` to follow a unit while reproducing the issue.

```sh
sudo journalctl -b -u crumple-uid -u crumpled -u crumple-systemd
sudo journalctl -b -u crumple-storage -u crumple-smb
sudo journalctl -b -u crumple-update
```

- If local discovery fails after a hostname change, connect by IP while you check name resolution.
- If a volume is missing after reboot, check that the disk is attached and its filesystem UUID still matches the entry in `/etc/crumple/storage/fstab`.
- If an SMB share opens but folders inside it are inaccessible, check both the SMB grants and the filesystem permissions on the directory and its parents.
- If an app fails to start, open **View logs** from its desktop options menu and check that its configured storage and volume mounts are online.
