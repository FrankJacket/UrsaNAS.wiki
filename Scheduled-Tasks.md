# Scheduled Tasks

A scheduled task does a maintenance job on your storage at the times you choose, so you don't have to remember it. Open **Scheduled tasks** in the **System** group of the desktop.

Backups and system updates keep their own schedules: see [Backups](Backups) and [System Settings](System-Settings).

## What a task can do

- **ZFS snapshots** — takes a snapshot of one or more datasets, a picture of their files at that moment.
- **Pool scrub** — reads all the data of one or more ZFS pools and checks that it is still intact.

> **Your pools are already scrubbed once a month.** The NAS's operating system does it by itself on the second Sunday of every month, shortly after midnight, even without any task. Create a scrub task if you want to scrub more often or at another time. The system's own scrubs don't appear in the task history and don't raise task alerts. If a scrub is already running when a task starts, the task leaves that pool alone.

## Create a task

Click **New task**, give it a name, then fill in the two tabs.

### Task

Choose the **Type** and tick the datasets or pools. The type of a task can't be changed afterwards.

For snapshots, **Snapshots to keep for each dataset** sets how many are kept. After each new snapshot, the older ones **made by this task** are deleted. Snapshots you made yourself, those made by backups and those made by other tasks are never deleted. A dataset's child datasets are not included: tick each one you want. The top level of a pool isn't offered, only the datasets inside it.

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

Each task shows its schedule, its next run and its last result. The switch turns a task on or off, and the buttons let you **Run now**, see the **History**, **Edit** or **Delete**.

Deleting a task also deletes its history. Snapshots it already made are kept, and a scrub already started goes on.

## Results

| Result | Meaning |
|---|---|
| **In progress** | The scrub was started and isn't finished yet. A scrub can take many hours. |
| **Success** | The work is finished and was checked. A scrub shows this only once it has ended without errors. |
| **Failed** | Something went wrong. Open the history and click the line to see the details. |
| **Skipped** | The previous run wasn't finished, or a scrub was already running. |
| **Missed** | The task couldn't run at its time. |
| **Cancelled** | The scrub was stopped before the end. |
| **Interrupted** | The end of the work couldn't be observed. |

The history keeps the last 50 runs of each task. Finished runs are also written to the activity log.

A failed run raises an alert (and an e-mail, if you set up e-mail alerts). The alert closes after the next successful run, or when the task is turned off or deleted. See [Alerts and Activity](Alerts-and-Activity).
