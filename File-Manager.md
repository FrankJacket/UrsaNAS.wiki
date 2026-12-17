# File Manager

The **File Manager** lets you browse your files directly from the web interface, without needing to connect from another device first. It's handy for a quick look, for moving files around, or for setting permissions on a specific folder.

## What you can browse

Use the **Source** selector at the top to switch between:

- **Volumes** — all your [volumes](Storage#volumes): disks, mirrors and ZFS datasets, by their name. A share is not a place of its own: to reach its files, open its volume.
- **Remote** — storage connected from [Remote Storage](Remote-Storage).

## What you can do

Select a file or folder, then use the toolbar above the list:

- **New folder** — create a sub-folder.
- **Rename**, **Move**, **Copy**, **Delete** — the usual file operations. Deleting a folder or a file asks for a simple confirmation; nothing has to be typed.
- **Permissions** — open the permissions of the selected folder; see **[Advanced Permissions](Advanced-Permissions)**. This works for any folder inside a share that uses advanced permissions, including a share made on a sub-folder of a volume.
- **Share** / **Share settings** — see [Sharing folders](#sharing-folders) below.

**Copy** and **Move** run in the background: a panel shows each job with its progress, and you can cancel it. The rest of the interface keeps working while a large copy runs, and you can close the window and come back later.

The list shows each item's **Created on** date, **Modified** date, **Size** and **Owner** (the person who created it; items made from this web interface show *Web interface*).

Any folder marked **"Inheritance off"** has its own permissions, separate from its parent — a quick way to spot where access differs from the rest of a share.

## Sharing folders

A folder that is a share shows a chip with the share's name next to it. Click the chip, the **Share settings** button in the toolbar, or **Share settings** in the right-click menu to open the same dialog as on the [Shares](Sharing-Files) page: general settings, NFS and FTP, and **Permissions**. These also work on a folder inside a share, and open the share that contains it.

To share a folder that is not part of a share yet, select it and click **Share** (or **Share this folder** in the right-click menu). The dialog opens with the volume and the folder already chosen; give the share a name and choose how open it is. The option is not offered for a folder that is inside a share, or that contains one, since shares cannot overlap.

**A share follows its folder.** If you rename a shared folder, or move it, its share keeps pointing at it, so the clients that are connected do not lose it. When a shared folder is moved to another volume, its share is **read-only** until the move ends, so that nothing written during the copy is lost. A shared folder cannot be deleted: delete its share first.
