# Installing UrsaNAS

This page is for whoever sets up the machine that will run UrsaNAS — it assumes you're comfortable installing an operating system and typing a few commands in a terminal. Once UrsaNAS itself is installed, nothing else in this wiki needs that: the rest is all done from the web interface. If this isn't something you're comfortable doing yourself, ask someone who is to do this part for you.

The full, step-by-step instructions are in **[Install.md](https://github.com/FrankJacket/UrsaNAS/blob/master/Install.md)**, kept next to the program so that it always matches the version you install. In short:

1. **Prepare the machine.** Install a 64-bit (x86) **Linux server** system — UrsaNAS has been tested on **Debian 13+** and **Ubuntu Server 26.04**. Choose the server edition, without a graphical desktop: UrsaNAS is managed entirely from its web page on another device. Give the machine a fixed address, and at least 2 CPU cores and 4 GB of memory (2 GB is the minimum). On a virtual machine, give it a *fixed* amount of memory; with Hyper-V, switch off *Dynamic Memory*.
2. **Run the installer** on the machine, as described in [Install.md](https://github.com/FrankJacket/UrsaNAS/blob/master/Install.md). It takes a few minutes (longer on Debian, where the ZFS module is compiled) and prints the address of the interface when it's done.
3. **Leave your data disks empty and unmounted.** You prepare them later from the web interface — see [Storage](Storage).

## ARM64 machines

UrsaNAS is published and supported for x86 only. To try it on an ARM64 machine, such as a Raspberry Pi, you have to build it yourself, and some features are missing: see **[Building for ARM64 (unsupported)](Building-for-ARM64)**.

## Next

Once the installer finishes and prints an address, continue with **[Getting Started](Getting-Started)** to sign in and start setting things up.
