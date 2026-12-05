# Scheduled Tasks

A scheduled task does a maintenance job on your storage, or runs a script of yours, at the times you choose, so you don't have to remember it. Open **Scheduled tasks** in the **System** group of the desktop.

Backups and system updates keep their own schedules: see [Backups](Backups) and [System Settings](System-Settings).

## What a task can do

- **ZFS snapshots** — takes a snapshot of one or more ZFS volumes, a picture of their files at that moment.
- **Pool scrub** — reads all the data of one or more ZFS pools and checks that it is still intact.
- **Pool TRIM** — tells the SSDs of one or more ZFS pools which space is no longer used, which helps them keep their speed. See [TRIM](#trim).
- **SMART self-test** — asks one or more disks to test themselves. See [SMART self-tests](#smart-self-tests).
- **Container export** — saves one or more LXC containers, each in an archive file. See [Container exports](#container-exports).
- **Custom script** — runs a Bash script that you write. See [Scripts](#scripts).

> **Your pools are already scrubbed once a month.** The NAS's operating system does it by itself on the second Sunday of every month, shortly after midnight, even without any task. Create a scrub task if you want to scrub more often or at another time. The system's own scrubs don't appear in the task history and don't raise task alerts. If a scrub is already running when a task starts, the task leaves that pool alone.

## Create a task

Click **New task**, give it a name, then fill in the two tabs.

### Task

Choose the **Type**, then tick the volumes, pools, disks or containers, or write your [script](#scripts). The type of a task can't be changed afterwards.

For snapshots, **Snapshots to keep for each volume** sets how many are kept. After each new snapshot, the older ones **made by this task** are deleted. Snapshots you made yourself, those made by backups and those made by other tasks are never deleted. A dataset's child datasets are not included: tick each one you want. The top level of a pool isn't offered, only the datasets inside it.

### TRIM

Tick the pools to trim. Only ZFS pools are offered: the NAS's operating system already trims its other file systems, such as ext4, every week.

On the first Sunday of every month, shortly after midnight, the system also trims by itself the pools made **only of NVMe SSDs**, unless a pool is set otherwise. Other pools, including pools of SATA SSDs, are not trimmed unless configured. Those TRIMs don't appear in the task history. If a TRIM is already running or paused when a task starts, the task leaves that pool alone.

In a pool that mixes disks, only those that support TRIM are trimmed. Spare and cache disks are not included. **A pool where no disk supports TRIM, such as a pool of hard drives, makes the task fail.**

The task stays **In progress** until the TRIM has ended.

### SMART self-tests

| Setting | Meaning |
|---|---|
| **Test type** | **Short**: a quick check that takes a few minutes. **Long**: reads the whole disk and can take many hours. |
| **Disks** | The disks to test. |

The disk runs the test itself and stays usable, but may be slower while it does. The task stays **In progress** until every disk has reported its result. If a disk is already running a self-test, the task leaves it alone.

Disks are recognized by their **serial number**, because a disk's name (such as `sdb`) can change when the NAS restarts. A disk that you add or replace is not tested until you tick it. A disk without a serial number isn't offered.

**The task fails if a ticked disk can't be found or doesn't support self-tests**, as is usual for virtual disks. The window marks the disks that don't support them. Some USB enclosures hide a disk's SMART features. The other disks are still tested.

A test that is aborted, for example because the NAS restarted, shows **Interrupted**. A test that the disk reports as failed shows **Failed**: back up your data and check that disk. This is separate from the [disk health alerts](Alerts-and-Activity), which UrsaNAS raises on its own.

Don't schedule two self-tests of the same disk close together: while a long test is running, a short test of that disk is skipped.

### Container exports

| Setting | Meaning |
|---|---|
| **Containers** | The containers to export. The box in the header ticks all those listed. A container created later is not added by itself. |
| **Destination folder** | A folder in a share, on a mounted drive or on remote storage: type its complete path, or click the folder icon. |
| **Archives to keep for each container** | 3 by default. |

The containers are exported **one at a time**, in the same way as [by hand](LXC-Containers#exporting-and-restoring-a-container): a running container is shut down, exported, then started again before the next one. A stopped container stays stopped. If another export or a restore is running, the task waits for it to end.

After each successful export, the older archives of that container **made by this task** in that folder are deleted. The names of these archives end with `_auto-` and a mark of the task, such as `web_2026-11-29_020000_auto-1a2b3c4d.lxc.tar.zst`. Archives you made by hand, those of other tasks and other files are never deleted. A new archive is written before the older ones are deleted, so the destination needs room for one more than the number to keep.

- If a container fails, the others are still exported, and the task shows **Failed**. This includes a container that does not shut down, one that cannot be started again, one that no longer exists and old archives that cannot be deleted.
- **Stop** cancels the export in progress and those still to come. A container that was shut down for it is started again.
- Cancelling the export from the **LXC containers** window only cancels that container: the task goes on with the next one.
- An archive you rename or move is no longer deleted. If you delete the task, or change its destination folder, the archives it already made stay where they are.

### Scripts

| Setting | Meaning |
|---|---|
| **Account that runs the script** | `root` or one of the NAS users. Nothing is chosen for you. |
| **Bash script** | The script itself, written in the window. Windows line endings are converted. 65,536 characters at most. |
| **Time limit (minutes)** | 60 by default, from 1 minute to 7 days. |

> **A script run as `root` has full control of the NAS.** A mistake in it can destroy data or stop the NAS from working. Choose a NAS user whenever that user's rights are enough.

How a script runs:

- It gets the rights of the chosen account and of its groups. For a NAS user, `sudo` does not work. NAS users have no personal folder, so their scripts start in `/`; scripts run as `root` start in `/root`.
- It doesn't get your terminal's settings. Only the basic variables are set (`HOME`, `USER`, `LOGNAME`, `SHELL`, `PATH` and `LANG`).
- Nobody can type an answer: a command that waits for input gets nothing. Use the options that make commands run without asking.
- The script succeeds when it ends with exit code 0. Bash goes on after a command that fails: start your script with `set -e` if the first error should stop it and mark the run as failed.
- While it runs, the script is in a temporary file that only the chosen account can read. The file is deleted when the script ends.
- When the time limit is reached, or when you click **Stop**, the script and the processes it started are stopped. Processes still running when the script ends are stopped too, so a script can't leave a program running in the background. A program that deliberately detaches itself (with `setsid`, for example) may escape this: to keep a program running all the time, use a service or a [Docker app](Docker-Apps) instead.
- Restarting or updating UrsaNAS stops the scripts that are running. They show **Interrupted**.

> **Don't write passwords in a script.** The text of your scripts is kept in the UrsaNAS database and is included as written in the [configuration backup](System-Settings). What a script displays is kept in the task history.

### Schedule

Pick how the task repeats:

| Repeat | What you choose |
|---|---|
| **Only once** | a date and a time |
| **Every few hours** | every 1, 2, 3, 4, 6, 8 or 12 hours, at a given minute; hours are counted from midnight |
| **Every day** | a time |
| **Every week** | one or more days and a time |
| **Every month** | a day of the month (or **Last day**) and a time |
| **Every month, by weekday** | for example the second Sunday, or the last Friday, and a time |

The window shows the schedule in plain words and the date of the next run. Times are the NAS's own clock. If you choose day 29, 30 or 31 and a month is shorter, the task runs on the last day of that month. When the clock changes for daylight saving time, a time that is skipped runs just after the change, and a time that happens twice runs only once.

**Run once as soon as possible after a missed time** decides what happens if UrsaNAS couldn't run the task on time, for example because the NAS was off. A run is missed when it is more than five minutes late. With this option, the task runs once when UrsaNAS is back, even if several times were missed. Without it (the default), the history shows **Missed** and the task waits for its next time.

## Using the list

Each task shows its schedule, its next run and its last result. The switch turns a task on or off, and the buttons let you **Run now**, see the **History**, **Edit** or **Delete**. While a script or a container export is running, **Run now** is replaced by **Stop**. Turning a task off doesn't stop a script that is already running, and changing a script doesn't affect the run in progress.

Deleting a task also deletes its history. Snapshots it already made are kept, and a scrub, TRIM or self-test already started goes on. The archives made by a container export task are kept. A task whose script or container export is running must be stopped before it can be deleted.

## Results

| Result | Meaning |
|---|---|
| **In progress** | The scrub, TRIM, self-test, script or export was started, or an export is waiting for its turn, and isn't finished yet. A scrub or a long self-test can take many hours. |
| **Success** | The work is finished and was checked. A scrub shows this only once it has ended without errors, a TRIM once it has completed, a self-test once every disk has passed, and a script once it has ended with exit code 0. |
| **Failed** | Something went wrong, including a script that ran past its time limit. Open the history and click the line to see the details. |
| **Skipped** | The previous run wasn't finished, or a scrub, TRIM or self-test was already running. |
| **Missed** | The task couldn't run at its time. |
| **Cancelled** | The scrub, TRIM, script or export was stopped before the end. |
| **Interrupted** | The end of the work couldn't be observed, for example because UrsaNAS was restarted while a script was running, because a self-test was aborted, or because the agent was restarted during a container export. |

For a script, clicking a line shows its **output**: what it displayed, including error messages. It appears once the script has finished, and only the last 64 KB are kept (`[…]` shows that the beginning was cut).

The history keeps the last 50 runs of each task. Finished runs are also written to the activity log.

A failed run raises an alert (and an e-mail, if you set up e-mail alerts). The alert closes after the next successful run, or when the task is turned off or deleted. See [Alerts and Activity](Alerts-and-Activity).
