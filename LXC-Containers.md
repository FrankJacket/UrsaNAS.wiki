# LXC Containers

A system container is like a small Linux computer that runs inside your NAS. It is much lighter than a [virtual machine](Virtual-Machines), because it shares the NAS's own Linux kernel — so it can only run Linux. Unlike a [Docker app](Docker-Apps), which is ready-made, you use a system container the way you would use any Linux computer: you install and update software inside it yourself.

If the page says LXC is not installed, run the UrsaNAS installer again on the NAS (see [Installing UrsaNAS](Installing-UrsaNAS)). Containers are not available on ARM64.

The **LXC containers** window has a menu down the left side with two sections: **Containers** and **[Images](#images)**.

## Creating a container

In the **Containers** section, click **Create a container**, then choose:

- **Name**: letters, digits and `-`.
- **Distribution** and **Version**: the Linux system the container starts with. It is downloaded from images.linuxcontainers.org, so the NAS needs Internet access, and this can take a few minutes.
- **Network**:
  - **Private network (NAT)**: the container can reach your network and the Internet, but your other devices cannot connect to it directly.
  - **Bridge**: the container joins your home network with its own address, like another computer. This choice appears only if the NAS already has a network bridge.
- **Storage location**: where the container's files are kept — the system disk, a ZFS pool, or **A folder of a share or of a disk**: click the folder icon and choose the folder (a sub-folder can be created there). The container's folder is named after the container. The disk must be formatted in ext4, XFS, Btrfs or ZFS, not exFAT or NTFS.
- **Privileged container**: leave it unchecked unless you need it. By default, the administrator account inside a container has no special rights on the NAS itself. In a privileged container it has almost the same rights as on the NAS, so only use it for software you trust.

The new container is stopped. Click **Start** to run it.

## Images

An image is the Linux system a new container starts with. The NAS keeps a **copy** of each image it downloads, and creates the next containers from it. Privileged and unprivileged containers each have **their own copies**, so the same version can appear twice in the list.

The **Images** section shows for each copy the kind of containers that use it (**Used by**), its size, the date of this version of the image (**Image date**) and **Cache expires**:

- Until that date, a new container is made from the copy, even if a newer version exists. The list then shows **Newer version available**.
- After it, the copy is marked **Expired** and the next creation downloads the image again. The copy is not deleted by itself. This date says nothing about how long the Linux distribution is supported.

What you can do:

- **Download an image** fetches an image in advance, without creating a container. Choose the distribution, the version and the kind of containers that will use it.
- **Create a container** (on a line) opens the creation window with that image and that kind of container already chosen. It is greyed out if the image is no longer offered for download, or if the list of available images cannot be read.
- **Update** appears when a newer version exists. It downloads it and replaces the copy; if the download fails, the old copy is kept.
- **Delete** removes one copy, and **Delete all images** removes them all. The next creation downloads the image again.

**Containers already created have their own files:** updating or deleting a copy changes none of them. To update the software inside a container, use its terminal.

Downloading needs Internet access. Without it, the copies are still listed and can be deleted, but newer versions cannot be looked for.

## Using a container

- **Terminal** opens a command line inside a running container, signed in as its administrator (root). It opens in the same window; the small button next to it opens it in a separate window instead. Opening and closing a terminal are recorded in the [audit log](Alerts-and-Activity).
- **Addresses** shows the container's network addresses while it runs.
- **Shut down** asks the container to close properly. If it does not stop in time, it keeps running.
- **Power off** cuts it off immediately: anything unsaved inside it is lost.
- **Delete** is available once the container is stopped. It removes the container and **all the files it holds**, for good.

The list shows each container's name, status, distribution, whether it starts with the NAS, and what it uses while it runs: processor (as for Docker, 100 % is one whole processor; it appears after a few seconds) and memory. Open a container to see its network, addresses and storage location.

Containers keep running when UrsaNAS itself restarts, for example during an update. Containers that were created on the NAS without UrsaNAS also appear in the list.

## Changing a container's settings

Click a container's name to open its page. The **Summary** tab shows what it is set to; the **Settings** tab changes it. Then click **Save**.

These apply at once, even while the container runs:

- **Start at boot**: the container starts by itself when the NAS starts. It is off by default.
- **Maximum size** (only for a container stored in a ZFS pool): how much space its files can use. It cannot be smaller than what they already use.

Stop the container first to change these:

- **Storage location**: the folder that holds the container's files (not shown for a container in a ZFS dataset). Use it after the drive was mounted somewhere else, or after you moved the files yourself: type the new folder or click the folder icon. UrsaNAS copies nothing: the files must already be there, in a folder that contains `etc`, on a mounted drive.
- **Memory limit**: the most memory the container can use, in MB. With a limit, the container cannot make up for it with swap space, so a program inside it that runs out of memory is stopped.
- **Processor limit**: how many processors' worth of computing time the container can use. Programs inside it still see all the NAS's processors.
- **Network**: switch between the private network and a bridge. The network card keeps its address (MAC), but the container's IP address usually changes, unless you gave it a fixed one (see below).
- **IP address**: **Automatic (DHCP)** is how every container starts. Choose **Manual** to give it a fixed IPv4 address. Fill in the **IPv4 address**, the **Prefix length** (24 means 255.255.255.0), the **Gateway** (leave it empty if the container only needs to reach its own network) up to three **DNS servers**, separated by commas, and the **Search domain**. The search domain completes short names: with `home.lan`, `printer` is looked up as `printer.home.lan`. Names ending in `.local` are only looked up on the network if a search domain is set, so fill it in if you use such names. Automatic (DHCP) gives all of this by itself; the window suggests the domain of the NAS.

**Fixed IP address.** UrsaNAS writes the address in the container's own network files, and the container uses it from its next start. The first time, it keeps the original file next to the new one (with `.ursanas-orig` added to its name), and puts it back when you choose **Automatic (DHCP)** again.

- Choose an address of the network the container is connected to, and that no other device uses. When you choose **Manual**, the window suggests the prefix length, the gateway and the DNS server of that network (for a bridge, those of the NAS's own network; for the private network, the NAS itself), and shows the network under the address. If the address you type is not on that network, a warning appears: it does not stop you from saving.
- If you change the container's network, change its address too.
- This works for the images that set their network with `systemd-networkd` or netplan (Debian, Ubuntu and similar) and for Alpine. For any other system, the choice is not offered: set the address inside the container, with its terminal.
- If you edit these files yourself inside the container, UrsaNAS does not see it; choosing a setting replaces the file.

Leave a limit or size empty for no limit. Containers that were not created by UrsaNAS show their summary only.

## NAS folders

You can give a container access to folders of your NAS, for example so that a media server inside it reads your photos or videos. Stop the container, open its page, go to the **NAS folders** tab and click **Add a folder**.

1. In **Folder of the NAS**, type the full path of the folder (for example `/srv/nas/photos`), or click the folder icon. A window like the file manager opens: choose **Shares** or **Drives**, open the folders, select the one you want and click **Choose**. Right-click a folder to create a new one inside it. Files are shown to help you recognise the folders. UrsaNAS checks a typed path as soon as you leave the field.
2. Check the **Path in the container**: the place where the folder appears inside the container. UrsaNAS suggests `/mnt/` followed by the folder's name.
3. Check **Read only** if the container must not change the files.

- Click **Edit** on a line to change its folder, its path in the container or its access in one step. If the new folder is refused, the line stays as it was.
- Remote storage cannot be used.
- The folder must be on a disk formatted in ext4, XFS, Btrfs or ZFS (not exFAT or NTFS).
- Neither the folder nor the folders above it, inside the share or the drive, may be links.
- **Remove** takes the access away. No file is deleted, and deleting the container does not delete the folder's files either. Container snapshots do not include these folders.

**Who can do what.** Inside the folder, the account numbers of the container are those of the NAS, whatever the rights you set for each user of a share:

- the container's administrator (**root**) can read, and with write access change, **every file** of the folder;
- another account of the container has the rights of the NAS account with the **same number**, if there is one. The number may belong to a different person.

With write access, trust the container as much as an administrator of that folder. Its administrator can create files there that give full rights on the NAS to someone able to run commands on the NAS.

A folder can include the files of containers stored on the same disk (folder `ursanas-lxc`). A container that reaches them can read their passwords and keys and, with write access, take control of them — and of the NAS, if one of them is privileged. It is much safer not to give a container a folder that includes them.

**If a folder changes.** If the folder or its share was removed or moved, the folder became a link, or its disk is not mounted, UrsaNAS does not start the container and the tab explains why. These checks are made at every start, including when the NAS starts, and again once the folders are mounted, before anything runs in the container: a folder swapped for another one in between stops the start. If a container did not start with the NAS, open its **NAS folders** tab; the reason is also in the NAS journal (`journalctl -t ursanas-lxc`). Because UrsaNAS makes these checks, a container with NAS folders does not start if UrsaNAS is removed from the NAS.

## Snapshots

A snapshot keeps a container's files as they are at that moment, so that you can go back to them, for example before an update. They work for every container. In a **ZFS pool** a snapshot is almost instant and only takes space as the files change. In a folder, a snapshot is a copy of the container's files kept in an `ursanas-snapshots` folder next to them: instant and almost free on Btrfs and XFS, a full copy elsewhere.

Open the container's page and go to the **Snapshots** tab:

- **Take a snapshot**: give it a name, without spaces. You can do this while the container runs; the snapshot is then like its files after a power cut, so a database inside it may have to repair itself after a restore.
- **Restore**: stop the container first. Its files go back to the snapshot, and **everything done since is lost**. In a ZFS pool, if you restore an older snapshot, **the more recent ones are deleted**: the confirmation lists them. In a folder, the other snapshots are kept.
- **Delete**: removes the snapshot. The container itself does not change.

Keep in mind:

- A snapshot holds the files only. Restoring it does not change the container's settings (memory, processors, network, start at boot).
- In a ZFS pool, snapshots do not count in the container's maximum size, but they use space in the pool.
- A snapshot is **not a backup**: it is stored with the container, on the same pool or disk.
- A snapshot that was protected or cloned with ZFS commands on the NAS is not deleted by UrsaNAS.
- **Deleting a container also deletes its snapshots.**

To take snapshots automatically, create a **ZFS snapshots** [scheduled task](Scheduled-Tasks) and tick the container's dataset (`<pool>/ursanas-lxc/<name>`). These snapshots appear in the container's list too.

## Exporting and restoring a container

To export containers at set times and keep only the latest archives, create a [scheduled task](Scheduled-Tasks#container-exports).

An export saves a whole container in **one file**, which you can keep on another disk or on remote storage, or take to another NAS. It works the same way wherever the container is stored.

**To export**, open the container's page, click **Export** and choose the destination folder: in a share, on a mounted drive or on remote storage.

- A running container is **shut down** during the export, then started again, even if the export fails or you cancel it. If it does not shut down in time, nothing is exported and it keeps running.
- The file is named after the container and the date, for example `web_2026-11-29_020000.lxc.tar.zst`.
- It holds the container's files and its main settings. It does **not** hold the content of its NAS folders, or its snapshots.
- The file **is not encrypted**, and it contains everything the container knows, passwords included. On the NAS, only the system administrator account can read it; on remote storage, the access rules of that storage apply.

**To restore**, click **Restore a container** in the list of containers. In **Archive file**, type the complete path of the archive, or click the folder icon and choose the file. The window then shows what the archive holds. Choose a name (the original one is proposed), the network and the storage location, which can be different from the original ones.

- A restore always makes a **new** container: it never replaces an existing one.
- The new container is stopped, does **not** start with the NAS and has a new network address (MAC). The restore window lists the NAS folders the original had: add them again if you need them.
- Settings you added by hand to the original configuration file are not kept.
- UrsaNAS checks the files before the container appears, and restores nothing if an unprivileged archive holds files that could give rights on the NAS.
- **A privileged container is different:** its administrator has almost the same rights as on the NAS, and no check can make an unknown archive safe. Restore one only if you know where it comes from, and tick the box to confirm.
- The restore stops if the disk is getting full.

The export or restore continues if you close the window. Its progress appears at the top of the containers pages, where you can **Cancel** it. One runs at a time, and the container cannot be started, changed or deleted in the meantime. If the NAS loses power during a restore, a folder of the new container's name may be left behind; if it happens during an export, a hidden file ending in `.partial` may be left in the destination folder, and a container that was running stays stopped.
