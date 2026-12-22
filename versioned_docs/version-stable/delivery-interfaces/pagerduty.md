---
sidebar_position: 6
description: Send Anaphora alerts to PagerDuty with the Events API v2. Open an incident when an alert fires and close it when the alert resolves.
keywords: [ PagerDuty, Events API v2, incident, on-call, alert delivery, dedup key, Anaphora PagerDuty ]
---

# PagerDuty

Open an incident in PagerDuty when a job fires an alert, and close it when the alert resolves. The interface uses the
PagerDuty Events API v2.

PagerDuty is a PRO feature. See [Features and editions](../getting-started/features.md).

## Interface settings

| Field            | Description                                                                              | Required |
|------------------|------------------------------------------------------------------------------------------|----------|
| Name             | Interface identifier                                                                     | Yes      |
| Region           | **United States** or **Europe**. Use **Europe** if your PagerDuty account is in the EU.  | Yes      |
| Routing key      | The integration key of an Events API v2 integration                                      | Yes      |
| Default severity | **Critical**, **Error**, **Warning** or **Info**. A job can set its own severity.         | No       |
| Source           | The system that sends the events. The default is `anaphora`.                              | No       |

The region sets the endpoint. You never enter an endpoint URL.

The routing key is a secret of the interface. Enter it in the interface form, never in a job. After you save it, the
field says "A value is stored."

## Delivery settings in a job

In the **Deliver** tab, add the interface to a job. Then set:

| Field          | Description                                                                              |
|----------------|------------------------------------------------------------------------------------------|
| Incident title | Liquid template for the summary. Empty uses the job name. Anaphora cuts it to 1024 characters. |
| Severity       | **Use the interface default**, or one of the four severities                             |
| Dedup key      | Liquid template. Events with one key are one incident. Empty uses one key for this delivery. |
| Component, Group, Class | Optional PagerDuty fields                                                        |
| Message        | The incident details, as plain text with Liquid                                          |

All Liquid variables of the job work in these fields, `prev` and `delta` included.

## Trigger and resolve

- A delivery sends a `trigger` event.
- With an [alert lifecycle](../jobs/alert-lifecycle.md), the run that resolves the alert sends a `resolve` event with
  the same dedup key. The incident closes.
- Without a custom **Dedup key**, Anaphora uses one key for the job and the delivery. A custom template must print the
  same text when the alert fires and when it resolves. Do not use the run time or a value that changes.
- When **Send a notice when the alert ends** is off in the alert lifecycle, Anaphora sends no `resolve`. The incident
  stays open until somebody closes it in PagerDuty.

## Testing

Click **Send a test event**, then **Send**. Anaphora opens an `info` incident on its own key and closes it at once.
The page says "Test event sent. It opens and closes at once."

A test of a job does the same, with the key of the test.

## Operator alerts

You can select a PagerDuty interface as the channel for operator alerts (health, licence and AI budget). Anaphora keeps
one open incident for each alert type and reuses it until the alert resolves. See
[Self-monitoring](../administration/self-monitoring.md).

## Response handling

PagerDuty answers `202` on success. Anaphora does not retry a `400`, `401`, `403` or `404` answer. It retries a `429`
or a `5xx` answer.
