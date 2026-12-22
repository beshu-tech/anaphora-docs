---
sidebar_position: 4
description: Configure report delivery - email, webhooks, and S3 archiving. Multi-channel distribution and conditional routing.
keywords: [ report delivery, email reports, webhook, S3 archiving, report distribution ]
---

# Delivery configuration

The **Deliver** tab configures where and how reports are sent. Anaphora can deliver to multiple channels: email,
webhooks, and S3 archiving.

## Overview

After composition, Anaphora delivers the report through the interfaces you configure:

```mermaid
flowchart LR
    report["Composed Report (PDF)"]

    subgraph channels["Delivery Channels"]
        email["Email"]
        s3["S3"]
        webhook["Webhook"]
    end

    report --> channels
```

## Delivery interfaces

Delivery interfaces are reusable destination configurations. Configure them once under **Delivery Interfaces** in the
sidebar, then add them to any job with **Add a delivery**. You can also select **Create a delivery interface** in the
job's **Deliver** tab. It creates the interface for the space and adds it to the job. A job with no delivery shows "No
delivery yet. The job runs and makes reports. Nobody gets them.".

### Available types

| Interface             | Best for             | Features                       |
|-----------------------|----------------------|--------------------------------|
| **Email (SMTP)**      | Corporate email      | SSL/TLS, attachments           |
| **Email (Mailgun)**   | Transactional email  | High volume, tracking          |
| **Webhook**           | Integrations         | Custom payloads, any endpoint  |
| **S3 storage**        | Archival, compliance | Historical records, versioning |
| **PagerDuty**         | On-call paging       | Incidents that close on resolve |
| **Microsoft Teams**   | Team channels        | Adaptive Cards, state badges   |
| **Jira**              | Ticketing            | Issues, comments, transitions  |
| **Alertmanager**      | Prometheus alerting  | Labels, resolve notices        |

### Reusability

You can configure multiple interfaces of each type:

- Different SMTP servers for different teams
- Separate S3 buckets for different retention periods
- Several webhooks for different integrations

## S3 archiving

S3 is useful for historical archives and compliance workflows.

In the delivery, set **File type** to **PDF Report**, **HTML Report**, or **PDF & HTML Report**.

### Use cases

| Scenario                     | Benefit                                        |
|------------------------------|------------------------------------------------|
| Historical reference         | "What did this dashboard look like on date X?" |
| Compliance evidence          | Immutable records for audit requirements       |
| Long-term retention          | Store reports beyond the retention time of runs       |
| Cross-system integration     | Other tools can access archived reports        |

## Email delivery

Anaphora sends reports by email through SMTP or Mailgun.

### Email options

| Section    | Description                                                                              |
|------------|------------------------------------------------------------------------------------------|
| Message    | Customizable email body with variables, `prev` and `delta` included. A new email delivery starts with the job name, the run time, how long the run took and an **Open report** link. You can use `{{ metaData.jobName }}` in your own messages and in the report text. A delivery that you saved before keeps its message. |
| Recipients | List of email addresses to send the report to. Type an address, then press Enter.        |
| Attachment | Select **Attach the report as a PDF** to attach the PDF report to the email.             |

:::tip Recipients
Mark each recipient address as an **Individual mailbox** or a **Group address**. Click a recipient to change its type.
Under the list, a legend says "Individual mailbox: gets Snooze and Unsubscribe links." and "Group address: gets none.
Click an address to switch." Emails sent to individual mailboxes include a snooze and unsubscribe link in the footer.
Group addresses do not include these links.
:::

Mail clients show an **Unsubscribe** button for each mail to a single recipient, for SMTP and for Mailgun. A click in
the mail client unsubscribes the recipient at once. The PDF of a report has the job name and the date as its title.

A snooze pauses the job's emails to that recipient for 5 minutes to 8 days. The recipient must pick a duration. The
unsubscribe link stops the emails.

### The snooze and unsubscribe pages

The recipient opens the link in the email and sees one question at a time. These pages are for people who do not use
Anaphora, so the words are short.

- The **Snooze this report** page asks **Snooze for** and offers the choices **1 hour**, **1 day** (chosen at first),
  **1 week** and **Other…** ("From 5 minutes to 8 days."). The button **Snooze** starts the snooze. After a snooze, the
  page says "Snoozed until" and the date, and "The reports start again after that." The button **End the snooze now**
  replaces **Snooze** and ends the snooze early. The link **Stop this report** opens the unsubscribe page.
  For an address that is unsubscribed, the button **Manage subscription** opens the unsubscribe page.
- The **Unsubscribe from this report** page has the button **Unsubscribe**. After that, the button **Subscribe again**
  gives the report back. The page says "You can subscribe again with the same link."
- A link that does not work shows a notice that says why, for example "This link has expired". A link in an email
  works for one year.

![The snooze page of a report: the line that names the recipient and the job, the choices 1 hour, 1 day, 1 week and Other, the Snooze button, and the link Stop this report](images/snooze-page.png)

Each installation signs these links with its own secret, which Anaphora keeps in the database. Links in emails sent
before the upgrade to this version keep working for 90 days. A snooze or an unsubscribe made from such an older link
ends at the end of those 90 days, and the page tells the recipient. To make it permanent, the recipient uses the link
in a newer report.

From 0.20.3, a link names its job. A snooze or an unsubscribe applies to the job of the report it came from, also when two jobs
send to the same delivery interface. A link from a mail sent before 0.20.3 names only the delivery interface.
It works while one job uses that interface. When two or more jobs use it, the old link shows "This link does not
work": the recipient uses the link in a newer report.

## Webhook delivery

Webhooks connect Anaphora to any HTTP endpoint for custom integrations.

### Webhook configuration

| Field              | Description                                                                                                                                             |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| Message template   | Customizable message body with variables.                                                                                                               |
| JSON body template | Define the JSON payload with variables. Shown instead of **Message template** when **Each job writes its own body** is selected in the Webhook interface. |

### Webhook use cases

| Integration           | Description                            |
|-----------------------|----------------------------------------|
| Ticketing systems     | Create tickets for alerts              |
| Chat platforms        | Create messages in collaboration tools |
| Data pipelines        | Feed report data to analytics          |
| Custom dashboards     | Update external status pages           |

## Alert lifecycle

A delivery can send only when an alert starts and when it ends, not at every run. Select **Track this delivery as an
alert** in the delivery. See [Alert lifecycle](./alert-lifecycle.md).

## Multi-channel delivery

Send the same report to multiple destinations:

### Configuration

1. Click **Add a delivery**
2. Select an existing interface, or **Create a delivery interface**
3. Configure the destination
4. Repeat for additional channels

### Example: alert with archive

```
Delivery 1: Webhook e.g. Slack (immediate notification)
Delivery 2: Email (stakeholder distribution)
Delivery 3: S3 (permanent archive)
```

## Send through a delivery only if…

Each delivery can have its own condition. Then one capture serves different audiences. For example, the on-call
channel gets the report only when the error count is high, and the daily digest always gets it.

1. In the **Deliver** tab, open the delivery.
2. Select **Send through this delivery only if…**.
3. Select a **Variable**. You can select a number or a text that the capture fills (**Capture value**, **Calculate** or
   an AI step).
4. Set **Condition operation** and **Condition value**. For a yes/no variable of an AI step, set **Condition** to
   **is Yes** or **is No**.
5. Set **Send when the condition** to **holds** or **does not hold**.

The collapsed delivery shows a summary of the condition, for example `only if errors greater than 100`.

How a run applies the condition:

- The run tests the condition after the capture, on the values of that run.
- When the condition fails, the delivery sends nothing. The log says why. This is not an error: there is no retry, and
  the health of the delivery interface does not change.
- A variable that the run did not fill fails the test. A number test on a value that is not a number also fails. A
  yes/no value counts as `1` or `0`, and a text such as `1500` counts as its number.
- A delivery with no condition always sends.
- When the condition of every delivery fails, the Runs page and the Jobs list show **Skipped**. The run keeps its report.
  The run does not count as sent, so it does not start the throttling period. The next report compares with the report
  before it (see [Values of the previous report](./composer.md#values-of-the-previous-report)).
- A [withheld report](#withheld-reports) stays withheld on every delivery, whatever its condition gives.
- A scheduled run inside a [maintenance window](../administration/maintenance-windows.md) that mutes reports sends
  nothing. The Runs page shows **Skipped**.
- A test send ignores the conditions and sends through every delivery. The log says what a run would do.

To stop the whole run instead, use a **Break** in the capture, or the **Send the report only if…** box of the job.

### Partial success

With multi-channel delivery:

- Anaphora tries each channel independently
- Partial success (some channels succeed, others fail) is logged
- The run and the Jobs list show **Delivery issue**. Job health counts a report that reached nobody as failed, and a
  report that reached some destinations as partly delivered. A delivery that its condition skipped did not reach
  anybody, so it does not make a failed run partly delivered.

## Report links

The links in a delivered email, Slack message or webhook are private. Each run has a secret token, and the links carry
it. The report files (PDF, HTML, images) open for a link with that token, or for a signed-in member of the run's space.
Anyone else gets "not found".

## Withheld reports

When a text block of the report fails, or the report cannot be built, Anaphora does not deliver it. No recipient, bucket
or webhook gets it. The Jobs list shows the job as **Not delivered**, and job health counts the run as failed. The run
does not count as sent, so a throttled job sends the next run. See [Composer](./composer.md#errors-in-a-text-block).

With the S3 file type **PDF & HTML Report**, nothing is uploaded when the HTML copy cannot be built.

## Testing delivery

A test send ignores the condition of each delivery, and sends through every delivery.

Every delivery config includes a test button: **Send a test** for email (SMTP and Mailgun), **Test this delivery** for
Webhook and S3 storage. Use it to verify the configuration before you save the job. **Test run, send nothing** runs
the job and shows the report in the page without notifying any recipients. A test withholds a report with a broken text block in the same
way, and says so. Anaphora logs all steps of the capture and delivery process for troubleshooting. Each AI step adds
one line, for example `AI step "Rate the errors" answered after 2 model calls: 1,234 tokens, 4.1 s.` When the
token budget of the provider refused the step, the line is `AI step "Rate the errors" failed: the provider's token
budget refused it before its first model call, 0.0 s.` When the step stopped or failed before any model call finished
for another cause, the line says so, for example `AI step "Rate the errors" stopped at the time limit before any
model call finished, 150.0 s.`
Select **Debug test run** in the button menu to also receive a video of the capture process.

## Next steps

- [Delivery interfaces](../delivery-interfaces/): configure global interface settings
- [Basic examples](../basic-examples/): see complete job examples
