---
sidebar_position: 5
description: Track a delivery as an alert that goes OK, FIRING, RESOLVED. Send a notice when it starts and when it ends, and use the alert variables in your messages.
keywords: [ alert lifecycle, firing, resolved, OK, consecutive OK, notify on resolve, alert state, incident, Anaphora alerting ]
---

# Alert lifecycle

A normal delivery sends at every run that passes its condition. An **alert lifecycle** makes a delivery send on the two
changes of an alert instead: when it starts, and when it ends.

The alert lifecycle is a PRO feature. See [Features and editions](../getting-started/features.md).

## States

```mermaid
flowchart LR
    ok["OK"] -->|"condition holds"| firing["FIRING"]
    firing -->|"condition fails in N runs in a row"| resolved["RESOLVED"]
    resolved -->|"condition holds"| firing
```

Each delivery keeps its own state, `ok` or `firing`. A delivery sends a notice on `OK → FIRING` and on
`FIRING → RESOLVED`.

## Turn it on

In the **Deliver** tab, open a delivery and select **Track this delivery as an alert**.

| Field                                | Default | Description                                                                         |
|--------------------------------------|---------|-------------------------------------------------------------------------------------|
| **Track this delivery as an alert**  | Off     | Without it, the delivery sends as before                                            |
| **Runs to end the alert**            | 2       | The condition must fail in this many runs in a row. From 1 to 100.                  |
| **Send a notice when the alert ends**| On      | Turn it off to send no resolve notice                                               |

In the API, the fields are `alertLifecycle.enabled`, `alertLifecycle.consecutiveOk` and `alertLifecycle.notifyOnResolve`.

The alert uses the [delivery condition](./delivery.md#send-through-a-delivery-only-if) of the same delivery. A delivery
with no condition fires on every run that completes.

## How it behaves

### Fire

A run whose condition holds fires an alert that is `OK`. Anaphora sends the notice at once, also inside the job's
[throttle window](./general.md#notification-throttling).

A later run whose condition holds again is a steady run. It sends like any run, and the throttle applies. The run still tests
the condition while the throttle holds it, so a throttled steady run keeps the alert firing and resets the count of OK
runs. A notice that goes out counts as a sent report and opens a throttle window for the steady runs after it.

### Resolve

An alert resolves after **Runs to end the alert** runs in a row whose condition fails. A **Break** counts as such a run. A
run whose condition holds between two such runs starts the count again.

The resolve notice goes out whatever the condition and the throttle say, unless **Send a notice when the alert ends** is off.

### Frozen state

These runs say nothing about the alert, so they do not change its state:

- a run that failed, so a failing capture never resolves an alert,
- a run whose report is withheld,
- a delivery that a snooze or the server setting `SKIP_NOTIFIER` skipped,
- a scheduled run inside a [maintenance window](../administration/maintenance-windows.md) that mutes delivery, and
- a run where the variable of the condition is missing, or holds text where the test needs a number (for example `N/A`).
  Such a run counts as neither OK nor firing, also when the condition is inverted.

### Order of runs

The state keeps the fire time of the last run that changed it. A run that fired at or before that time changes nothing. So
a late **Run now** or a retry cannot move an alert back. Two runs of one job that overlap go one after the other.

### A notice that fails

The state still changes, and Anaphora still owes the notice. The next run of the job sends it again, after a pause that
grows from 10 minutes to 6 hours. A run that comes inside the pause and sends its report carries the notice itself, and the
notice is then done. Anaphora gives up a notice that fails the same way every time, for example when the delivery interface
was deleted.

### Runs and tests

The run that fired or resolved an alert has an alert transition (`firing` or `resolved`). The
[quiet runs](./query-step.md#keep-the-runs-table-short-quiet-runs) setting **Keep latest only** never deletes it.

A test and a preview read and write no alert state.

## Variables in messages

The message of a delivery can use these Liquid variables.

| Variable                 | Value                                                            |
|--------------------------|------------------------------------------------------------------|
| `{{ alert.state }}`      | `ok` or `firing`                                                 |
| `{{ alert.transition }}` | `firing`, `resolved`, or empty for a steady run                  |
| `{{ alert.firingSince }}`| When the alert started firing                                    |
| `{{ alert.resolvedAt }}` | When the alert resolved                                          |
| `{{ alert.consecutiveOk }}` | The number of OK runs in a row                                |
| `{{ alert.externalKey }}`| The key that the connector keeps for the alert, for example the Jira issue key |

A capture variable with the name `alert` wins over these variables. The report itself has no `alert` variable, because
Anaphora builds the report once for all deliveries.

Example message:

```
{% if alert.transition == "resolved" %}
Resolved. Errors are back to normal since {{ alert.resolvedAt }}.
{% else %}
{{ errors }} errors in the last 5 minutes.
{% endif %}
```

## Connectors that use the lifecycle

| Interface                                   | On fire              | On resolve                                                  |
|---------------------------------------------|----------------------|-------------------------------------------------------------|
| [PagerDuty](../delivery-interfaces/pagerduty.md) | `trigger` event | `resolve` event with the same dedup key                     |
| [Microsoft Teams](../delivery-interfaces/teams.md) | Red card, **Firing** badge | Green card, **Resolved** badge                  |
| [Jira](../delivery-interfaces/jira.md)      | Issue, then comments | Comment, and a transition of the issue if you set one       |
| [Alertmanager](../delivery-interfaces/alertmanager.md) | Alert with no `endsAt` | Same labels with `endsAt` set                    |

Email, Slack and webhook deliveries can use the lifecycle too. They send one message at each change.

## Next steps

- [Query step](./query-step.md): build the check
- [Maintenance windows](../administration/maintenance-windows.md): pause alerts at planned times
