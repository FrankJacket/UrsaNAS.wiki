# System Settings

This page is about keeping UrsaNAS itself healthy and up to date — not your files. The list on the left of the window has six sections: **Updates**, **Scheduling**, **Date and time**, **Remote access**, **Mobile app API**, and **Configuration backup**.

## Updates

Click **Check for updates** to see if a newer version of UrsaNAS is available, and a separate check for updates to the underlying system software. If one is found, **Update now** installs it — the interface becomes briefly unreachable while the services restart, which is normal.

### Installing system updates

Tick the system packages you want — the box in the table header selects or clears them all at once — then click **Update the selected packages**. While they install, a blue panel shows what is happening: the names of the packages being updated, a moving progress bar, and the latest lines the system prints as it downloads and installs each one. Some updates take several minutes, so you can leave the window open and watch; the list refreshes by itself when it's done.

Packages that belong together are grouped under one friendly name (for example *QEMU*, *ZFS* or *Samba*), with the real package names listed below it.

Some system updates are marked **"Manual only"**: these restart an important service or change the core of the system, so they're never installed automatically, only when you choose to.

## Scheduling

Instead of checking and installing by hand, you can automate it here:

- **Check for updates** — how often UrsaNAS looks for new versions on its own (daily, weekly, or never).
- **Automatic installation** — whether UrsaNAS (and/or system software updates) should install what the last check found, on a day and time you choose. You can also allow it to restart the machine automatically afterwards, if a restart turns out to be needed.

Times you set here are the NAS's own clock, shown at the top of this section.

## Date and time

The NAS's clock is used for everything that runs on a schedule — update checks, [scheduled tasks](Scheduled-Tasks), backups. The current date and time of the NAS are shown at the top of this section.

- **Time zone** — start typing a city or region (for example *Toronto* or *Paris*) and pick it from the list.
- **Synchronize the clock with a time server (NTP)** — when it is on, the NAS keeps its clock right by itself over the Internet, and shows whether it is **Clock synchronized** or **Not synchronized yet**. This is the recommended setting.
  - **Time servers** — leave this empty to use the system's default servers, or enter your own (for example a time server on your local network). Separate several servers with spaces.
- **Set the clock by hand** — only when synchronization is off: choose the date and the time, then save. The clock is only changed if you touched the date or the time, so saving a new time zone alone never moves the clock.

Click **Save** to apply the changes.

## Remote access

**Enable the SSH server** turns on or off the command-line access to the NAS from another computer (for example with `ssh` in a Windows terminal). Next to the switch, UrsaNAS shows whether SSH is **Running** or **Stopped**.

Turning SSH off asks for a confirmation first: anyone who uses it, scripts included, loses that access. The web interface is not affected, so you can always come back here to turn SSH on again. If SSH is not installed on the NAS, this section says so and has no switch.

## Mobile app API

The API is what the UrsaNAS mobile app will use to manage your files. It is **off** by default: nothing listens on its port until you turn on **Enable the mobile app API**. Next to the switch, UrsaNAS shows whether it is **Listening on port 32080** or **Off**.

Turning it on or off asks for a confirmation, then restarts the web interface, so you are signed out for a few seconds. The API uses its own port, 32080, in plain HTTP (no certificate): turn it on only on a trusted local network or behind a VPN. Only administrators can sign in through it. Turning it off closes the port and keeps the devices that already signed in.

## Configuration backup

This downloads a small file with your NAS's **setup** — shares, local accounts, network settings, backup job and [scheduled task](Scheduled-Tasks) definitions, and so on — so you can quickly set everything back up again if the NAS ever needs a full reset. It does **not** contain your actual files, and it never includes account or e-mail passwords (you'll re-enter those after a restore). The text of your [scheduled scripts](Scheduled-Tasks) is included as written: if a script contains a password, so does the file.

Click **Download**, optionally turning on **Protect the ZIP file with a password** first if you'd rather not leave the file unprotected. Keep the downloaded file somewhere safe, separate from the NAS itself.
