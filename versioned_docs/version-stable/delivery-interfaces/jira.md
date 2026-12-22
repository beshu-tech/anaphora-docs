---
sidebar_position: 8
description: Create Jira issues from Anaphora alerts. Works with Jira Cloud (REST API v3) and Jira Data Center (REST API v2), with PDF attachment and automatic resolve.
keywords: [ Jira, Jira Cloud, Jira Data Center, issue creation, alert tickets, PDF attachment, Anaphora Jira ]
---

# Jira

Create an issue in Jira for a job run. With an [alert lifecycle](../jobs/alert-lifecycle.md), the interface adds comments
to the open issue while the alert lasts and moves the issue when the alert resolves.

Jira is a PRO feature. See [Features and editions](../getting-started/features.md).

## Interface settings

| Field         | Description                                                                                       | Required |
|---------------|---------------------------------------------------------------------------------------------------|----------|
| Name          | Interface identifier                                                                              | Yes      |
| Jira type     | **Jira Cloud** (REST API v3) or **Jira Data Center** (REST API v2)                                | Yes      |
| Site address  | The address of your Jira site, for example `https://acme.atlassian.net`. For Data Center, add the context path if there is one. | Yes |
| Sign-in       | **Basic: user name and token**, or **Personal access token** (Data Center only)                   | Yes      |
| User name     | Jira Cloud: the email of the account. Basic sign-in only.                                          | For Basic |
| API token     | A Cloud API token. For Data Center: a password or a token.                                         | Yes      |

The token is a secret of the interface. Enter it in the interface form, never in a job.

| Jira type   | Description format         | Sign-in                          |
|-------------|----------------------------|----------------------------------|
| Cloud       | Atlassian Document Format  | Basic (account email and API token) |
| Data Center | Plain text or wiki markup  | Basic, or a personal access token |

The site address must use `https`.

## Delivery settings in a job

| Field                                    | Description                                                                              |
|------------------------------------------|------------------------------------------------------------------------------------------|
| Project key                              | The key of the project, for example `OPS`                                                |
| Issue type                               | The name of the type, for example `Task` or `Incident`                                    |
| Issue summary                            | Liquid template. Empty uses the job name.                                                |
| Priority                                 | The name of a priority, for example `High`. Empty uses the project default.              |
| Labels                                   | Type a label, then press Enter. A label has no space.                                    |
| Attach the report as a PDF               | Adds the PDF of the report to the issue                                                  |
| Comment on the open issue while the alert lasts | On by default                                                                     |
| Move the issue when the alert ends       | The name of a transition, for example `Done`. Empty adds only a comment.                 |
| Message                                  | The description of the issue, as plain text with Liquid                                  |

## How issues are made and closed

A run makes one issue. With an alert lifecycle, Anaphora stores the key of the issue.

- While the alert fires, each notice adds a comment to that issue. Turn off **Comment on the open issue while the alert
  lasts** to stop that.
- The run that resolves the alert adds a comment. If **Move the issue when the alert ends** names a transition that the
  issue offers, Anaphora moves the issue through it. Anaphora reads the transitions of the issue at that moment.
- A new alert after a resolve makes a new issue.

## PDF attachment

The attachment uses two steps: Anaphora makes the issue, then uploads the PDF. Jira needs the header
`X-Atlassian-Token: nocheck` on the upload. If a proxy between Anaphora and Jira removes that header, Jira answers
`403` and the run says so. Change the proxy to keep the header.

## Testing

- The button **Check the sign-in** reads who the token is. It makes no issue. The page says "Jira accepted the sign-in.
  No issue was made."
- A test of a job reads the project and makes no issue.

## Response handling

Any `2xx` answer is a success. Anaphora does not retry a `400`, `401`, `403` or `404` answer. It retries a `429` or a
`5xx` answer.
