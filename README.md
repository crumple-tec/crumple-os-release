# CrumpleOS

CrumpleOS is a Debian-based operating system for a home NAS or small server. Its browser dashboard manages storage, file sharing, network connections, Docker apps, virtual machines, and an optional desktop for a connected monitor. You can install it on an x86-64 machine using the CrumpleOS live installer.

See the [changelog](changelog.md) for release notes.

## Getting started

1. **Install the OS.** If CrumpleOS is already installed, skip to the next step. Otherwise, obtain the CrumpleOS disk image and the matching installer ISO and access details from your distributor. Follow the [live installer guide](installer/README.md) to write the disk image (`.img`, `.img.gz`, or `.img.xz`) to your target disk. Installation replaces the contents of that disk.
2. **Open the dashboard.** Connect the machine to the network and open `https://crumple.local/` if local discovery resolves it. Otherwise, look up the machine's address in your router's DHCP leases and use `https://<appliance-ip>/`. CrumpleOS generates a self-signed certificate on first boot, so verify the appliance's identity before accepting a browser certificate exception.
3. **Complete setup.** On the welcome page, select **Setup**, enter your name, username, and password, then choose the device hostname and optional domain name. On the next screen, choose how to handle automatic updates. The final screen opens the dashboard. Use the appliance's IP address if local discovery has yet to pick up the new hostname.
4. **Prepare data storage.** Use the built-in CrumpleData volume, or open **Settings → Storage** and mount a partition on a separate data disk. Open **Locations** to configure where Docker apps, VM disks, and ISO images should live.
5. **Enable services as needed.** The **Services** page controls the Web UI, SSH, SMB, Tailscale remote access, and Shared Folder Sync.

## Using the appliance

### Resource monitor

Sign in as an administrator and select **Resource monitor** in the main navigation. The page refreshes every two seconds and shows CPU usage, memory and swap usage, and the receive and send rates for each network interface. CPU usage and network rates appear after the second reading.

Choose **Pause updates** to keep the current readings on screen. Choose **Resume updates** to start measuring again.

### Performance and swap

Sign in as an administrator and open **Settings → Performance**. CrumpleOS enables a 2 GiB swap file by default. The page shows whether the file is active, its size and how much is in use.

To resize it, enter a value from 256 to 16384 MiB and select **Save changes**. To release the space, clear **Enable swap** and save. Changes take effect without restarting. CrumpleOS restores your settings at boot.

Resizing requires room for the old and new files at the same time, plus 512 MiB of free system storage. If the system cannot move swapped data back into memory, close some apps and try again.

### Storage and File Manager

**Settings → Storage** has five tabs.

**CrumpleData** is the built-in volume on the system disk. Use its **Files** folder in File Manager and select **CrumpleData** in **Storage Locations** for apps, VMs, or ISO images. It is mounted at `/media/CrumpleData` and linked from `/mnt/CrumpleData`. It persists across restarts and system updates.

| Tab | What you can do |
| --- | --- |
| **Disks** | Inspect device names, sizes, and storage types. Create a partition table or erase a selected data drive. |
| **RAID** | Create Linux software RAID groups and view member disks, degraded status, and sync progress. |
| **iSCSI** | Connect to targets, view and rescan logical units (LUNs), and create GPT partition tables. |
| **Partitions** | Inspect capacity and filesystem usage. Create, format, mount, unmount, or delete ext4 and Btrfs partitions on disks, CrumpleOS RAID groups, and connected iSCSI LUNs. |
| **Locations** | Choose mounted volumes for application data and VM disks, and configure the ISO image library. |

Managed partitions mount by partition UUID under `/media/<filesystem-label>`. The persistent mount table is `/etc/crumple/storage/fstab`. At boot, `crumple-storage.service` uses it to restore mounts. Pick distinct filesystem labels so mount paths stay unambiguous. Back up a drive before erasing it, replacing its partition table, formatting it, or deleting partitions.

To create a RAID group, select empty data disks and choose RAID 0, 1, 5, 6, or 10. RAID 0 has no redundancy. After any initial sync completes, create a partition table on the RAID group and add partitions from the **Partitions** tab. CrumpleOS assembles its configured groups before mounting storage at boot.

For redundant groups, admins can check or repair consistency, add spare or replacement disks, mark a member failed, and remove failed or spare members. A degraded group can rebuild onto an added disk. Use **Refresh** to check progress and **Assemble offline groups** after reconnecting group members. Clear the group's partitions and filesystem signatures before deleting it. Arrays managed outside CrumpleOS appear for inspection.

#### Connect to iSCSI storage

1. Reserve the LUN for this appliance. In **Settings → Storage → iSCSI**, enter the target IQN, portal IP address, and port. The default port is 3260.
2. If the target requires one-way CHAP, select **Use CHAP authentication** and enter the username and password without spaces. Select **Connect**. CrumpleOS saves the connection and credentials for automatic reconnection before boot mounts.
3. Check the LUN number, device, and size. Use **Rescan LUNs** after changing the target's storage. For an empty LUN, select **Create partition table** to initialise GPT. Replacing an existing table removes its partition layout.
4. Select **New partition** on the LUN or in **Partitions**. Choose the size, ext4 or Btrfs, and a unique label. For an existing partition, select **Format** only if you intend to erase its contents. Select **Mount** to make the labelled filesystem available under `/media`.

Before selecting **Disconnect and forget**, stop using the target and unmount its partitions in **Partitions**. Unmounting also removes the boot mount. Use **Reconnect** for an offline target to reuse its saved settings. Whole-drive erase and software RAID are unavailable for iSCSI LUNs.

**File Manager** is available to signed-in users. Browse mounted volumes, upload and download files, create folders, and use multiselect, cut, copy, paste, rename, and delete. Uploads and folder creation require a destination inside a mounted volume. Linux ownership and permissions govern access. Uploaded files and newly created folders are owned by the signed-in user who created them.

Use **Search by name** to find files and folders by part of their name. From **Mounted storage**, search covers all mounted volumes. From a folder, it covers that folder and its subfolders. Use the results to download a file, open a folder, or jump to the containing folder. Search follows the same access permissions as browsing.

#### Compress and extract files

Inside a mounted volume, select one or more files or folders and choose **Compress**. Enter a name for the ZIP archive and confirm. File Manager creates one archive in the current folder and adds the `.zip` extension if needed.

To unpack a ZIP, TAR, TAR.GZ or TGZ archive, select it and choose **Extract**. Enter a name for a new folder in the current directory and confirm. Both actions use your account permissions and stop if the destination already exists. Extraction rejects paths that escape the destination, links and special files.

#### Mount a remote SMB share

1. In **File Manager**, select **Mount SMB share**. Enter the SMB 3 server's hostname or IPv4 address and the share name separately. For `//nas.local/Photos`, enter `nas.local` and `Photos`.
2. Choose a mount name of up to 40 letters, digits, underscores or hyphens, starting with a letter or digit.
3. Enter your account details for the remote server and its domain if needed. If the server allows guest access, select **Connect as guest**. Select **Read only** to prevent writes through this connection.
4. Select **Mount share**. The share opens in File Manager and appears under **Mounted volumes** for your account. The remote server's permissions still apply.

Finish any file transfers before selecting **Disconnect** next to the share. Connections end at reboot. CrumpleOS does not save your password for reconnection.

### Networking and system settings

- **Network** manages NetworkManager interfaces and saved connections. Edit IPv4 assignment (automatic/DHCP or manual), DNS, and adapter MTU where supported. Set the hostname and optional DNS domain. To make a host bridge available to CrumpleVM, select an adapter in Network settings and confirm the change while the dashboard is reachable.
- To remove a bridge, disconnect any VMs using it, then choose **Remove bridge** and **Confirm removal** under **Settings → Network → Network bridges**. The adapter returns to a standalone Ethernet connection. If you lose access before confirming, NetworkManager rolls the change back after 90 seconds.
- **Users and groups** manages accounts and memberships used by appliance services. Administrative settings, shutdown, and reboot require an administrator account.
- **System Update** can check crumple-os.com for a release newer than the installed version. Review the version and confirm to download and install it. Automatic updates are disabled by default. Choose **Download only** to stage each new release for manual installation or **Download and install** to apply updates automatically and restart. You can also upload a Rugix `.rugixb` bundle through the browser. CrumpleOS verifies the bundle signature against the update certificate installed with the OS.
- **Factory Reset** clears persistent appliance state, including CrumpleData, and reboots into first-run setup. Accounts, saved network configuration, and mount entries are removed. Files on separately managed data disks remain on those disks. Back up the settings and data you need before resetting.

### Date and Time

Sign in as an administrator and open **Settings → Date and Time**. Check the local time and synchronization status on the appliance, then choose a time zone. Scheduled tasks use server time by default.

Keep **Synchronize automatically over the network** selected to use network time. To set the clock manually, clear the checkbox and enter the date and time in the selected time zone. Leave the field blank to keep the current clock time. If a daylight-saving transition skips or repeats the time you entered, choose another time.

Select **Save changes**. CrumpleOS restores the time zone and synchronization mode at startup.

### Scheduled Tasks

Sign in as an administrator and open **Settings → Scheduled Tasks**. Select **Add task**, name the task and choose a CrumpleOS account under **Run as**. Enter a systemd calendar expression under **Schedule**. For example, `Mon..Fri 08:00:00` runs at 8 am on weekdays in the server's local time. You can also use `hourly` or `daily`.

Enter a shell command and select **Save task**. CrumpleOS runs the command with `/bin/sh` in the selected user's home directory. Use absolute paths for mounted storage, such as `/media/Library`, and make sure the account can access the files.

Select **Run now** to start a task manually, even when its schedule is disabled. Select **Refresh** to check the next run and the last recorded result. Use **Edit** to change the command, account or schedule. **Disable** and **Delete** stop future scheduled runs. A command already running continues.

CrumpleOS restores enabled timers at startup. If a timer missed one or more scheduled runs while the appliance was off, systemd starts the task once when the timer resumes.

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

- **App Store** uses the maintained CrumpleOS catalog. Configure an application volume before installing apps. CrumpleOS uses Docker Compose to run curated app definitions and stores app data beneath `CrumpleApps` on the selected volume. A desktop app icon opens its web interface. The administrator options menu provides start and stop, autostart, settings, logs, and uninstall. App settings let you edit environment variables and mount existing folders from your storage. The store marks available updates and lets administrators review and apply them.
- **CrumpleVM** uses libvirt and QEMU. Configure VM storage and the ISO library in **Settings → Storage → Locations**. Create a VM with its basic hardware and boot settings, then edit advanced settings as needed. Use the browser console for interactive access. Choose a host bridge for bridged networking when one has been configured. VM files are stored under `CrumpleVM` on the selected volume.
- To forward ports, edit a stopped VM and select **NAT with port forwarding**. Add a TCP or UDP rule with the appliance's host port and the guest service's port. Optionally enter the appliance IPv4 address to listen on. Leave it blank to listen on all IPv4 interfaces. When switching from **Default NAT**, configure the guest to obtain its network settings automatically. Start the VM and connect from another machine using the appliance's IPv4 address and the host port.

#### Uninstall an app

As an administrator, select **Uninstall** from the desktop app menu or the App Store. Both options are unchecked by default. Select either or both before confirming.

- **Remove app data** permanently deletes the app’s saved files and settings. Shared storage is preserved.
- **Remove Docker images** removes images used by the app’s containers. CrumpleOS keeps images used by other containers, including stopped ones. Reinstalling may require another download.

#### Import a virtual machine

1. Shut down the original VM. Place its standalone, unencrypted disk image on a mounted volume under `/media`. Supported extensions are `.img`, `.raw`, `.qcow2`, `.vhd`, `.vhdx` and `.vmdk`. Export a single self-contained disk first if the image depends on a backing file or separate extents.
2. Open **CrumpleVM → Import VM**. Select **Browse disk images** or enter the image path, such as `/media/Data/Images/server.qcow2`.
3. Enter the VM name, CPU count and RAM. Match the original BIOS or UEFI firmware and choose SATA or VirtIO. The guest needs VirtIO disk drivers to boot from a VirtIO disk. Choose the network settings and select **Import VM**.
4. Check the import status on the CrumpleVM page. You can leave the page while the import runs. When the VM appears, select **Start** and open its console to check that it boots.

CrumpleVM creates a new VM from the disk image. The source stays intact. Allow space on the VM storage volume for both the temporary copy and the converted QCOW2 disk during import.

### Crumple Desktop

On an x86-64 appliance with a local display, sign in as an administrator and open **Settings → Crumple Desktop**. Choose **Install Standard** or **Install Accessibility**. CrumpleOS fetches the selected environment from crumple-os.com and verifies its signature. Both environments include Firefox ESR and VLC and run Debian XFCE in an unprivileged LXC container. The desktop uses software rendering and the appliance's monitor, keyboard, mouse, and audio output.

The Accessibility environment starts **Orca** automatically when the desktop session opens. It includes eSpeak NG, the Onboard on-screen keyboard, a high-contrast theme, and XFCE's accessibility settings.

Select **Enable** to start the desktop. Use **Show Crumple Desktop** or **Show CrumpleOS console** to switch the monitor. From the local keyboard, use **Ctrl+Alt+F1** to show the console or **Ctrl+Alt+F8** to show the desktop. Crumple Desktop restores the last selected display when it starts, including when **Start automatically at boot** is enabled. **Disable** stops the desktop and clears automatic startup.

Under **Shared folders**, enter a directory on a mounted volume, such as `/media/Data/Movies`, and choose a name for it inside the desktop. Shares are read-only by default. Start or restart the desktop to access them under `/mnt/crumple/<name>`. Host permissions still apply to the desktop account, which uses UID and GID `1001000` on the host. Removing a share takes effect at the next start and keeps its files on the host.

**Reset desktop** erases desktop files and settings and restores the installed environment from its cached factory image. To switch environments, back up the desktop files you want to keep, select **Remove Crumple Desktop**, and install the other environment.

Under **USB devices**, select the connected peripherals to give the desktop direct USB access, then choose **Save USB assignments**. Start or restart the desktop to apply the changes. Assignments follow the device on the same physical port. If you unplug a device that the running desktop has access to, CrumpleOS stops the desktop to release the assignment. USB hubs and USB storage devices are excluded. Some devices also need software in the desktop that supports direct USB access.

## Troubleshooting

On the appliance, use the journal to distinguish a web listener problem from an API or privileged daemon problem. Add `-f` to follow a unit while reproducing the issue.

```sh
sudo journalctl -b -u crumple-uid -u crumpled -u crumple-systemd
sudo journalctl -b -u crumple-storage -u crumple-smb
sudo journalctl -b -u crumple-update
sudo journalctl -b -u crumple-desktop -u crumple-desktop-display -u crumple-desktop-audio
sudo journalctl -b -u crumple-desktop-extract --no-pager -l
```

- If local discovery fails after a hostname change, connect by IP while you check name resolution.
- If a volume is missing after reboot, check that the disk is attached and its filesystem UUID still matches the entry in `/etc/crumple/storage/fstab`.
- If an SMB share opens but folders inside it are inaccessible, check both the SMB grants and the filesystem permissions on the directory and its parents.
- If an app fails to start, open **View logs** from its desktop options menu and check that its configured storage and volume mounts are online.
