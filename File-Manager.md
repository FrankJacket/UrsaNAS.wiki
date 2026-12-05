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
- **Permissions** — open the permissions of the selected folder; see **[Advanced Permissions](Advanced-Permissions)**.

The list shows each item's **Created on** date, **Modified** date, **Size** and **Owner** (the person who created it; items made from this web interface show *Web interface*).

Any folder marked **"Inheritance off"** has its own permissions, separate from its parent — a quick way to spot where access differs from the rest of a share.
