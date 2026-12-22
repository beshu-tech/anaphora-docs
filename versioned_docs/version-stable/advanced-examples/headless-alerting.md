---
sidebar_position: 5
description: Three built-in Anaphora job templates for high-frequency alerting that start no browser while all is well - an ES|QL error spike, an Elasticsearch cluster health check and a ReadonlyREST audit anomaly with AI triage.
keywords: [ headless alerting, ES|QL template, blueprint, cluster health alert, ReadonlyREST audit, AI triage, Anaphora blueprints, error spike ]
---

# Headless alerting templates

Anaphora ships three templates (also called blueprints) that use the [Query step](../jobs/query-step.md). Each checks Elasticsearch every few
minutes. While all is well, the run ends at a **Break** and no browser starts. A run that finds a problem goes on.

To use one, click **Create job** and choose the template. Then replace the example addresses with your own, add a
delivery, and turn the job on.

| Template                                       | Schedule        | Browser                  | Needs            |
|------------------------------------------------|-----------------|--------------------------|------------------|
| **ES\|QL Hybrid Error Spike**                  | Every 5 minutes | Only when errors exist   | Kibana dashboard |
| **Elasticsearch Cluster Health (Headless)**    | Every 5 minutes | Never                    |                  |
| **ReadonlyREST Audit Anomaly AI Triage**       | Every 15 minutes| Never                    | An AI provider   |

All three set **Quiet runs** to **Keep latest only**, so the runs table does not fill with checks that found nothing. They
have no delivery. Add one in the **Deliver** tab, for example [PagerDuty](../delivery-interfaces/pagerduty.md) or
[Microsoft Teams](../delivery-interfaces/teams.md), and turn on the [alert lifecycle](../jobs/alert-lifecycle.md) to
send a notice when the problem starts and when it ends.

## ES|QL Hybrid Error Spike

Counts the errors of the last 5 minutes. Opens Kibana only when there are errors.

1. **Query** (ES|QL): counts documents with a 5xx status or an `error` log level in the last 5 minutes, into the variable
   `errorCount`.
2. **Conditional block**: if `errorCount` is less than 1, a **Break** ends the run. No browser starts.
3. **Navigate** (Kibana): opens a dashboard of the last 15 minutes and takes a snapshot.

The report shows the count and the snapshot.

Change the **Cluster URL**, the index pattern in the query and the dashboard URL. Add the sign-in of Elasticsearch and
Kibana.

## Elasticsearch Cluster Health (Headless)

Reads the health of the cluster with no browser at all.

1. **Query** (**Cluster health**): reads `status`, `unassigned_shards` and `cluster_name` into three variables.
2. **Conditional block**: if the status is `green`, a **Break** ends the run.

A yellow or red cluster goes on to the report. The report names the cluster, its status and the number of unassigned
shards.

## ReadonlyREST Audit Anomaly AI Triage

Watches the ReadonlyREST audit index for denied requests, and lets an AI step rate them.

1. **Query** (ES|QL): counts the requests with the final state `FORBIDDEN` in the last 15 minutes.
2. **Conditional block**: if there are none, a **Break** ends the run.
3. **Query** (ES|QL): lists the top 10 users and actions behind the denials, as an HTML table.
4. **AI step** (**Rate the anomaly**): rates the anomaly from 0 to 10.
5. **Conditional block**: if the rating is less than 5, a **Break** ends the run. Nobody gets a notice.
6. **AI step** (**Write the briefing**): writes a briefing of at most four short sentences.

The job sets **Send at most** to 2 hours. A run still happens at every tick, but Anaphora sends the report at most once in
2 hours.

The template needs an [AI provider](../administration/ai-providers.md). When you create the job, choose the provider of
your Space.

## Next steps

- [Query step](../jobs/query-step.md): all fields and limits
- [Alert lifecycle](../jobs/alert-lifecycle.md): notices on fire and on resolve
- [AI Triage](./ai-triage.md): an AI step that remembers incidents between runs
