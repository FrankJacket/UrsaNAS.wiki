# Storage

This area is about the disks inside (or plugged into) the NAS, and how they're organised to hold your files. It covers three pages: **Disks**, **ZFS pools**, and **Datasets**.

## Disks

The **Disks** page lists every disk the NAS can see, with its size, health and whether it's currently in use. From here you can:

- **Partition and format** a new disk to prepare it for use.
- **Erase** a disk you no longer need, wiping everything on it.
- Check a disk's health at a glance — a disk marked anything other than "Normal" is worth keeping an eye on, and worth backing up from and replacing if it says "Failing".
- Ask a disk to test itself, with **Short SMART self-test** or **Long SMART self-test** in the disk's **…** menu. A short test takes a few minutes; a long one reads the whole disk and can take many hours. The disk stays usable, but may be slower. This doesn't change anything on the disk, so it also works on a disk in use.

Each disk's **Self-test** field shows the test in progress, or the result of the latest one: **Passed**, **Failed** or **Aborted** (rest the mouse on a failed or aborted result to read what the disk says). It is read again about once a minute. **No result** means the disk has no test to show. **Not supported** is usual for virtual disks and for some USB enclosures, and the two menu entries are then unavailable, as they are while a test is running.

A test started here isn't kept in a task history and raises no alert, even if it fails: check the result on this page. To test your disks regularly and be alerted, create a [scheduled task](Scheduled-Tasks#smart-self-tests).

### Where a disk is mounted

A disk mounted **at every start** appears under `/storage/<name>`. A disk mounted for the current session only (a backup disk, a USB key) appears under `/mnt/<name>`. Disks that an earlier version of UrsaNAS mounted under `/mnt` stay there and keep working; nothing is moved.

### Labels

A partition keeps the **label** you gave it when you formatted it, and the Disks page shows it. Everywhere else in UrsaNAS where you choose a disk (shares, folders, backups, containers, virtual machines), the disk is named by its label, or by its partition name (for example `sdb1`) when it has none. ZFS pools are not concerned: they keep their pool name.

To change a label, open the partition's **…** menu and choose **Change the label** (1 to 11 letters, digits, `_` or `-`). The data and the folder where the partition is mounted do not change: shares and backups keep working. It is available for ext4, Btrfs and exFAT partitions mounted by UrsaNAS (an exFAT partition must be unmounted first), and it is refused if `/etc/fstab` refers to the old label.

A disk already used by the system, or already part of a pool, is marked as such and most of these actions are unavailable for it — that's expected.

## ZFS pools

A **pool** groups several disks together so they behave like one large, more reliable storage space. When you create a pool, you choose how the disks protect each other against failure:

| Type | What it means for you |
|---|---|
| **Mirror** | Every disk holds a full copy of your data. Simple and safe, but you only get the capacity of one disk (out of two, or more). |
| **RAIDZ1** | Needs at least 3 disks. The pool can lose **one** disk without losing any data. |
| **RAIDZ2** | Needs at least 4 disks. The pool can lose **two** disks at once without losing any data. |

Once created, a pool shows its used/free space and overall health (Online, Degraded, or Faulted). **Degraded** means a disk needs attention but your data is still safe; **Faulted** means act immediately. The **Scrub** button asks the pool to check all of its data for silent corruption — safe to run any time, and worth doing occasionally.

The **TRIM** button tells the pool's SSDs which space is no longer used, which helps them keep their speed. The **TRIM** line of the pool shows whether it is in progress, paused, completed or not done. The button is unavailable while a TRIM is running or paused, and for a pool where no disk supports TRIM, such as a pool of hard drives. A TRIM started here raises no alert; a [scheduled task](Scheduled-Tasks#trim) can run it regularly.

Creating a pool erases everything on the disks you choose for it, so only pick disks that are empty or no longer needed.

## Datasets

A **dataset** is a folder-like unit inside a pool. You'll usually create one dataset per share you plan to set up (see [Sharing Files](Sharing-Files)) — for example one for photos, one for documents. Datasets created inside a pool benefit from that pool's protection automatically.

Datasets also support **snapshots**: a snapshot freezes the current state of a dataset so you can look back at it later, without taking up much space right away (it only grows as files change). Snapshots are not a substitute for a real backup to a separate disk — see [Backups](Backups) for that.
