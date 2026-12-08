---
sidebar_position: 3
description: Read data from Elasticsearch or any JSON API with the Query step. No browser starts. Build high-frequency alerts, compare with the previous run, and keep the runs table short.
keywords: [ Query step, headless alert, ES|QL, Elasticsearch query, cluster health, JSON API, prev variable, quiet runs, Anaphora alerting ]
---

# Query step and headless alerting

The **Query** action reads data over HTTP. It opens no page and uses no browser. Use it to check a value every minute or
every five minutes, and to start a browser only when the value is bad.

Unlimited use of Query steps is a PRO feature. In the Free edition, a job can use a Query step inside its limit of 3
capture actions. See [Features and editions](../getting-started/features.md).

## Add a Query step

In the **Capture** tab, choose **Advanced**, then add the action **Query**. A job can start with a Query step. It needs no
**Navigate** step before it. A job whose first action is a Query step has no Basic mode.

Anaphora makes the call from the server. The call follows the [outbound
policy](../getting-started/installation.md#what-a-capture-and-a-delivery-may-reach). It never follows a redirect and
never sends a forwarding header.

### Service

| **Service**       | What it calls                                                      |
|-------------------|--------------------------------------------------------------------|
| **Elasticsearch** | An Elasticsearch cluster. You choose an **Elasticsearch call**.    |
| **HTTP (JSON)**   | Any URL that answers JSON, with `GET` or `POST`                    |

For **Elasticsearch**, enter the **Cluster URL**. It is the base URL, for example `https://es.example.com:9200`, with no
path, query or fragment.

| **Elasticsearch call** | What it does                                                                                        |
|------------------------|-----------------------------------------------------------------------------------------------------|
| **ES\|QL**             | Runs the **ES\|QL query** with `POST /_query`                                                       |
| **Search**             | Sends the **Search body** (Query DSL as one JSON object) to `POST /{index}/_search`. **Index** is optional. Empty searches all indices. |
| **Cluster health**     | Reads `GET /_cluster/health`                                                                        |

For **HTTP (JSON)**, enter the full **URL** and choose the **Method**. With `POST`, the **Request body** is the body of the
request. The answer must be JSON.

## Variables

Each row of **Variables** fills one variable. You can add up to 20 rows. A variable name follows the same rules as every
other variable of the job, and each name is unique in the job.

| **What to read**         | What it reads                                                                       | Type            |
|--------------------------|-------------------------------------------------------------------------------------|-----------------|
| **ES\|QL column**        | The first row of the column that you name (ES\|QL only)                              | Text or number  |
| **ES\|QL table as HTML** | The whole table as escaped HTML for the report. It keeps the first 500 rows and says so under the table. (ES\|QL only) | HTML |
| **Hit count**            | The total hits of a search (Search only)                                            | Number          |
| **JSON path**            | A path such as `aggregations.total.value` or `hits.hits[0]._source.name`. No wildcard and no filter. | Text or number |

Example. An ES|QL query with one column named `errors`:

```
FROM logs-* | WHERE @timestamp > NOW() - 5 minutes AND log.level == "error" | STATS errors = COUNT(*)
```

A row of type **ES|QL column** with the column name `errors` and the variable `error_count` (type **Number**) fills
`error_count`. A **Conditional block** can then test `error_count`, and a **Break** can stop the run.

## Sign-in and TLS

Never type a credential into a Query step when you can use a [stored secret](../getting-started/installation.md#stored-secrets).

| **Sign-in**       | Fields                                    |
|-------------------|-------------------------------------------|
| **None**          |                                           |
| **Basic**         | **Username**, **Password**                |
| **API key**       | **API key** (the Elasticsearch `ApiKey` scheme) |
| **Bearer token**  | **Token**                                 |

Each secret field has two sources: **Stored secret** or **Type here**. A stored secret keeps the value out of the job.
The secret must:

- belong to the space,
- allow the use **HTTP query**,
- allow the host of the URL, and
- be a login or a token, as the field needs.

The **Headers** field is not for credentials. Anaphora refuses `Authorization`, `Cookie`, `X-API-Key` and similar headers.

Under **TLS (advanced)**:

| Field                                   | Description                                                             |
|-----------------------------------------|-------------------------------------------------------------------------|
| **CA certificate**                      | A stored certificate secret that signs the server                       |
| **Client certificate**                  | A stored certificate secret with its private key                        |
| **Do not check the server certificate** | For a test cluster only. Every stored secret of the call must then allow plain text. Use a CA certificate when you can. |

A stored secret keeps the value away from the job, the run and the log. Anaphora removes the value of every stored secret
from the answer before it reads a variable.

## Test query

The **Test query** button runs the step now, with the values in the editor. It stops after 30 seconds. The result shows the
variable, its type and its value. A long value is shortened in the preview. The button does not save the job.

The **Test capture** button of the job runs Query steps too.

## Limits of one call

| Limit            | Value       |
|------------------|-------------|
| Time             | 30 seconds  |
| Answer size      | 2 MB        |
| ES\|QL columns    | 100         |
| Variables per step | 20        |

A call over a limit fails the run. The error names the limit.

## Compare with the previous run: `prev`

A **Calculate** action and a **Conditional block** can use the value of the previous run. Use `prev.<variable>`:

```
delta = errors - (prev.errors ?? 0)
```

- `prev` is the run before this one, the same run that the recipients last got.
- On the first run, `prev.errors` is empty and arithmetic on it fails the step. Write `prev.errors ?? 0`.
- The job editor refuses a `prev.<name>` that no step of the job sets.
- A test run has no earlier run.
- A **Conditional block** cannot read `prev` itself. Put the change into a **Calculate** action, then test that variable.

So one Query step and one **Calculate** step build a delta or an anomaly alert. The job does not read the page twice.

## No browser until a step needs one

Anaphora starts Chromium for the first step that needs a page: **Navigate**, **Click**, **Type text** and the like. A
**Conditional block** opens no page by itself. Its children do, when the condition lets them run.

- A job whose steps never open a page starts no browser and takes no browser slot. This is the case when a Query step
  tests a value and a **Break** ends the run on a healthy tick.
- A job with a **Query** step first and a **Navigate** step after a **Conditional block** is a hybrid. On a healthy tick the
  run stops before the page opens. On a breach, the run opens the dashboard and takes the snapshot.

Anaphora has two queues. A run that starts with a page waits for a browser slot. Any other run waits in a separate queue
for headless runs, and takes a browser slot only when a step needs one. A burst of headless checks cannot block the
browser jobs.

### Spread of cron start times

A cron that fires every 5 minutes or more often, all day, starts a few seconds after the minute. The offset is fixed for
each job and is different for each job. It stays below 15 seconds for a 1-minute cron and below 30 seconds for a 2 to
5-minute cron. So many jobs on `*/5 * * * *` do not all start in the same second.

## Keep the runs table short: quiet runs

A job on a 1-minute or 5-minute cron makes many runs that find nothing. In the **General** tab, the **Quiet runs** control
has two choices:

| **Quiet runs**       | What happens                                                                              |
|----------------------|-------------------------------------------------------------------------------------------|
| **Keep all**         | Quiet runs follow the **Delete old runs** rule                                            |
| **Keep latest only** | The hourly clean-up deletes older quiet runs                                              |

A quiet run is a scheduled run that did nothing: no error, no warning, no retry and no report sent (a **Break**, a
throttled run or a run where every delivery was skipped).

With **Keep latest only**, Anaphora always keeps:

- the newest quiet run, and every run newer than it,
- every run that failed,
- every run with a warning,
- every run that delivered a report,
- every run that fired or resolved an [alert](./alert-lifecycle.md), and
- every manual run and every test run.

The API field is `quietRunMode`: `all` or `latestOnly`.

## Example jobs

Three built-in job templates use the Query step. See [Headless alerting templates](../advanced-examples/headless-alerting.md).

## Next steps

- [Alert lifecycle](./alert-lifecycle.md): send on fire and on resolve
- [Maintenance windows](../administration/maintenance-windows.md): pause alerts at planned times
- [Capture configuration](./capture.md): the other capture actions
