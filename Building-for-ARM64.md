# Building for ARM64 (unsupported)

UrsaNAS is published and supported for 64-bit x86 computers only. **No ARM64 package is distributed**, but you can build one yourself from the sources, for instance to try UrsaNAS on a Raspberry Pi. This page is for someone who is comfortable with a Linux terminal.

> **Unsupported** means that ARM64 is not part of the normal testing of each release: something that works today may stop working in a later version. Don't rely on it for your only copy of important files.

## What has been tried

- A **Raspberry Pi 4** running the 64-bit Raspberry Pi OS (based on Debian 13), started from a USB SSD, with about 4 GB of memory.
- The package was built on an x86 computer, with WSL (Windows Subsystem for Linux). It did not need an ARM64 computer. **Building directly on an ARM64 machine has not been tried.**
- The following were checked and behaved as expected: the dashboard, the *Disks* page, a user and a shared folder opened from a Windows PC, a scheduled script, a small Docker application, remote storage with OneDrive, and the read-only network page.

Other ARM64 boards and distributions have not been tried.

## What is different on ARM64

| Feature | On ARM64 |
|---|---|
| ZFS (pools and datasets) | **Not installed** by the installer, and not tested. What depends on ZFS, such as snapshots and pool scrubs, is not available. |
| [Virtual machines](Virtual-Machines) | **Not supported.** The page says so. |
| Updating UrsaNAS from [System Settings](System-Settings) | **Not available.** UrsaNAS still tells you when a newer version exists, but you build and install it yourself: see [Updating](#updating). |
| Docker applications | Only images published for ARM64 run. |
| [Network](Network) | Read-only when the system manages the network with NetworkManager, as Raspberry Pi OS does. |

## What you need

**To build the package**, a Linux computer, or Windows with WSL, with:

- an internet connection;
- Git;
- the [.NET 10 SDK](https://learn.microsoft.com/dotnet/core/install/linux).

**To run UrsaNAS**, an ARM64 machine with a fresh 64-bit Linux system of the Debian family (a 32-bit system does not work), a user with `sudo` rights, an SSH server and an internet connection. The advice in [Installing UrsaNAS](Installing-UrsaNAS) about memory, a fixed address and empty data disks also applies. The installer adds many packages and services to the system, so use a machine that you can reinstall.

## 1. Get the sources

Choose a version on the [Releases page](https://github.com/FrankJacket/UrsaNAS/releases). It must be **newer than 1.0.2**: earlier sources cannot be built or installed this way. In the commands below, replace `<version>` with its number, such as `1.2.3`.

```bash
git clone --branch v<version> --recurse-submodules https://github.com/FrankJacket/UrsaNAS.git
cd UrsaNAS
```

Use `git clone` with `--recurse-submodules`. UrsaNAS includes two other projects (Git *submodules*), and the ZIP file that GitHub offers does not contain them.

With WSL, run these commands inside WSL, preferably in your Linux home folder, so that the scripts keep Linux line endings.

## 2. Build the package

```bash
sh deploy/build-package.sh arm64 <version>
```

Give the number of the version you cloned, without the `v`: UrsaNAS compares it with the published releases to tell you whether a newer one exists.

The first build downloads the libraries it needs and takes a few minutes. Compiler warnings can appear. The build has succeeded when it ends with a line starting with `Package:`. It creates two files:

- `artifacts-package/ursanas-<version>-linux-arm64.tar.gz`, the package;
- the same name followed by `.sha256`, its checksum.

The script only builds: it does not publish or install anything. After a build, `git status` may report new `obj-linux/` and `bin-linux/` folders in the submodules. They only hold build files and you can ignore them.

## 3. Install it

Copy the package to the ARM64 machine, from the `UrsaNAS` folder:

```bash
scp artifacts-package/ursanas-<version>-linux-arm64.tar.gz <user>@<nas-address>:
```

Then connect to the machine (`ssh <user>@<nas-address>`) and run:

```bash
tar -xzf ursanas-<version>-linux-arm64.tar.gz
sudo sh ursanas-<version>-linux-arm64/install.sh
```

The installer warns you that ARM64 is not officially supported; this is expected. It stops before changing anything if the package was built for another processor. A warning that one Docker Compose package could not be installed is harmless when the installer then installs the other one successfully.

When it finishes, it prints the address of the interface. Open it in a browser and **create the first administrator right away**, then continue with [Getting Started](Getting-Started).

> Install from the package you built. The one-line installation command of [Install.md](https://github.com/FrankJacket/UrsaNAS/blob/master/Install.md) downloads a published x86 package, so on ARM64 it refuses to continue. The installation ISO is for x86 only.

## Updating

Build the newer version, then install it over the old one. Accounts, shares and settings are kept. Unlike an update from the interface on x86, **the previous version is not restored automatically** if something goes wrong, so first save a copy of the configuration from [System Settings](System-Settings).

On the computer that builds, in the `UrsaNAS` folder:

```bash
git fetch --tags
git checkout v<version>
git submodule update --init --recursive
sh deploy/build-package.sh arm64 <version>
```

Then copy the new package to the machine and install it as in [step 3](#3-install-it).

## If something goes wrong

| Message or symptom | What to do |
|---|---|
| *the Git submodules are missing* | Run `git submodule update --init --recursive`, then build again. If you downloaded a ZIP file, use `git clone` instead. |
| *the .NET 10 SDK was not found* | Install the .NET 10 SDK, and check that `dotnet --list-sdks` shows a version 10. |
| *this package was not built for this machine* | Build again with `arm64` as the first value. |
| *only x86-64 (amd64) is supported, and ARM64 from the sources* | The system on the machine is not a 64-bit ARM system (it may be 32-bit). Install a 64-bit one. |
| UrsaNAS does not start | On the machine, run `journalctl -u ursanas-agent -u ursanas-web -n 50`. |

For other problems, see [Troubleshooting](Troubleshooting). To uninstall, follow the *Uninstalling* section of [Install.md](https://github.com/FrankJacket/UrsaNAS/blob/master/Install.md).
