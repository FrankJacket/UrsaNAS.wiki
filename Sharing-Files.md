# Sharing Files

A **share** makes a folder on the NAS reachable from your other devices over the network — this is the whole point of a NAS. This page covers the **Shares** and **Services** pages.

## Creating a share

On the **Shares** page, click **Add a share**. Give it a name, choose the **Volume** it is made on, and choose how open it is. A share exposes a folder of a [volume](Storage#volumes): it never creates storage, so create the volume first. Saving a new share creates a folder named after the share inside the volume, and that folder is the share. You can make several shares on one volume, each in its own folder. Two shares cannot overlap: a folder cannot be shared if it is inside another share or contains one. Shares made before this change keep sharing the whole volume.

You can also share a folder that already exists, from the [File Manager](File-Manager#sharing-folders). Then no folder is created: the chosen one is the share.

Choose how open the share is:

- **Read-only**: anyone it's shared with can see and download files, but not change them.
- **Read/write**: they can also add, change and delete files.
- **Advanced permissions**: instead of one setting for everyone, you decide exactly who can do what. See **[Advanced Permissions](Advanced-Permissions)**.

A share's settings are in one dialog with two tabs: **General** (name, volume, description, NFS and FTP) and **Permissions**. A new share starts with advanced permissions, so after **Save** the dialog stays open on the **Permissions** tab: a brand-new share isn't accessible to anyone yet. To change the permissions of an existing share later, click its **Advanced permissions** badge in the list (it opens the **Permissions** tab), or **Edit**.

Advanced permissions need a file system that can store them: ext4, XFS, Btrfs and ZFS can, **exFAT, NTFS and FAT cannot**. A share on one of those keeps the simple mode, with a list of allowed users and a **Read-only** switch on the **Permissions** tab.

To offer a share over **NFS**, switch it on in the **General** tab and list at least one client (an address, a network such as `192.168.1.0/24`, or a host name).

## Connecting to a share

Once created, a share shows up on the network under its name. How you open it depends on the device:

- **Windows**: open File Explorer and type `\\<NAS address>\<share name>`. The NAS also appears by itself in the **Network** section of File Explorer, under its name, as long as SMB is switched on and Windows has network discovery turned on for your network (the *Private* profile). It can take a minute to show up.
- **macOS**: in Finder, use *Go → Connect to Server* and type `smb://<NAS address>/<share name>`.
- **Linux, phones, media players**: look for "network drive" or "SMB" in the device's file browser.

You'll be asked for the username and password of a [user account](Accounts) that has access to the share.

## Services: SMB, NFS, FTP

The **Services** page lists the three ways a device can connect to your shares:

- **SMB** is what Windows, macOS and most modern devices use — it's always on. Switching it off also stops the announcement of the NAS in the Network window of Windows.
- **NFS** is mainly used by Linux and Unix systems.
- **FTP** is an older, simple way to transfer files, useful for devices or software that only support it.

NFS and FTP are off by default; turn them on here only if something you own actually needs them. Each share decides for itself whether it's also offered over NFS or FTP, in the share's own settings.

If you turn FTP on, also set its options here: whether a connection must be encrypted (recommended if FTP is reachable from outside a fully trusted network), and which range of ports it uses — your network's firewall needs to allow that range.
