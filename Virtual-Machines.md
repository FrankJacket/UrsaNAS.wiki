# Virtual Machines

A virtual machine (VM) is a full, separate computer that runs inside your NAS — with its own operating system, like Windows or another Linux. It's useful for running software that needs a dedicated, isolated environment, separate from the NAS itself.

## Before you start

This page will tell you if something needs to be enabled first — for example, a setting in your machine's BIOS/UEFI called **virtualization**, which needs to be turned on for virtual machines to run at a usable speed. The page explains what to do and re-checks automatically every few seconds.

## Creating a machine

Click **Create a machine**, give it processors, memory and disk space, and point it at an installation image (an `.iso` file) for the operating system you want to install. The new machine starts up from that image, just like a brand-new physical computer would — you install its operating system the normal way, through its own console.

**Disk storage** opens the folder window: choose the folder, on a [volume](Storage#volumes), where the disk file (`.qcow2`) is created, and create a new sub-folder there if you need one. The installation image is used where it is: it is not copied next to the disk.

## One window for everything

The **Virtual machines** window shows the list of your machines. Open a machine to see its details, and open its console, all without leaving the window: a back button takes you to the previous screen. A machine's details are split into tabs — **Summary**, **Hardware**, **Options** and **Snapshots** — and a long tab scrolls inside the window while the tabs stay in place.

## Disks and drives

The **Hardware** tab lists the machine's disks and drives. Stop the machine first, then:

- **Add a disk** creates a new disk of the size you choose. To use a disk image that already exists (for example one you moved or copied from elsewhere), fill in **Existing disk image (.qcow2)** with its path, or click the folder icon to choose it: the machine then uses that file and no new disk is created.
- **Change the file** (on a hard disk) makes the disk use another `.qcow2` file. Use it after moving the file, for example when its drive is now mounted somewhere else. UrsaNAS does not copy anything: move or copy the file first, then choose it.
- **Resize** makes a disk bigger (never smaller); the system inside must then extend its partition.
- **Remove** takes a disk away from the machine. Its file is only deleted when UrsaNAS created it in its own disk folder; an image you chose on a drive is never deleted.

The image file must be a `.qcow2` file on a mounted drive. At every start, UrsaNAS opens the folders above the image just enough for the virtual machine to reach it; their content stays as private as before.

## Using a machine

- **Console** opens a screen for the machine, so you can see and interact with it as if you were sitting in front of it.
- **Start** / **Shut down** work like the power button on a real computer — shut down is the polite way, giving the machine's own operating system a chance to close things properly.
- **Power off** cuts power immediately, like pulling the plug: only use it if the machine is stuck and won't shut down normally, since anything unsaved inside it will be lost.
- **Delete** removes the machine and its virtual disk for good; the installation image itself is kept, so you can create another machine from it later.
