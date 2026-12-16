# CrumpleOS changelog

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
