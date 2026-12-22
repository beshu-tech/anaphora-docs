---
sidebar_position: 3
description: Pause jobs or mute their reports at planned times with one-off and recurring maintenance windows. DST-safe, per Space, for the whole Space or for chosen jobs.
keywords: [ maintenance window, skip runs, mute reports, planned downtime, recurring window, time zone, DST, Anaphora ]
---

# Maintenance windows

A maintenance window pauses jobs or mutes their reports at planned times. Use it before a planned upgrade, a backup or a
deployment, so that these events do not page anybody.

Maintenance windows are a PRO feature. See [Features and editions](../getting-started/features.md).

## Where to find them

In the sidebar of a Space, click **Maintenance windows**. Each Space has its own windows. A window never affects another
Space. A member who can only read a Space sees the windows but cannot change them: the page says "You can see the windows.
Only a writer can change them."

An empty list says "No maintenance windows" and "Add one before a planned upgrade or backup."

## Add a window

Click **Add window**, fill in the fields, then click **Save window**.

| Field        | Description                                                                                    |
|--------------|------------------------------------------------------------------------------------------------|
| **Name**     | Up to 100 characters                                                                           |
| **Effect**   | **Skip runs** or **Mute reports**. See below.                                                  |
| **Schedule** | **Once** or **Every week**                                                                     |
| **Jobs**     | Choose jobs. Leave empty for every job of this Space.                                          |
| **On**       | Turn a window off without deleting it                                                          |

### Effect

| **Effect**       | What happens                                                                                       |
|------------------|----------------------------------------------------------------------------------------------------|
| **Skip runs**    | Scheduled runs do not start. Nothing is captured.                                                  |
| **Mute reports** | Jobs capture as usual. Nothing is sent. The run keeps its report, and the Runs page says "Skipped". |

A window with **Mute reports** skips every delivery of a scheduled run. A manual run and a test run are never muted and
never skipped.

### Once

Set **From and until**. The page shows the dates in the time zone of your browser. The start must be before the end.

### Every week

| Field          | Description                                                                          |
|----------------|--------------------------------------------------------------------------------------|
| **Days**       | The days on which the window starts                                                  |
| **Start time** | The time of day, as `HH:mm`                                                          |
| **End time**   | The time of day, as `HH:mm`. An end before the start runs into the next day.         |
| **Time zone**  | An IANA time zone, for example `Europe/Rome`. The window follows the wall clock of this zone. |

The window follows the wall clock of its time zone. When the clocks change in spring or in autumn, the window still
starts and ends at the same local time.

## How Anaphora decides

- Anaphora compares a window with the **scheduled time** of a run, not with the time the run actually starts. A run that
  waited in a queue, or that a retry delays, keeps the time of its schedule.
- A window with **Skip runs** stops the run before it starts. A window with **Mute reports** lets the run happen.
- If more than one window holds, a window with **Skip runs** wins.
- A window with an empty **Jobs** field covers every job of the Space, also jobs that you add later.
- If Anaphora cannot read the windows of a Space, it runs the jobs as usual. A read error never stops your reports.

## Alerts during a window

A scheduled run inside a window that mutes delivery does not change the state of an [alert](../jobs/alert-lifecycle.md).
The alert stays as it was. It cannot fire or resolve from a muted run. When the window ends, the next run decides.

## Delete a window

Click **Delete** next to the window, then confirm. Jobs run and send as usual after that.
