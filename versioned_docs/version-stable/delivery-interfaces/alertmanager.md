---
sidebar_position: 9
description: Send Anaphora alerts to Prometheus Alertmanager with API v2. Labels, annotations, resolve handling and Basic or Bearer sign-in.
keywords: [ Alertmanager, Prometheus, API v2, alert labels, resolve_timeout, alert delivery, Anaphora Alertmanager ]
---

# Alertmanager

Send an alert to a Prometheus Alertmanager. The interface uses the Alertmanager API v2.

Alertmanager is a PRO feature. See [Features and editions](../getting-started/features.md).

:::tip Webhook preset
For a quick start with no stored state, the [Webhook](./webhook.md#presets) interface has an **Alertmanager (v2 API)**
preset. Use this interface when you want the resolve notice, labels per job and a read-only test.
:::

## Interface settings

| Field             | Description                                                                         | Required |
|-------------------|-------------------------------------------------------------------------------------|----------|
| Name              | Interface identifier                                                                | Yes      |
| Server address    | The address of Alertmanager. Add the path if it runs under one.                     | Yes      |
| Sign-in           | **None**, **Basic: user name and password**, or **Bearer token**                    | Yes      |
| User name         | Basic sign-in only                                                                  | For Basic |
| Password or token | The password of Basic sign-in, or the Bearer token. It is a secret of the interface. | For Basic and Bearer |

The address must use `https`. Enter the secret in the interface form, never in a job.

## Delivery settings in a job

| Field      | Description                                                                                       |
|------------|---------------------------------------------------------------------------------------------------|
| Alert name | Liquid template for the `alertname` label. Empty uses the job name.                               |
| Severity   | **Critical**, **Warning** or **Info**                                                              |
| Summary    | Liquid template for the `summary` annotation. Empty uses the job name.                            |
| Labels     | Extra labels as name and value pairs. A name has letters, digits and underscores.                 |
| Message    | The `description` annotation, as plain text with Liquid                                           |

## What Anaphora sends

A delivery sends `POST /api/v2/alerts` with one alert.

| Part        | Content                                                                                     |
|-------------|---------------------------------------------------------------------------------------------|
| Labels      | `alertname`, `severity`, `source` (always `anaphora`) and your extra labels                 |
| Annotations | `summary` and `description`                                                                 |
| `startsAt`  | The time the alert started                                                                  |
| `endsAt`    | Set only when the alert resolves                                                            |

Anaphora sets `alertname`, `severity` and `source`. An extra label cannot replace them.

## Firing and resolve

Alertmanager matches an alert by its labels. A label template must print the same text when the alert fires and when it
resolves. Do not use a value that changes between runs.

- A firing alert has no `endsAt`. Alertmanager then uses its own `resolve_timeout` and closes the alert if nobody
  refreshes it.
- With an [alert lifecycle](../jobs/alert-lifecycle.md), the run that resolves the alert sends the same labels with
  `endsAt` set. Alertmanager closes the alert at once.

## Testing

The button **Check the server** calls `GET /api/v2/status`. It sends no alert. The page says "Alertmanager answered. No
alert was sent."

## Operator alerts

You can select an Alertmanager interface as the channel for operator alerts (health, licence and AI budget). See
[Self-monitoring](../administration/self-monitoring.md).

## Response handling

Any `2xx` answer is a success. Anaphora does not retry a `400`, `401`, `403` or `404` answer. It retries a `429` or a
`5xx` answer.
