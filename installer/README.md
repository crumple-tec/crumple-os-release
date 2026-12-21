# Install CrumpleOS

The live installer runs in RAM and is controlled from a browser. Have the installer ISO, the access details supplied with that ISO, ready. For offline installation, also have a CrumpleOS disk image ready. Keep the access token private.

## Run the installer

1. Boot the x86-64 machine from the installer ISO and attach wired Ethernet with DHCP.
2. Find the lease for `crumple-installer` in your router. In your browser, open `https://<installer-ip>:8443/`. Compare the self-signed certificate fingerprint with the access file before entering the token.
3. Select **Download latest CrumpleOS** if the installer has internet access, or upload a raw `.img`, gzip-compressed `.img.gz`, or XZ-compressed `.img.xz` disk image. The optional SHA-256 is for the file as uploaded. The image is staged in RAM, so its uploaded size must fit within the limit shown in the wizard.
4. Select an unused target disk. Confirm the exact disk by typing the displayed phrase. The installer clears partition-table signatures, writes the expanded image with `dd`, flushes it, and verifies the written bytes against the staged image.
5. Use **Shut down installer** when verification completes, remove the boot media, and start the machine from the installed disk.

The disk list excludes mounted disks, active device-mapper members, and read-only disks. Disks with incompatible logical sector sizes or insufficient capacity cannot be selected. Installation replaces the disk contents. The partition-table wipe does not perform a secure erase.

After reboot, follow [Getting started](../README.md#getting-started) to open the dashboard and complete setup.
