# CrumpleOS changelog

## v1.0.3 (2026-12-25)

### Notifications

- Fixed the Notifications page. The API returns Percent and Path, but the page only looked for lowercase names. It now accepts both formats and shows Free space unavailable when a reading is missing.

## v1.0.2 (2026-12-24)

### Apps

- Fixed an issue that left some apps stopped after reboot even when autostart was enabled. CrumpleOS now starts enabled apps after storage and Docker are ready, starting enabled dependencies first.

- Added **Show updates** to the App Store. The button shows how many updates are available and filters the catalog to those apps.
- CrumpleOS checks for app updates every six hours, even when the store is closed. Failed checks retry after five minutes. Installing an update still requires administrator approval.
- The store and update dialog now show package revisions when an app changes without a version bump.

### Notifications

- System update alerts now stay pending across reboots until Pushover accepts them. CrumpleOS retries temporary delivery failures.
- Added storage space monitoring under **Settings → Notifications**. CrumpleOS checks mounted volumes every five minutes and warns once per volume when free space reaches the configured threshold, which defaults to 10%.
- Optional recovery alerts let you know when free space reaches five percentage points above the warning threshold.

## v1.0.1 (2026-12-23)

### Apps

- Added **Open shell** to the desktop menu for installed apps. Administrators can choose a running container and run commands one line at a time with live output. The shell uses the container's configured user and requires `/bin/sh`.
- Admins can now  mount user-owned folders on mounted volumes under `/media`. Mounts no longer need to be owned by root. Administrators can browse for a folder or enter its path. Existing ownership and permissions continue to control access, and the **Read only** option controls whether the app can write. Save an existing app's settings to switch its mounts to the new handling.

## v1.0.0 (2026-12-22)

### CrumpleVM

- Added **NAT with port forwarding**. Administrators can map TCP or UDP ports on the appliance to guest ports when creating a VM or editing a stopped VM.
- Each rule can listen on a specific appliance IPv4 address or on all IPv4 interfaces. CrumpleVM checks for conflicting assignments and reserved app proxy ports.

### Crumple Desktop

- Crumple Desktop restores the last selected display when it starts, including at boot when automatic startup is enabled. If the CrumpleOS console was selected, the desktop starts in the background.

### Storage

- Single disk systems are now properly supported with a default **CrumpleData** volume for storing data, apps and VMs.

### UI

- Improved UI navigation for storage devices, SMB shares, File Manager and CrumpleVM with semantic lists.

## v0.9.0 (2026-12-20)

### Apps

- The app proxy port range has been extended from 15 to 100.

### Crumple Desktop

- Renamed Entertainment Centre to **Crumple Desktop**. The Standard and Accessibility desktop environments are available under **Settings → Crumple Desktop**. Existing installations and image downloads carry over.
- Administrators can share folders from mounted volumes under `/media`. Shares appear under `/mnt/crumple` in the desktop, with read-only access by default and optional write access subject to host permissions.

### Storage

- Added a **RAID** tab between **Disks** and **Partitions**. Administrators can create RAID 0, 1, 5, 6, and 10 groups from empty data disks and create partitions on managed arrays.
- Added member health and sync progress, consistency checks and repair, spare and replacement disks, failed-member removal, and automatic assembly before storage mounts at boot.

### Network

- Administrators can remove bridges created in CrumpleOS from **Settings → Network**. The adapter returns to a standalone Ethernet connection. NetworkManager rolls back the change if it is not confirmed within 90 seconds.
- Disconnect any virtual machines or other interfaces attached to the bridge before removing it.

## v0.8.1 (2027-12-19)

### Entertainment Centre

- Fixed an issue causing installation and startup to fail.
- Fixed an issue causing startup to fail when USB devices were assigned to Entertainment Centre.

### System Update

- Fixed various UI related inconsistencies.

## v0.8.0 (2027-12-18)

### Entertainment Centre

- Administrators can install a signed Debian XFCE desktop from crumple-os.com in **Settings → Entertainment Centre**. The desktop runs in an unprivileged LXC container on x86-64 appliances and includes Firefox ESR and VLC.
- Enable or disable the desktop, start it automatically at boot, or switch the appliance's monitor between the CrumpleOS console and the desktop.
- Reset the desktop from the cached image without downloading it again. Reset erases desktop files and settings. Removing the Entertainment Centre also deletes the cached image.
- Administrators can assign individual USB peripherals to the desktop. Assignments apply at startup. USB hubs and USB storage devices stay with CrumpleOS.
- A dedicated accessibility edition that starts Orca automatically in XFCE and includes eSpeak NG, the Onboard on-screen keyboard, and a high-contrast theme is included.

## v0.7.0 (2026-12-18)

### System Update

- System update bundles are signed at build time. CrumpleOS verifies the signature before applying manual or online updates.

## v0.6.0 (2026-12-18)

### Apps

- Added an app proxy for apps that don't directly expose their ports via the host. Proxied apps open over HTTPS on dedicated ports using the appliance's existing IP address or hostname. No separate app DNS records are needed.
- Administrators can require CrumpleOS sign-in and grant access to specific users and groups in **App Settings**. Sign-in is required by default.

### System Update

- Added automatic update settings with three modes: **Disabled** (the default), **Download only**, and **Download and install**.
- When enabled, CrumpleOS checks for newer releases every six hours. Download-only mode stages the bundle for manual installation. Automatic installation requires confirmation because it may restart the appliance.

### Setup wizard

- Configure the hostname and optional domain name on the same page during first-run setup.
- Choose **Disabled**, **Download only**, or **Download and install** on the next page. Automatic updates start disabled, and the selected mode takes effect when setup completes.

## v0.5.1 (2012-12-17)

### System

- Improves security by removing root login support as we near stable release.

## v0.5 (2012-12-16)

### Apps

- CrumpleOS now uses its own curated app catalog. Packages with unresolved dependencies, lifecycle hooks, or host requirements are held for review.
- For the first stable release, we recommend a fresh installation. If you reuse a prerelease installation, back up the data you want to keep, reset CrumpleOS settings, and clear old CrumpleOS-managed app data before reinstalling apps.

## v0.4 (2012-12-16)

### File Manager

- Added case-insensitive search for partial file and folder names. Search all mounted volumes or narrow the search to the current folder and its subfolders. Download matching files or open their containing folders directly from the results.

### Apps

- Umbrel-format apps can use variables from declared dependencies. CrumpleOS checks that required apps are installed and running, connects their containers, and prevents removal of apps that are still required.
- Maintained packages can use `crumple-compat.yml` to seed missing data files and set container environment variables in place of reviewed lifecycle hooks.
- The app catalog can load an Umbrel-format archive from a configured HTTPS URL, allowing a hosted CrumpleOS catalog to reuse existing app IDs and preserve installed data.

### CrumpleVM

- Added a Secure Boot setting for UEFI VMs. New UEFI VMs default to Secure Boot off so they can boot unsigned installation ISOs.
- If an installer reports **Access Denied** at UEFI boot, shut down the VM, disable Secure Boot, and select **Installer ISO first**. Changing Secure Boot on an existing VM initializes fresh UEFI variables and can reset its boot entries.

## v0.3 (2012-12-16)

### Notifications

- Administrators can configure Pushover in **Settings → Notifications** and send a test notification after saving their credentials.
- Choose **Off**, **Failures only**, or **Successes and failures** separately for system updates, storage jobs, app jobs, File Manager jobs, CrumpleVM requests, and Shared Folder Sync. Notifications start disabled.

## v0.2 (2026-12-15)

### System Update

- Administrators can check crumple-os.com for new releases from **Settings → System Update**. CrumpleOS offers an online update when the published version is higher than the installed version.
- **Download and install** fetches the update bundle directly to the appliance after confirmation. Manual bundle uploads remain available.

### Live installer

- **Download latest CrumpleOS** fetches the latest published disk image from crumple-os.com. The installer stages and validates it before asking you to choose and confirm a target disk.
- Local uploads support raw `.img`, gzip-compressed `.img.gz`, and XZ-compressed `.img.xz` images. Compressed images are expanded as needed during validation and writing.
- The Alpine installer daemon ships as a single executable with the web interface embedded.
