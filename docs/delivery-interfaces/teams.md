---
sidebar_position: 7
description: Post Anaphora reports and alerts to Microsoft Teams as Adaptive Cards through a Power Automate Workflow.
keywords: [ Microsoft Teams, Power Automate, Workflows, Adaptive Card, Teams alerts, Anaphora Teams ]
---

# Microsoft Teams

Post a card to a Teams channel or chat. The interface sends an Adaptive Card (version 1.4) to a Power Automate Workflow.

Microsoft Teams is a PRO feature. See [Features and editions](../getting-started/features.md).

## Create the Workflow

1. In Teams or Power Automate, create a Workflow that starts with **When a Teams webhook request is received**.
2. Add a step that posts the card to your channel or chat.
3. Copy the Workflow URL.

:::warning Office 365 Connectors are retired
Microsoft retired the Office 365 Connectors. Anaphora refuses a URL of the form `*.webhook.office.com` when you save
the interface. A stored interface with such a URL shows an upgrade note. Create a Workflow and use its URL.
:::

## Interface settings

| Field         | Description                                                                      | Required |
|---------------|----------------------------------------------------------------------------------|----------|
| Name          | Interface identifier                                                             | Yes      |
| Workflow URL  | Paste the URL here. Anaphora splits it into the two fields below.                | Yes      |
| Origin        | The scheme and the host of the URL, for example `https://prod-01.westus.logic.azure.com`. Not a secret. | Yes |
| Workflow path | The rest of the URL, from the first slash. It holds a token, so it is a secret.  | Yes      |

The **Workflow path** is a secret of the interface. Enter it in the interface form, never in a job. After you save it,
the field says "A value is stored." The origin must use `https` and must have no path.

## Delivery settings in a job

| Field                         | Description                                                |
|-------------------------------|------------------------------------------------------------|
| Card title                    | Liquid template. Empty uses the job name.                  |
| Add an "Open report" button   | On by default. The button opens the report of the run.     |
| Message                       | The text of the card, as plain text with Liquid            |

## The card

A card has a title, the message, the facts of the job and, if the job uses an alert lifecycle, the facts of the alert.
It ends with the **Open report** button, unless you turn the button off.

With an [alert lifecycle](../jobs/alert-lifecycle.md):

- A card for a firing alert is red and has a **Firing** badge.
- A card for a resolved alert is green and has a **Resolved** badge.

## Testing

Click **Send a test card**, then **Send**. The page says "Test card sent. Look for it in Teams."

## Operator alerts

You can select a Teams interface as the channel for operator alerts (health, licence and AI budget). See
[Self-monitoring](../administration/self-monitoring.md).

## Response handling

Any `2xx` answer is a success. Anaphora does not retry a `400`, `401`, `403` or `404` answer. It retries a `429` or a
`5xx` answer.
