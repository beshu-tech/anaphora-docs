---
sidebar_position: 8
description: Anaphora release notes and changelog. New features, enhancements, bug fixes, and security updates for Kibana/Grafana report automation.
keywords: [ Anaphora changelog, release notes, new features, updates, version history ]
---

# Changelog: Anaphora release notes

All notable changes to Anaphora are documented here.

## Legend

- 🚨 **Security fix**: security vulnerability patches
- 🚀 **New feature**: new functionality
- 🧐 **Enhancement**: improvements to existing features, platform and quality work
- 🐞 **Fix**: bug fixes

---

## [0.20.3] - 2026-12-21: Query step, alert notices, maintenance windows and new delivery types

This release adds features that change nothing until you use them, and security updates. It changes the database: a
rollback needs the backup from before the upgrade. Before you upgrade, run `bash anaphora-upgrade.sh check 0.20.3` and
read its `NOTE` lines. If you come from 0.20.1 or earlier, read 0.20.2 below too. See
[After the upgrade from 0.20.2](./getting-started/upgrading.md#after-the-upgrade-from-0202).

### What you need to do

- **Does a script, a log shipper or a person read the log as text?** Each log line is now one JSON object. Set
  `LOG_PRETTY=true` and restart for the text of before. See
  [Environment variables](./getting-started/installation.md#environment-variables).
- **Do two or more jobs send to the same delivery interface?** Snooze and unsubscribe links in mails sent before the
  upgrade stop working for them. New reports carry new links. See
  [The snooze and unsubscribe pages](./jobs/delivery.md#the-snooze-and-unsubscribe-pages).
- **Is your host small?** `HEADLESS_WORKER_COUNT` (default 16) sets how many runs with no browser go at the same time.
  Set it lower.

### 🚨 Security

- **Security updates in the image:** the web framework and the operating system packages. Nothing to do: upgrade.
- **Snooze and unsubscribe links name their job.** A snooze or an unsubscribe applies to the job of the report only.

### 🚀 New features

- **The [Query step](./jobs/query-step.md)** reads Elasticsearch, ES|QL or an HTTP endpoint with no browser.
- **[Alert notices](./jobs/alert-lifecycle.md):** a delivery can send one notice when its alert starts and one when it
  ends.
- **[Maintenance windows](./administration/maintenance-windows.md)** skip the scheduled runs of their jobs, or run them
  and send nothing.
- **New delivery types (PRO):** [PagerDuty](./delivery-interfaces/pagerduty.md),
  [Microsoft Teams](./delivery-interfaces/teams.md) (preview), [Jira](./delivery-interfaces/jira.md) and [Alertmanager](./delivery-interfaces/alertmanager.md).
- **Three new templates** for Elasticsearch and ReadonlyREST audit checks.

### 🧐 Enhancements

- **Chromium 159.** The debug video of a run is an AV1 mp4 that Chrome writes.
- **A restart during a delivery keeps the run.** It shows in the Runs list with a delivery issue and is not sent twice.
- **Quiet runs can be compacted.** A job can keep only the newest of its quiet scheduled runs.
- **The certificate switch of a secret** is now named "Allow unverified certificates and http". It works as before.

---

## [0.20.2] - 2026-12-02: Stricter sign-in checks and safer stored secrets

This release has Authfish 1.0.266, the sign-in service inside Anaphora. It makes SAML and OIDC sign-in stricter and
protects stored secrets better. It changes the database: a rollback needs the backup from before the upgrade. Before you
upgrade, run `bash anaphora-upgrade.sh check 0.20.2` and read its `NOTE` lines. If you come from 0.20.0 or earlier,
read 0.20.1 and 0.20.0 below too. See
[After the upgrade from 0.20.1](./getting-started/upgrading.md#after-the-upgrade-from-0201).

### What you need to do

- **Do you use SAML?** Check that your identity provider (IdP) signs the SAML response. Or check that it repeats the
  `InResponseTo` value in the signed assertion (Keycloak does). Test one sign-in before you upgrade production. If SAML is your only sign-in and the IdP is refused, set
  `LOCAL_LOGIN_RECOVERY=true`, restart, fix the setting as a local administrator, remove the variable and restart. See
  [SAML](./administration/authentication/saml.md#checks-on-every-assertion).
- **Do you use OIDC?** Check that your provider puts an expiry time in its logout token (Keycloak 25 does). Check that
  the address where it publishes its keys (`jwks_uri`) does not redirect. If not, a logout at the provider does not end
  the Anaphora session. See [OIDC](./administration/authentication/oidc.md#logout).
- **Check that your activation key has an expiry date.** A key with none runs as the Free edition. The upgrade check
  stops and tells you. See
  [The key needs an expiry date](./getting-started/upgrading.md#the-key-needs-an-expiry-date).
- **Does a step use a selector that is refused after a stored secret is typed?** Change the selector. A save is
  refused, and a saved job stops. The upgrade check lists each such step. See
  [Selectors after a stored secret](./jobs/capture.md#selectors-after-a-stored-secret).
- **Does a script send the session cookie by name?** Over https, the cookie is now named `__Host-authfish_session`.
- **Does a job send a report to a deleted delivery interface?** The delivery now fails and does not retry. Open the
  Deliver tab of the job. Remove the delivery, or pick an interface that exists.
- **Do you change `DB_ENCRYPTION_KEY` by hand?** There are two more steps. See
  [Change the database key](./getting-started/installation.md#change-the-database-key).
- **Do you run a reverse proxy in the same Compose project as Anaphora?** After `apply`, restart it if it answers with
  an error. The script prints the command.

### 🚨 Security

- **A stored secret is safer after it is typed in a capture.** Anaphora removes the `value` attribute from the text
  fields of the page, and only a known set of selectors runs in the next steps. See the list above.
- **SAML sign-in is stricter.** A login must answer a sign-in that Anaphora started, and the response must be signed.
  An IdP that does not do this is refused, and the log says why.
- **OIDC logout is stricter.** The logout token must have an expiry time. Anaphora follows no redirect when it
  downloads the keys of your provider.
- **The sign-in service seals its session file** with a key made from the database key.
- **The image holds fewer packages.** It no longer has `node-gyp`, `tar` and the packages that only they need.
  Regular expressions work as before.

### 🧐 Enhancements

- **A shared secret says so.** The secret pickers show "Name (Shared)" for a shared secret. A space can own a secret
  with the same name, and now you can tell the two apart.
- **License messages say more.** Administrators see the license banner on every page, and it says "The license
  expires today" on the last day. A license that ended says so, with the date and a link to **Settings** > **System**
  > **Activation key**. The Free limits name the editions that lift them. After a downgrade, the banners say that
  existing jobs keep running.
- **The activation key page says what happened.** An error says what to do. A key with no expiry date is refused with
  a text that says so.
- **A new space gives access to nobody but admins.** A space that you add starts with the role `admin` only. The
  `Public` space and every existing space stay as they are.
- **A failed run says why.** Hover the red **Error** or amber **Delivery issue** tag to read the reason. Common
  errors, such as a refused connection or a bad API key, have a sentence that says what to check.
- **A bad capture is not a success.** The test capture shows the status of the page. A run that ends on an error page
  or a login page has a warning. A new job fails in that case, and sends no report. See
  [Capture errors](./jobs/capture.md#handling-failures).
- **The job wizard is easier at first use.** The Back button goes to the step before. The schedule shows the next run in
  the time zone of the server and in your own. A job name has at most 120 characters. A job with a longer name keeps
  working, and its next save asks for a shorter name.
- **Report mails look finished.** A new email delivery starts with the job name, the run time and an **Open report**
  link. Mail clients show an Unsubscribe button. The PDF of a report has the job name and the date as its title.
- **Pages tell you why you cannot open them.** A page that your role does not allow says "You do not have access to
  this page". The login page says "Your session ended. Sign in again."
- **The import checks the file first.** An empty file, a wrong file and a cut file are refused with the reason.
- **The upgrade check reads your license key.** It stops before any change when the new version would run as Free.
  It also stops when Docker Compose v2 is missing or the image cannot be pulled, and it lists what it did not check.
- **The API key of an AI provider is hidden.** The field shows dots, with a button to show the key.
- **An optional check for captures.** `OUTBOUND_CAPTURE_PROXY=on` makes a capture connect only to addresses that
  `OUTBOUND_POLICY` allows. It is off by default. See
  [Capture proxy](./getting-started/installation.md#capture-proxy).
- **One way to load `.env` files.** The scheduler and the application read the same value. See
  [Time limits](./getting-started/installation.md#time-limits).

### 🐞 Fixes

- **An export from 0.19.x or 0.20.0 imports again.** Version 0.20.1 refused it.
- **A delivery to a deleted interface fails with a clear message.** It no longer falls back to a dummy interface.
- **A slow regex space permission stays on after one slow call.** Anaphora disables it only after two runs in a row
  are slow.
- **A call to port 3001 from outside the container now says "Connection refused".** See
  [Port 3001 is closed to other hosts](./getting-started/installation.md#port-3001-is-closed-to-other-hosts).

---

## [0.20.1] - 2026-11-27: Safer sign-in

This release has Authfish 1.0.225, the sign-in service inside Anaphora, and makes sign-in safer. It changes the
database: a rollback needs the backup from before the upgrade. Before you upgrade, run
`bash anaphora-upgrade.sh check 0.20.1` and read its `NOTE` lines. If you come from 0.19.1, read 0.20.0 below too. See
[After the upgrade from 0.20.0](./getting-started/upgrading.md#after-the-upgrade-from-0200).

### What you need to do

- **Tell your users that they sign in once more.** Sessions from before the upgrade end. A session now also ends at its
  maximum age, even while the user works in it.
- **Do you show Anaphora in a frame on another site?** Set `FRAME_ANCESTORS` to the allowed sources, and restart.
  Sign-in in the frame works only when both sites share one domain. See
  [Embedding Anaphora in another site](./getting-started/installation.md#embedding-anaphora-in-another-site).
- **Does your LDAP search filter match the e-mail address?** User names can change. Change your role and space mappings,
  or set `usernameAttribute` to keep the old names. See
  [User names](./administration/authentication/ldap.md#user-names).
- **Does a sign-in setting still hold a sample value from the documentation?** That method stays off now, and the start
  log names it. Put your own values in.
- **Does a space permission use the name of a local account?** It now gives the space only to that local account. The
  start log names each such permission. Check each one.

### 🚨 Security

- **Another site cannot show Anaphora in a frame.** Every page allows only Anaphora itself, unless you set
  `FRAME_ANCESTORS`.
- **LDAP user names come from one unique attribute.** See the list above.
- **A sign-in method with a published sample value stays off.**
- **A space permission for a local account's name gives the space only to that account.**
- **The first-time setup page closes when an administrator exists.**
- **SAML sign-in requests are stricter.** A user who starts a sign-in in one browser and ends it in another starts again.
- **A secret that you type in the sign-in settings is always stored encrypted.**
- **Failed LDAP sign-ins count against the real directory account.** The sign-in limits protect that account.
- **The image has an updated `libpam`** for CVE-2025-6020.

---

## [0.20.0] - 2026-11-26: Stored secrets

This release adds stored secrets. It changes the database: a rollback needs the backup from before the upgrade. Before
you upgrade, run `bash anaphora-upgrade.sh check 0.20.0` and read its `NOTE` lines. See
[After the upgrade from 0.19.1](./getting-started/upgrading.md#after-the-upgrade-from-0191).

### What you need to do

- **Set `SECRETS_KEY` or `SECRETS_KEY_FILE` before you store secrets.** Use a key of 32 bytes (hex or base64). Keep it
  with your backups: a restored database cannot read its secrets without it. See
  [Stored secrets](./getting-started/installation.md#stored-secrets) and
  [Backup](./administration/backup.md#keep-the-secrets-key).
- **Run the upgrade check.** It lists each typed credential as a warning, and each broken reference to a stored secret
  as an error. Fix the errors first. A typed credential still runs.
- **Does a script run `nix` or `nix-env` with `docker exec`?** It stops working. The image has no Nix package manager.
  Chromium and the captures are the same.
- **Do you export the login settings as YAML?** The file holds no secret or password. Type the secrets again after you
  import it into another install. When you change the LDAP URL or the OIDC issuer, type the secret again in the same
  save.

### 🚀 New

- **A Secrets page.** A secret has a name, a type (login, token, key pair or certificate), the hosts that may receive
  it and the uses it may serve. A capture login, a typed text step, a delivery interface field and the key of an AI
  provider can name a secret. The value is never shown again. Each picker has an **Add secret** button, and **Move to a
  stored secret** next to a typed field makes a secret from it. See
  [Stored secrets](./getting-started/installation.md#stored-secrets).
- **A stored value goes only over TLS.** With "Allow http and unchecked certificates" off, a stored value goes only to
  https pages, and over https or verified SMTP.
- **A secret pauses after failed logins, and can expire.** The health monitoring mails once for each pause and each
  expiry.
- **A run does not keep a revealed value.** Runs from before the upgrade are not changed: delete them if that matters.
- **A job with an admins-only secret is locked for writers.** An admin clones it.
- **A secret that is in use cannot be deleted.**
- **Enterprise: shared secrets, a change log, and secrets from outside.** A secret can take its value from a variable, a
  file, Vault, OpenBao, or AWS Secrets Manager or SSM Parameter Store.

### 🚨 Security

- **The login settings page keeps its secrets on the server.** It shows a fixed mask for each password, client secret
  and key, with **Replace** to type a new value.

### 🧐 Enhancements

- **The image is smaller.** It drops packages that Chromium never loaded. Nothing else changes for you.

### 🐞 Fixes

- **A delete of runs or jobs stops when an import replaces the database.** The delete checks the database at each page
  and stops with a message. Run it again on the restored database if you still want it. This covers **Delete all
  runs**, a delete of selected runs and a delete of jobs.

---

## [0.19.1] - 2026-11-15: Time limits, an address policy, run warnings, and a simpler Data page

These changes come in 0.19.1, the release after 0.18.0. The image 0.19.0 is on Docker Hub, but it has no release
notes: use 0.19.1. This release changes the database: a rollback needs the backup from before the upgrade. Before you
upgrade, run `bash anaphora-upgrade.sh check 0.19.1` and read its `NOTE` lines. See
[After the upgrade from 0.18.0](./getting-started/upgrading.md#after-the-upgrade-from-0180).

### What you need to do

The list starts with the changes that can stop a job or a delivery.

- **A proxy, a monitor or a health check calls port 3001?** It gets "Connection reset by peer" now. The application
  behind the sign-in service listens inside the container only. Change the caller to port 3000 or to the HTTPS address
  of Anaphora. Your data and your jobs are not affected. See
  [Port 3001 is closed to other hosts](./getting-started/installation.md#port-3001-is-closed-to-other-hosts).
- **A custom AI provider has no endpoint?** Set its endpoint, or change its provider to OpenAI. A provider of the type
  "Custom (OpenAI API compatible)" with no endpoint now fails its AI actions. See
  [Adding a provider](./administration/ai-providers.md#adding-a-provider).
- **You removed a space, and its jobs still ran?** They stop at the upgrade. A job whose space is not in the space list
  of the settings has no run, retry or catch-up run. Nothing is deleted. Look at the `[spaces]` lines of the check. See
  [How runs are scheduled](./jobs/general.md#how-runs-are-scheduled).
- **A webhook answers with a redirect?** The delivery fails now. Press **Test** on each webhook interface, and enter
  the final URL where it names a host. See [Webhook](./delivery-interfaces/webhook.md#response-handling).
- **A capture or a delivery aims at a cloud metadata address, a link-local address, or a port of Anaphora?** It is
  refused now. See
  [What a capture and a delivery may reach](./getting-started/installation.md#what-a-capture-and-a-delivery-may-reach).
- **A webhook sets a header such as `X-Forwarded-For`?** Anaphora does not send it now. Remove it from the interface,
  or the next save is refused. See [Webhook](./delivery-interfaces/webhook.md#custom-headers).
- **Your pages or your mail relay are slow?** Set the [time limits](./getting-started/installation.md#time-limits)
  before the first slow day. A delivery that does not finish is stopped now. See
  [Time limits](./getting-started/installation.md#time-limits).
- **A cron has more than 1024 characters?** It does not run, and a save refuses it. Write a shorter one. See
  [Scheduling](./jobs/general.md#advanced-cron).
- **A text replacement uses a lookahead, a lookbehind or a backreference?** It is skipped now, and the text stays as it
  was. Rewrite it. See
  [Process text and regular expressions](./jobs/capture.md#process-text-and-regular-expressions).
- **A text block or a delivery template has more than 1,000,000 characters?** A save refuses it. A template that is
  already saved still renders. The check lists templates that fail.
- **Your server is in a time zone with a clock change?** Some firings move on the two days of the change. See
  [Clock changes](./jobs/general.md#clock-changes). A server in UTC is not affected.
- **A tool reads reports from an S3 bucket by their path?** New reports have a new key: the last folder holds the run
  ID. Change the tool. See [Object names](./delivery-interfaces/s3.md#object-names).
- **A script calls the JSON API, or posts to `/guest/api/import`?** Read the points under
  [API for AI agents](./administration/agent-api.md#errors). An import with no `Content-Length` gets `411`: send the
  file with `curl -X POST -T file`.
- **A script unzips the `.ana` export?** It breaks. The export is now the database file itself. No earlier version can
  import it. **Make the export that you keep for a rollback before the upgrade, with the old version.** See
  [Backup](./administration/backup.md).
- **Users that you do not fully trust had access to your instance?** Rotate the `AI_API_KEY` of the environment. See
  [AI providers](./administration/ai-providers.md#adding-a-provider).
- **You run Anaphora under an orchestrator that restarts a container that reports unhealthy, and your history is
  large?** Set a long start period before you upgrade. See
  [A large history](./getting-started/upgrading.md#a-large-history-the-first-start-waits).
- **A monitor must not see captured values?** Revoke its observer key. Each observer key, also an existing one, now
  reads the Prometheus metrics too.
- **You copy files out of `storage/backups/`, or an import was interrupted?** `anaphora-upgrade.sh` does not copy
  `storage/backups/`. Copy a `restore-*` folder out before you upgrade. See
  [The copy from before an import](./administration/backup.md#the-copy-from-before-an-import).

Also expect these changes. They need no action, but you can see them:

- Some retries, and the throttle, run at other times. A job whose attempts take long retries more often, and the load on
  a slow source can grow. A run inside the throttle time says **Throttled**, and the
  counts of the Reports page and the Overview fall. See [Retry policy](./jobs/general.md#retry-policy) and
  [Run statuses](./data-retention/runs.md#run-statuses).
- A run that comes close to a limit, or that has another note, shows a warning. The health monitoring can mail you
  about it once.
- Many labels of the screens have new, plainer names. For example, **Max Notify Freq** is **Send at most**, **Run
  Expire Time** is **Delete old runs**, **Retry on failure** is **Retry**, **Time select** is **Time range**, **Wait
  before continue** is **Wait**, and **Delete ALL** is **Delete all runs**. Nothing that you stored changes. See
  [General settings](./jobs/general.md) and [Capture](./jobs/capture.md).

### 🚨 Security

- **Captures and deliveries refuse addresses that a server should not call.** The default refuses the cloud metadata
  addresses, link-local addresses, special ranges and the ports of Anaphora itself. It keeps loopback, private networks
  and internal names open. `OUTBOUND_POLICY=strict` also refuses loopback and private addresses. In both modes,
  `OUTBOUND_ALLOWED_HOSTS` lists hosts that a capture and a delivery may reach whatever their address. The ports of
  Anaphora stay refused. The policy covers the pages of a capture,
  webhooks, S3 endpoints, SMTP hosts and custom AI endpoints. An unknown value stops the start. See
  [What a capture and a delivery may reach](./getting-started/installation.md#what-a-capture-and-a-delivery-may-reach).
- **A webhook never sends a forwarding header** (`X-Forwarded-For`, `Forwarded`, `X-Real-IP` and the like). See
  [Webhook](./delivery-interfaces/webhook.md#custom-headers).
- **A stored AI key goes only to the endpoint that it was saved with.** When you change the provider or the endpoint,
  enter the key again. A custom AI provider needs an endpoint. See
  [AI providers](./administration/ai-providers.md#adding-a-provider).
- **Each space has its own background images.** The picker lists the images of the space. A job or a template that
  names the image of another space is refused on save. An image that you uploaded before the upgrade stays shared:
  every space can use it, and only the System role deletes it.
- **Snooze and unsubscribe links are safer.** Each installation now signs them with its own secret. Links in emails
  sent before the upgrade keep working for 90 days.
- **A capture that ends sends no more requests.** The browser stops at once when the capture ends.

### 🚀 New

- **Time limits you can set.** Four variables raise the limits that were fixed: `CAPTURE_STEP_TIMEOUT_SECONDS`,
  `NAVIGATION_TIMEOUT_SECONDS`, `RUN_DEADLINE_SECONDS` and `SMTP_DELIVERY_TIMEOUT_SECONDS`. Each default is the old
  value. A run that fails at a limit says which one. See
  [Time limits](./getting-started/installation.md#time-limits).
- **Run warnings.** A run stores what it noted and did not fail on, for example a wait that took more than 80% of its
  limit, a page that did not finish loading, Grafana panels that had not drawn, or a regular expression that was
  skipped. The **Runs** page has a **Warnings** column and a **With warnings** filter. The Jobs list marks a job whose
  last run has warnings. See [Run warnings](./data-retention/runs.md#run-warnings).
- **A mail for a new run warning.** The health monitoring mails one message when the last run of a job gets a warning
  that you were not told about, once for each job and kind. Nothing is mailed at the upgrade for a warning that is
  already there. See [Run warning mail](./administration/self-monitoring.md#run-warning-mail).
- **Upgrade notes.** The check script, the start log and a new **Upgrade notes** page in the app list what the new
  version refuses or changes in your stored jobs, with what to do. The page is in the side menu for the System role and
  for the admin of a space. See
  [The Upgrade notes page](./getting-started/upgrading.md#the-upgrade-notes-page).
- **Prometheus metrics.** `GET /guest/api/metrics` gives the last run of each job, in all spaces, in the Prometheus
  text format: the number variables, the start time, the duration and the health of the run. Send an observer key as
  a Bearer token. **Settings** > **Application** > **API Keys** shows the URL. See
  [Prometheus metrics](./administration/self-monitoring.md#prometheus-metrics).
- **Compare with the previous report.** Text blocks and delivery messages can read `prev.<variable>`, the value in the
  last report that reached a recipient, and `delta.<variable>`, the change of a number since then. See
  [Values of the previous report](./jobs/composer.md#values-of-the-previous-report).
- **A condition on each delivery.** **Send through this delivery only if…** sends the report through one delivery
  only when a captured value passes a test. When every delivery skips the report, the run shows **Skipped**. A test
  send ignores the conditions. See [Send through a delivery only if…](./jobs/delivery.md#send-through-a-delivery-only-if).
- **A warning for a regular expression that Anaphora does not support.** The editor warns under the field of a
  replacement with the regex button. See
  [Process text and regular expressions](./jobs/capture.md#process-text-and-regular-expressions).

### 🧐 Enhancements

- **The screens use plain words, and each control says what it does.** The job editor has four sections on the General
  tab: **Name**, **Schedule**, **If a run fails** and **Storage**. **Send at most** has the choices **Every run** and
  **Once every**. **Delete old runs** is a switch. The Capture tab has a **Basic** or **Advanced** control, and a line
  under each field. The delivery interface forms go in the order of the work, and a password or an API key shows as
  dots. Every list that has no row says what to do first, and an empty space shows a **Get started** card. The Runs
  page has **Delete all runs** with a confirm that shows the number of runs. The snooze and unsubscribe pages ask one
  question each. The app fits a narrow window. Stored jobs, runs and delivery interfaces work as before. See
  [General settings](./jobs/general.md), [Capture](./jobs/capture.md), [Delivery](./jobs/delivery.md#the-snooze-and-unsubscribe-pages)
  and [Delivery interfaces](./delivery-interfaces/index.md).
- **Settings > Data shows one topic at a time.** It has five tabs: **Export**, **Import**, **Move the files**, **API**
  and **Legacy (JSON)**. The import has three steps: choose a file, check it, replace the database. After you pick a
  file, the page shows the disk that the import needs against the free space. A failed import shows one next step.
  Every export and import works as before. See [Backup](./administration/backup.md#ui-backup).
- **The export has no size limit.** The `.ana` file is the database itself, made from a copy while Anaphora keeps
  running. A download that reads at least about 10 KB/s, with no pause longer than 5 minutes, is not cut. See
  [UI export](./administration/backup.md#ui-export).
- **The import has no size limit, and the login page keeps answering while it checks a large file.** The file goes to
  disk, and Anaphora checks it while the database runs. The database stops only for the last step. The upload must end
  within 5 minutes, and the disk needs room for the file. A file that is no good is refused before anything changes.
  See [UI import](./administration/backup.md#ui-import).
- **An import never deletes the last good copy of your database.** Anaphora replaces the database with an older copy
  only when the file in `storage/` is proven bad and the copy belongs to an import that was running. Otherwise it
  refuses to start, moves nothing, and prints the steps. After the first good start, a missing database is a stop, not
  a new install. See [The copy from before an import](./administration/backup.md#the-copy-from-before-an-import).
- **The AI step editor reads top to bottom.** The step is a card of numbered sections: **Instructions**, **Variables**,
  **Rows it can see**, **Tools** and **Try it**. Each number has a mark that shows what is complete and what needs
  attention. The trial and the assistant share one card with two tabs, **Trial** and **Assistant**. The editor fits
  a narrow screen. See [The editor](./jobs/ai-step.md#the-editor).
- **The AI step editor uses plainer words.** The sections are named **Variables** (was "Fills in"), **Rows it can see**
  (was "Can see"), **Tools** (was "Can do"), **Memory between runs** (was "Remembers") and **Limits** (was
  "Guardrails"). The editor says "limit", not "cap". **Who answers** names the provider. **Try it** is off with one
  reason beside it until the step has a provider, instructions and a variable name. The cost shows once, next to
  **Try it**. No setting, stored step or run changes. The names in a job's JSON do not change.
- **A capture of a Metabase dashboard waits for the queries of its cards.** A card with a slow query is no longer
  captured while it still shows its loading spinner. A card that is still loading when the capture reads the page adds a
  warning to the run. A capture with a slow card takes as long as the card, up to the limit of the wait. Every
  navigation now starts after Anaphora listens to the network, so a page that fires requests at once is waited for, up
  to about 5 seconds more. See [Metabase dashboards](./jobs/capture.md#metabase-dashboards).
- **Every wait of a capture warns when it comes close to its limit**, also a value read as text, an element screenshot,
  a login and the Kibana page load. A Kibana page that did not finish loading stores a warning too. See
  [Run warnings](./data-retention/runs.md#run-warnings).
- **A page whose network never goes quiet is a warning, not a success.** The run stores that the page did not finish
  loading and goes on with the page it has. A ReadonlyREST or Grafana login on such a page no longer fails. See
  [Run warnings](./data-retention/runs.md#run-warnings).
- **A Grafana capture waits for slow panels, up to the step limit.** A dashboard whose loading bars outlast the step limit
  fails the step in every language of the Grafana interface. Grafana panels that had not drawn show as a warning. See
  [Run warnings](./data-retention/runs.md#run-warnings).
- **Runs, Home and Reports open fast on a large history.** The Runs page opens in about 3 ms at 1,000,000 runs. The
  first start of this version builds a table for these pages and waits for it. See
  [A large history](./getting-started/upgrading.md#a-large-history-the-first-start-waits).
- **A run inside the throttle time says Throttled, and a run whose recipients all snoozed says Skipped.** The Runs
  **Status** filter has an option for each. See [Run statuses](./data-retention/runs.md#run-statuses).
- **The throttle counts the time between two firings.** The time that a run waits in the queue, or takes to capture,
  does not move the window. A report that reached nobody does not start it, so its retry sends. See
  [Notification throttling](./jobs/general.md#notification-throttling).
- **Retries count attempts.** The number of retries is the number that you set, and each delay counts from the end of
  the attempt before it. See [Retry policy](./jobs/general.md#retry-policy).
- **One run at a time for each job.** A save, a bulk switch or a database import during a run no longer starts a second
  run. See [How runs are scheduled](./jobs/general.md#how-runs-are-scheduled).
- **A delivery that does not finish is stopped, and frees its worker.** A webhook stops after 60 seconds, a Mailgun
  message after 5 minutes, one SMTP mail after 5 minutes and an S3 upload after 10 minutes. Mailgun sends 3 messages at
  once. A delivery error names the network cause, for example that the connection was refused. See
  [Time limits](./getting-started/installation.md#time-limits).
- **A webhook that answers with a redirect says so in plain words.** The text names the host of the new address and
  tells you to enter the final URL. The run is not retried. See
  [Webhook](./delivery-interfaces/webhook.md#response-handling).
- **A manual run says how it ended.** The message names the state of the run and takes its colour. **Run** on several
  jobs ends with one line that counts the states.
- **Runs: Today and This week follow your time zone.**
- **The job editor asks before you leave with unsaved changes**, after any edit.
- **An AI provider that you add in another tab shows in the job editor at once.**
- **A failed AI budget alert is sent again.** The alert counts as sent only after the mail server took it, and a relay
  that is down is tried again after 10 minutes, then 20, 40 and so on, up to every 6 hours. See
  [Budget alerts](./administration/ai-providers.md#budget-alerts).
- **A cron has a length limit, and a clock change is handled.** A save refuses a cron over 1024 characters. A job at
  fixed times runs once in a clock change. See [Scheduling](./jobs/general.md#advanced-cron) and
  [Clock changes](./jobs/general.md#clock-changes).
- **The health answer without credentials, or with an observer key, can be about 10 seconds old.** Its delivery summary
  covers the last 24 hours. See [Health API](./administration/self-monitoring.md#health-api).
- **A failed health alert is sent again at the next check.** The health monitoring marks a new colour of a job as
  reported only after the alert is delivered. Until then, each check tries again, and the log says why it failed. See
  [Self-monitoring](./administration/self-monitoring.md#set-up-health-alerts).
- **`SKIP_NOTIFIER=true` shows Skipped.** Each delivery is recorded as skipped, not as a success. A skipped delivery does
  not start the throttle time, and `prev` and `delta` stay empty. See
  [Installation](./getting-started/installation.md#environment-variables).
- **An AI answer longer than 1,000,000 characters fails the step.** See [The AI step](./jobs/ai-step.md#costs-and-limits).
- **The AI provider form and the Free limit banners say more.** **Test** asks for a missing API key instead of failing
  with a generic error. When the model list is empty, the form says why: the API key or the endpoint is missing, or the
  request failed with its own error. A banner on the Free edition says that a limit is reached when you are exactly at it,
  and gives the count and the limit when you are over it. A job with too many capture actions says how many to remove.
  See [Adding a provider](./administration/ai-providers.md#adding-a-provider).
- **A killed Anaphora process leaves nothing behind**, also outside Docker. The browser of a capture and its profile
  folder end with it, and a template in an endless loop stops by its own clock.
- **A delete that fails halfway no longer leaves a run without its report.** A run and its retries stay or go together,
  and a large delete does not stop the application.
- **The health check of the image waits 30 seconds before it counts a failure** (it was 5).
- **A second save of the same copy is refused.** When two tabs, or a tab and a script, save the same copy of a job or a
  template, the second save gets "Someone saved this job after you opened it" (a 409 in the JSON API) and writes
  nothing.

### 🐞 Fixes

- **S3 reports no longer replace each other.** The key of an object now ends with the run ID, in the form
  `<job name>/<date>/<time>-<run ID>/report.pdf` (`report.html` for an HTML copy), with date and time in UTC. Objects
  already in the bucket stay as they are. See [Object names](./delivery-interfaces/s3.md#object-names).
- **`{% if flag != prev.flag %}` works for a yes/no value.**
- **A restore notice that cannot be read no longer hides the ones that can.**
- **The jobs of a removed space stop running**, and run again when the space comes back. The data stays.

---

## [0.18.0] - 2026-10-09: Safer sign-in

A security update for the sign-in. It carries no database migration: the upgrade replaces the image, and you can go
back to 0.17.0 the same way.

### What you need to do

- **Most installations: nothing.**
- **You sign in with single sign-on only, and have no local administrator?** Create one in **Settings**. It is your
  way in when single sign-on is off, for example after a mistake in an `OIDC_*` variable or a change of licence.
  Without it, the first-time setup page opens again while single sign-on is off.
- **The start log or the upgrade script says that no one can administer Anaphora yet?** Open the address it shows and
  create the first administrator now. `ADMIN_USERNAME` and `ADMIN_PASSWORD` apply only to the very first start of an
  empty installation, so setting them later does not close that page.

### 🚨 Security

- **Settings that come from your environment variables are locked.** The settings page cannot change them.
- **The first-time setup page creates local user accounts, and nothing else.** It cannot change any other setting.
- **The OIDC client secret from your environment stays out of the database**, and the settings page does not show it.
- **Connections that stay open (WebSockets) get the same sign-in checks as normal page loads**, and they close when
  the user signs out. Anaphora itself does not use them.
- **Security fixes in the image:** `perl-base` 5.36.0-7+deb12u4 (CVE-2026-13221 and six more), `handlebars` 4.7.10
  (CVE-2026-106445, CVE-2026-106446), `shell-quote` 1.12.0 (CVE-2026-102422), `sharp` 0.35.5 (GHSA-wq5f-xc86-pv6w)
  and `source-map-js` 1.2.2 (CVE-2026-93749).

### 🧐 Enhancements

- **Single sign-on administrators skip the first-time setup page.** When `OIDC_SYSTEM_GROUPS` names your
  administrators, they sign in with single sign-on from the first start, and the setup page does not open. See
  [System groups](./administration/authentication/index.md#system-groups).

### 🐞 Fixes

- **The first-time setup page no longer turns off OIDC sign-in.**
- **A first start that fails leaves nothing half-saved.** The next start begins clean.

The sign-in service in this release is Authfish 1.0.190.

---

## [0.17.0] - 2026-10-04: Observer keys, AI triage, and single sign-on admins

This release carries three database migrations. `AddApiKeys` adds a table.
`SamlClockSkewChecked` and `OidcSettingsExplicit` come with Authfish 1.0.166,
the sign-in service, and change saved SAML and OIDC settings (see below).
Anaphora now runs Authfish 1.0.183. Some of the licence, LDAP and sign-in
changes change what an existing install does, or stop a login or a logout that
worked before. Read
[After the upgrade from 0.16.0](./getting-started/upgrading.md#after-the-upgrade-from-0160)
before you upgrade.

### 🚀 New

- **Kibana AI Triage, a built-in template that reasons before it pages.**
  It counts the 5xx errors of the last hour and of the hour before, counts
  the traffic, takes the overview dashboard, and asks the AI provider for a
  severity from 0 to 10, with the rules an on-call engineer applies: load is
  not a failure, a silent source is. Below 7 the run stops and nobody is
  notified. At 7 and above a second AI action writes the briefing that goes
  with the report. When the space has exactly one AI provider, the new job
  uses it. With several or none, the form asks which. See
  [AI providers](./administration/ai-providers.md#the-kibana-ai-triage-template).
- **A monitor reads job health with a key of its own.** **Settings** >
  **Application** > **API Keys** creates an observer key. The monitor sends it
  in the header `Authorization: Bearer <key>` to `/guest/api/health` and reads
  every job and delivery interface by name, with its schedule, its recent runs
  and the delivery counts of the last 24 hours. Error texts stay out: they can
  quote captured data. Before, the names needed the password of a system user,
  stored in the monitor. The key is shown once; Anaphora keeps only a hash. The
  list shows when each key was last used, and revokes a key. A revoked or
  mistyped key gets 401, so the monitor raises an alert instead of reading the
  anonymous answer, where every job looks the same. A key in the query string
  is not read: query strings end up in proxy logs. See
  [Self-monitoring](./administration/self-monitoring.md#observer-keys).
- **A ready curl test for an observer key.** **Settings** > **Application** >
  **API Keys** shows a curl command that calls the health API with the key,
  right after the key is created, and one that asks for the key without
  putting it in the command or the shell history. A wrong key makes curl fail
  with 401 instead of printing the anonymous answer. Application Settings also
  fits narrow screens now.
- **Single sign-on users can manage the settings.** A user who signs in with
  OIDC, SAML or LDAP gets the system role (the **Settings** menu) when one of
  their groups is in the system groups of that method: `OIDC_SYSTEM_GROUPS`
  for OIDC from the environment, or **System groups** in **Settings** >
  **System** > **Auth** > **OIDC**, **SAML** or **LDAP**. Names match whole and
  with case. Use a name that
  is unique at the provider (an LDAP group DN, a Keycloak realm role or full
  group path). Before, only a local user could have the role. A change applies
  at the next request of the user. SAML users of a provider that sends one
  attribute per role now get every role, not only the first, and LDAP users get
  each name of a group that has several: check the space permissions that
  match these roles. See
  [System groups](./administration/authentication/index.md#system-groups).

### 🧐 Enhancements

- **Every health answer carries `status` and `counts`.** The listing of the
  system user now has them too, so a monitor keeps every field it reads when it
  moves from no credentials to a key.
- **A licence that expires applies Free within the hour.** Free has its limits (two jobs, two delivery interfaces, SMTP only, one AI
  provider). The rows past these limits stay readable.
- **A licence that ends leaves only the administrators.** Free gives every user
  the system role. An install that runs on Pro or Enterprise (a trial too) with
  this release or a later one now lets only the administrators in when it goes
  to Free: the other users are signed out, their sessions end (also a session
  from before a restart), and the login page tells them why. An administrator
  logs in and renews the licence in **Settings** > **System** > **Activation
  key**, and can give the System role to the users who must keep working (the
  role stays editable on Free). Anaphora records the paid key in
  `storage/paid-edition-seen`: delete that file and restart to go back to Free
  for every user. A new install on Free works as before, and so does an install
  whose paid key ended before this release.
- **An upgrade from Free gives each user the role saved for them.** Free gives
  every user the system role. It now applies that role at each request and
  saves nothing: **Settings** shows the
  role of each user, and an upgrade applies it. A user added on Free has the
  role User and no space roles: give them their roles after the upgrade. **An
  install that ran on Free before this release has every local user saved as
  System** (the first start saved it too), and nothing can tell those users
  apart from real administrators: after the move to Pro or Enterprise, set the
  role of each user in **Settings**. Until then, these users also pass the
  rule above that lets only the administrators in.
- **LDAP settings that cannot work are refused at start**, and the settings
  page shows why: a user filter without `{{username}}`, a filter that does not
  parse, a group filter with no user in it, a CA certificate that Node cannot read. Check the
  LDAP settings before you upgrade: an install that runs on one of these has no
  LDAP login after the upgrade.
- **An LDAP login that hangs ends after 10 seconds**, and a refused LDAP login
  shows a reference. Give it to your administrator: every log line of that login
  carries `[login <reference>]`, with the reason (wrong password, disabled,
  expired, locked, wrong service-account password, directory down).

### 🚨 Security

- **A login from another site is refused (403).**
- **The limit on failed logins holds.** This release closes ways around it.
- **A request path that a browser never sends is refused (400).** Authfish
  answers 400 to a path with `.` or `..` segments (also percent-encoded) or a
  `\`, before a page or the app sees it. Browsers resolve such paths
  themselves. A script that builds URLs by hand must send the resolved path.
- **A space permission by user name no longer matches an LDAP mail address**
  (`mail`, `proxyAddresses`, `otherMailbox`). It matches the login name and the
  unique names of the entry (such as `sAMAccountName` and
  `userPrincipalName`). A permission pattern that is not a valid regular
  expression is refused on save.
- **A regex space permission can match the whole name.** A new button next to
  `.*` sets the mode: `^$` for the whole name, `~` for any part (the only mode
  before). A new permission matches the whole name. A permission saved before
  keeps matching any part, and the log names it at each start: check the names
  that it must match before you set it to `^$`. An expression that runs longer than 100 ms on a name matches
  nobody until a restart, and the log names it. **Do not roll back to an older
  Anaphora** after you change a permission: older versions drop the mode, and
  the permission matches any part again. See
  [How a permission matches](./administration/spaces.md#how-a-permission-matches).
- **OIDC checks the TLS certificate of the issuer at every address.** An
  `https` issuer URL (`OIDC_INTERNAL_ISSUER` when set, else `OIDC_ISSUER`) on an
  IPv4 address, `localhost`, a `*.localhost` name or `[::1]` now needs a
  certificate that names that address and a trusted CA, or OIDC sign-in stops: the start log says `OIDC issuer discovery failed:` and
  the reason, and the upgrade script shows it. `OIDC_TLS_CA_CERT` gives the CA
  as PEM and keeps the check on: use it if you can.
  `OIDC_TLS_INSECURE_SKIP_VERIFY=true` turns the check off: use it only on a
  network you trust.
  `OIDC_CLOCK_TOLERANCE_SECONDS` lets the ID and logout tokens be that many
  seconds off the clock of the provider (default 0). A bad value in one of
  these leaves OIDC off. OIDC set up in the settings page needs no action: the
  upgrade turns the switch on where the old rule skipped the check, and the
  start log warns about it. See
  [The TLS certificate of the issuer](./administration/authentication/oidc.md#the-tls-certificate-of-the-issuer).
  A correction to the 0.16.0 notes: Authfish keeps a copy of the OIDC settings
  from the environment in its database, the client secret included.
- **SAML and OIDC sign-in follow the rules of ReadonlyREST (Authfish 1.0.166).**
  Some of these changes can stop a login or a logout that worked before:
  - SAML checks the Audience. An identity provider that sends another
    Audience, or none, fails every login: set `extraConfig.audience`.
  - A SAML login that starts at the portal of the identity provider is
    refused. `extraConfig.validateInResponseTo: never` accepts it again.
  - A logout that the SAML provider starts must be signed. Unsigned, it
    leaves the Anaphora session open. Keycloak: turn on "Sign documents" in
    the client.
  - A saved SAML clock skew of `-1` (no time check, the old default) becomes
    `0`. A server clock behind the clock of the provider then fails with "SAML
    assertion not yet valid": sync the clocks, or set
    `accepted_clock_skew_ms`.
  - A user whose provider sends exactly one group now gets that role. Before,
    the user got no role.
  - A SAML assertion or an OIDC profile without the username attribute is
    refused.
  - OIDC logout goes to the logout endpoint that the provider publishes,
    unless `OIDC_INTERNAL_ISSUER` is set (then it keeps the Keycloak logout
    path on `OIDC_ISSUER`). A logout at the provider ends the Anaphora session
    too when the back-channel logout URL of the provider is
    `<PUBLIC_URL>/auth/logout-oidc/backchannel`.
- **The session cookie is `Secure` behind a TLS proxy.** When the reverse
  proxy says that the request came over https (`X-Forwarded-Proto`), the cookie
  is `Secure`. Over plain http it stays as before. You do not set anything.
  The start log now warns when the certificate of an `ldaps://` server is not
  checked (Authfish 1.0.167).
- **Security updates.** Next.js 16.3.8 closes a critical remote code
  execution in `next/og` (GHSA-vcvr-r3jv-pc5j); `brace-expansion` closes two
  denial-of-service advisories (CVE-2026-102276, CVE-2026-102278); `moment`
  2.31.0 (CVE-2026-17495), `serialize-javascript` 7.1.2
  (GHSA-gfhx-hw2g-v5hg) and `fast-uri` 3.1.8 (GHSA-hrr3-gc8f-f4qj); the image
  moves to the Debian snapshot of 1 October 2026, which brings `libexpat1`
  2.5.0-1+deb12u4 (six CVEs) and `xz-utils` 5.4.1-1+deb12u2.

### 🐞 Fixes

- **An `if` can test a number that an AI action returns.** The form refused
  it as an invalid variable. The answer must be a bare number, or hold exactly
  one number ("Severity: 7", "7/10"). Any other answer fails the run, so a
  branch never runs on an answer that nobody can read. Before, a wordy answer
  compared as not-a-number and an empty one as 0.
- **A failed sign-in at the provider lands on the login page.** An expired
  Keycloak login answered 500. The login
  page now says why. A session that is already signed in goes on to the app.
  No error shows a stack trace (Authfish 1.0.165).
- **The login page works behind a proxy with small header limits.** It set a
  5 KB cookie with its branding and themes. nginx answered 502 on login after
  the 0.16.0 upgrade, and browsers drop cookies over 4 KB. The page now reads
  that configuration from the server (Authfish 1.0.164).
- **The upgrade script shows its question before it waits.** On Debian and
  Ubuntu the question appeared only after the answer was typed, so the script
  looked hung. It now ends with `Upgrade complete: Anaphora runs <image>.`
- **A save that the licence refuses says why.** Copying, cloning or adding past
  a Free limit showed "Application error" or a message with no text. It now
  names the limit.
- **A database that is busy for a moment keeps the licence.** One failed read of
  the stored activation key at the hourly check applied Free, which signed every
  user out, and the next check applied the paid edition again, which signed them
  out a second time. The licence now stays as it was until a read works.
- **The licence end date names its time zone.** The banner, the licence emails
  and the alerts give the end of a licence in UTC, with the time: "October 14,
  2026 at 23:30 UTC". Before, the emails gave the day in the time zone of the
  server (`TZ`), so an install with `TZ` set can now see another day in them.
  The banner also stopped failing to load ("Hydration failed", React error 418)
  for a user far from UTC near midnight. The times in the Runs and API key
  tables and in a Kibana time range stay in the time zone of your browser. They
  show just after the page loads.

---

## [0.16.0] - 2026-09-24: An API for agents, OIDC, and private report links

This release carries nine database migrations (`AddReportTokenToRuns`,
`AddAiUsageAndBudgets`, `HealEmptyReportTemplates`, `LinkOrphanedRetryRuns`,
`DropStaleLogins`, `MoveBackgroundImagesToTable`, `HealBooleanRunValues`,
`KeepStoredReplacementsAsRegex`, `ClearStaleWebhookBodyFlags`).
The previous version refuses to start on the upgraded database, so a rollback
needs the database from before. Anaphora now keeps that copy itself: before it
applies a migration it writes one to `storage/backups/`. To upgrade, use the
upgrade script that comes in the new image. It tries the new version on a copy
of your database first, and it can roll back. See [Upgrading Anaphora](./getting-started/upgrading.md).

What you see after the upgrade:

- Every user is signed out once and logs in again.
- The log may say that some local users "still carry the legacy sha512
  password hash". Their passwords still work. Re-save them under Settings to
  store the new kind.
- Jobs set to keep their runs forever still keep them. To free disk space,
  set a retention on the job. The hourly clean-up then removes the older runs
  and their report files.
- An upgrade from a version older than 0.9.5 gives a job that never had a
  retention setting six months. On every install, a job made from a default
  template now gets six months too.
- The hourly clean-up also removes report folders that no run owns any more,
  for example those that "Delete ALL" left in older versions. It removes only
  folders older than one day, and it removes none while the database holds no
  run.

`HealEmptyReportTemplates` rewrites stored report templates in place and
cannot be reversed. It does two things, both described under Fixes: it gives a
template with no page one default page, and it trims a row that holds more
cells than its column count says. Two behaviour changes come with it: a job
or template write that carries no page is now refused, and a legacy JSON
import that carries one is refused in "safe" mode; pick "autofix" to have it
repaired on the way in.

Five more migrations rewrite stored data in place. None changes what a job
does:

- `DropStaleLogins` removes the user name and password that a capture kept
  after its authentication was set to "none". Nothing read them; they were
  still in the database and in every export.
- `MoveBackgroundImagesToTable` moves the report background images out of the
  storage row into a table of their own (see Fixes).
- `HealBooleanRunValues` stores 1 or 0 where a run holds `true` or `false`
  (see Fixes).
- `KeepStoredReplacementsAsRegex` marks every text replacement saved before
  this release as a regular expression, which is how it always ran. The
  "Use regex" switch now works for new replacements (see Fixes).
- `ClearStaleWebhookBodyFlags` clears the "user-defined body" flag on
  webhooks that are not a JSON POST, and copies the JSON body template of
  each job on such a webhook into its message, so the job sends what it sent.

### 🚀 New

- **A safe upgrade, in the open.** The image carries an upgrade script.
  `check` starts the new version on a copy of your database, with no network
  and with deliveries off, and tells you in plain words what it found: the
  database changes it applies, the jobs it reads, and any job it cannot read.
  `apply` shows its plan and asks before it stops Anaphora. It backs up the
  database, switches the version and checks that it answers. If the new
  version does not start, it puts the backup back. `rollback` restores a
  backup. Each docker command is printed before it runs, `--dry-run` runs
  none, and the whole session goes to a log file.
- **Anaphora backs up its database before an upgrade changes it.** The copy
  goes to the `backups` folder next to the database, encrypted with the same
  key. The log names it and says how to restore it. The three newest are kept. If the copy cannot be
  written, no migration runs and the database stays as it was.
- AI actions send the whole context correctly. Four defects are fixed. The
  first two change what a dashboard job sends, and so what it costs: read
  this before you upgrade if you use AI actions on dashboards.

  - **Tiles that share a title are no longer merged.** A dashboard tile is
    identified by the platform's own id, or, when it has none, by a hash of
    its title, so two panels both called "Error rate" got the same id. On a
    12-tile page, 12 tiles were captured and 8 reached the model; the other
    four were silently swallowed, and a template that pointed at one of them
    was pointing at an ambiguous thing. Every tile now gets its own id. The
    first tile to claim an id keeps it, so references that resolve today keep
    resolving.
  - **A dashboard unticked in an AI action's context table is left out.** The tick box stores the id of the capture action,
    while each tile carries its own; nothing matched, so unticking a dashboard
    removed nothing and all of it was sent anyway. A single snapshot always
    worked.
  - **Accessibility trees are no longer encoded twice.** Every quote and line
    break in them was escaped a second time on the way out: 11% of those
    characters on the dashboard above were escaping the model had to read and
    you had to pay for.
  - **Chrome's internal bookkeeping is no longer sent.** Every node of an
    accessibility tree carried a `loaderId` (a per-navigation nonce) and a
    `backendNodeId` (an internal handle). On the dashboard above that was 288
    copies of a 32-character nonce: 40% of the accessibility payload, about
    3,400 tokens on a single call, meaning nothing to the model.

  Net effect on that 12-tile dashboard: the request is 45% smaller than
  before while carrying twelve tiles instead of eight. A job that sends one
  snapshot shrinks slightly. Nothing you configured changed.

- AI actions can now say what they need. An action sent every earlier snapshot
  and variable, with an opt-out list; a dashboard job therefore sent twelve
  accessibility trees to answer a question about one of them. The "Context"
  section of an AI action now has two modes. "Everything so far" is what every
  action did, and still does until you switch it: every earlier row is sent
  unless you untick it, and so is anything you add to the job later. "Only
  ticked rows" sends the rows you tick and nothing else, so a row you add
  later stays out until you tick it. Switching modes moves no tick. Under the
  table, "Send the snapshots as images" sends the ticked snapshots as pictures
  to a provider whose vendor reads them (OpenAI does, DeepSeek does not, and
  the box says which), and "Answer length cap" limits the reply in tokens.
  Both are off unless you turn them on.

- AI token budgets. Every AI provider now shows what it spent in the last 24
  hours and in the last 7 days, and you can give each window a budget in
  thousands of tokens. When a budget is reached, the job that made the call is
  paused and every further AI call on that provider is refused until the window
  rolls over or you raise the budget. The two columns turn green, yellow and red
  as the budget fills, and a paused job says on the jobs list that a budget
  paused it, so you can tell it apart from one you switched off yourself. One
  button on the provider list switches the jobs that budget paused back on, and
  only those. Optionally the operator is notified over the channel that already
  carries the health alerts, when a budget is reached and, if you want it,
  earlier at a percentage you choose. Usage counts every call: scheduled runs,
  manual runs, tests, previews and the Test button on the provider form.

- The Jobs, Templates, Delivery Interfaces and AI Providers lists share one
  action bar: the create button, a search box, a Filter menu with one
  checkbox group per column and a Clear button, with the bulk actions in the
  same place once rows are selected. The funnel and magnifier icons in the
  column headers, the per-column search popovers and the trailing Clear
  column are gone. The lists paginate with a page-size chooser and a
  "1-10 of 42" total, long names and URLs are cut with a tooltip that holds
  the full text, and a search or filter change goes back to the first page.
- Anaphora explains itself to an AI agent that works in your browser (Claude
  in Chrome and the like). Every page links to `/llms.txt`, a guide to what
  a job is, how a capture is built, how a report is templated and delivered,
  and how to do all of it through a JSON API instead of the editor. The API
  lives under `/api/spaces/{space}/…` (jobs, blueprints, delivery interfaces,
  AI providers, runs), with `/api/agent/context` for "who am I and what may I
  do" and `/llms/openapi.json` for the description. It uses your signed-in
  session and the same access and edition checks as the pages.
- Sign-in through OpenID Connect can be set from the environment:
  `OIDC_ISSUER`, `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` switch it on, and
  `OIDC_INTERNAL_ISSUER` names an issuer address that is reachable from
  inside your deployment when the public one is not. Authfish, the sign-in
  service, keeps a copy of these settings in its database, the client secret
  included. Enterprise only.
- An AI provider can be set from the environment too: `AI_PROVIDER`,
  `AI_MODEL` and `AI_API_KEY`, plus `AI_ENDPOINT` for an OpenAI-compatible
  service and `AI_NAME` for the name you see. The provider follows the
  environment on every start.
- The dark theme sits on one hue: form fields, cards and the footer are
  steps of the sidebar's navy, the active menu item is a tint of the primary
  colour, and errors are a soft coral instead of a hard red.

### 🚨 Security

- **Password guessing is limited.** A user name that fails 10 times from one
  address in 15 minutes, or an address that fails 100 times, gets 429 until
  the window ends; the basic-auth API routes pass the 429 on with
  `Retry-After`. **Behind a reverse proxy, set `AF_TRUSTED_PROXIES` to the
  proxy's address**, or every browser shares the proxy's address and the
  start-up log warns. See [Failed sign-in limits](./getting-started/installation.md#failed-sign-in-limits).
- **The capture extension talks only to the Anaphora you trust.** The extension
  (1.2) answers only the addresses you trust, hands a recording only to the
  Anaphora that started it (one started from the extension popup goes to any
  trusted Anaphora), and takes only messages the page sends to itself.
  **Download the extension again from the job editor and load it once more.**
  On first use, open the extension popup on your Anaphora page and click
  "Trust this Anaphora and reload"; the options page lists the trusted
  addresses. Recordings are not masked: a replay needs the typed login.
- **`/guest/api/health` tells an anonymous caller only colours and
  counts.** Without credentials it answers 200 with `status` (the worst
  colour), `counts` per colour, and one `{ healthStatus }` entry per job and
  per interface, worst first. A monitor that checks the status code, counts
  `jobs` or reads `jobs[*].healthStatus` keeps working. **The full listing now
  needs the system role:** send `Authorization: Basic` with the credentials the
  export uses. Other credentials (a proxy gate's, for example) get the summary.
- **A basic-auth call no longer leaves a session behind.** The session of a
  call to the guest export or import route ends when the call ends.
- **The API refuses calls from other origins, sibling subdomains included.**
  It accepts a browser call only from the app's own origin:
  `Sec-Fetch-Site: same-site` is refused, and a browser that sends no
  `Sec-Fetch-Site` must send an `Origin` or `Referer` on the app's host. A
  script that sends none of these headers (curl, the documented import and
  export calls) is not affected.
- **Job login passwords reach fewer places.** The runs, reports and home
  pages, the runs API and the Debug Files zip send a job with its capture
  password redacted, and the log line of each capture action no longer carries
  it. **Container logs from before the upgrade can hold job login passwords in
  clear: delete them, or change those passwords.**
- **The log names a leftover `storage/storage.json`.** Installs from before
  the database era keep this file: a plain-text copy of the old storage,
  outside the encrypted database, that can hold job passwords in clear.
  Anaphora reads it only to fill an empty database, so while your data is in
  the database nothing reads it; but a new, empty database gets its stale
  data. Anaphora does not delete it. When the file is still there, each start
  and each import now log a warning. An import of an old export writes the
  file again. **Back the file up elsewhere if you want to keep it, then delete
  it.**
- **A password in a capture URL is refused.** A job or template write with a
  URL such as `https://user:secret@kibana.example.com` is refused, with a
  message that points to the Authentication field. A job saved before keeps
  running; its readers, its logs and its run errors show the password as
  `********`. Move the login to Authentication when you next edit it.
- **The sign-in secrets are encrypted with your database key.** A save in the
  Authfish settings encrypts the OIDC client secret, the LDAP bind password and
  the SAML decryption key with `DB_ENCRYPTION_KEY`. Secrets saved before the
  upgrade still work. After that save, two things need care. A change of the
  key (`PRAGMA rekey`) needs the secrets entered again. A rollback needs the
  database from before the upgrade, which the upgrade script restores.
- **More sign-in secrets are stored encrypted, and fewer reach the logs.** The
  LDAP client TLS key and its passphrase, a `client_secret` in the OIDC
  "extraConfig", and `privateKey` and `decryptionPvk` in the SAML
  "extraConfig" are encrypted on save. **Container logs from an install that
  ran LDAP at the trace log level can hold passwords in clear: delete them.** A
  value saved in clear before keeps working. In the Authfish settings, show a
  hidden text such as the TLS key before you edit it.
- **The image no longer carries a default HTTPS key pair.** Anaphora never
  turned on the HTTPS server of Authfish, so no install used it.
- **Only a system user sees the secrets of the settings.** Only a system user
  gets the authentication configuration, including a past version of it, and
  only a system user can list and end sessions or use the password and secret
  tools of the settings. Change the session secret and the identity-provider
  secrets after you upgrade if accounts you do not trust can sign in.
- **A stored activation key is no longer lost by chance.** A rare start could
  delete a valid stored key.
- **A report template can no longer read files of the server.** The
  `{% include %}`, `{% render %}` and `{% layout %}` tags are gone. A template
  that uses one is refused as a syntax error: by the editors, by every job and
  template write, by the JSON API and by imports. No template in Anaphora needs
  them.
- **A template or an equation can no longer stall or crash the server.** Both
  run in a separate process with its own memory (256 MB) and a wall clock: 10
  seconds for all the text blocks of a report, 5 seconds for an equation. When
  the limit is reached, only that process stops: the block shows why, and the
  equation fails its action. The job editor renders its blocks and its preview
  in a Web Worker, one at a time, each with a 6-second clock, so a slow
  template no longer freezes the browser tab. A template also has at most
  5 000 Liquid tags (each line of a `{% liquid %}` tag counts as one), a render
  returns at most 20 million characters, and so do all the text blocks of a
  report together. The separate process keeps the time zone and the language
  of the server, so report dates stay in your zone. At most two per Puppeteer
  worker (`WORKER_COUNT`) run at once; the others wait. An equation that
  arrives through the JSON API is checked in a separate process too; the job
  form checks it in the browser.
- "Add job from template" reads a template of its own space only, as the edit
  page does.
- The lists and menus of the Overview, Jobs, Runs and Reports pages, and the
  JSON reads of a member with read-only access (`GET .../jobs`,
  `.../jobs/{id}`, `.../blueprints`, `.../blueprints/{id}`), carry the
  captures without their login passwords. A writer still gets them as stored
  through the API and the editor, which need them.
- Suspend and Activate from the Jobs list write the state and nothing else.

- Report links are private. Every new run gets a secret token; the links in
  a delivered email, Slack message or webhook carry it, and the report files
  (PDF, HTML, images) open for that token or for a signed-in member of the
  run's space, and answer "not found" to anyone else. Runs made before the
  upgrade keep the links that were already sent, until they expire or are
  deleted.
- The edition limits are checked on the server, for every call and import. The
  three-actions-per-job limit of the free edition and the rule that a job
  starts with a navigation are checked on save too.
- Copying a delivery interface, an AI provider or a blueprint into another
  space needs admin access to the space it comes from, and copying a job
  needs write access there. Cloning or copying an AI provider works again.
- The delivery-interface list and the health-monitoring form no longer
  receive credentials; the pages get the names and types they show.
- The container no longer carries `sudo`. It starts as root, prepares the
  storage and report volumes, and drops to the unprivileged `pptruser`
  (uid 996) with no capabilities and no way to regain them. A container
  started with `--user` skips that step and stops with the `chown` to run
  when its volumes are not writable.
- Local passwords are stored as salted scrypt hashes, and a login attempt
  costs the same whether the account exists or not. Existing accounts keep
  working; a password is re-hashed the next time it is set. A fresh install
  gets a random session secret, and an install that saved the old
  placeholder is repaired on start.
- The two processes refuse every internal call when their shared secret is
  not set.
- The database key is never printed in a log, a key with a quote in it no
  longer breaks the connection, and an instance running on the default
  `DB_ENCRYPTION_KEY` says so at start, once.
- **Two leftover routes are removed:** a test route and the unlinked `/debug`
  page. If a webhook delivery interface points at the test route
  (`/guest/api/test/webhook`), point it at a real receiver: a webhook that
  answers "not found" now fails the delivery.
- The snooze and unsubscribe pages check a link as strictly as their actions
  do.
- A demo user entry with two fields no longer prints its password in the log.
- **A report can no longer reach your internal network.** The report renderer
  refuses loopback, private, link-local and other internal addresses, and
  fails the render when a host that looked public answers from an internal
  address. **A report that shows a logo from an intranet server needs that host
  in `REPORT_ALLOWED_HOSTS`.** Behind an HTTP proxy, the proxy must refuse
  internal addresses. See
  [Installation](./getting-started/installation.md#report-images-from-internal-hosts).
  Captures are not affected: they can still open internal dashboards.
- **The internal token of the renderer goes with the files of its own report
  only.** Reports also run no script: `/content` serves them in a sandbox.
- **A job opens http and https pages only.** A URL with another scheme is
  refused on save; a stored one fails its run.
- **Basic-auth credentials stay with their host.** The capture sends them only
  to the host of the navigation.
- **A job delivers only through a delivery interface of its own space.** A job
  that names an interface of another space is refused on save, and a stored
  one fails that delivery with a message.
- **Every page of a space checks the membership.** A member removed from a
  space loses access at once.
- **The live-update stream needs a login.** `/scheduler/events` needs a
  session, takes at most 1000 streams, and pings every 30 seconds.
- **The server decides every new id.** A copy of a delivery interface, a
  template or an AI provider gets a new id on the server, and edits and deletes
  act on the rows of their own space only. A copy of an interface you may not
  copy is refused with the reason, instead of giving the job the dummy
  interface in silence.
- **The limits of the free edition hold on the server too.** A create past a
  limit is refused, with the licence message.
- **The snooze and unsubscribe pages get the job name only.** A snooze link
  with no recipient is refused.
- **An action id must be a UUID.** Stored runs still read.
- **An upload is capped at 20 MB** and must be a PNG, JPEG, GIF, WebP or SVG
  image.
- **The database import refuses calls from other sites**, and `/llms.txt`
  no longer repeats text from its address.
- The published image is reproducible: the base image, every Debian package,
  Chromium and the build tooling are pinned to exact versions, so two builds
  of the same commit give the same image. The vulnerability scan also covers
  dependency updates that touch only the lock file, and every dependency
  update goes through the full image, browser and end-to-end gates before it
  can merge. `libpcre2` in the base image carried two high-severity
  advisories; the patched build is installed.

### 🐞 Fixes

- **Long captures keep their retries.** A capture that took more than five
  minutes lost its retry: the scheduler stopped waiting for the answer.
- **A capture that runs past its 30-minute limit is stopped.** Before, the
  queue freed its slot while the capture went on, so hung captures piled up.
  The run is stored as failed and retried.
- **A failure after the capture is a failed run.** A full disk, a delivery
  that throws or a PDF that times out used to leave no run at all; now the run
  shows the error and is retried.
- **A Kibana page that never shows Kibana fails after five minutes.** A login
  page or an error page used to produce a report of that page. A missing panel
  or a spinner that does not stop only warns, because they differ between
  Kibana versions.
- **A report that reached nobody is retried.** A report withheld on purpose,
  or delivered to some of its recipients, is not sent again.
- **Mail goes out one message at a time over one connection.** Parallel
  connections made a server that allows few of them refuse most recipients.
  After a server failure the other recipients are marked failed at once
  instead of each waiting for its own timeout, and every SMTP timeout is now
  at most one minute.
- **Retries are listed under the run that failed first.** Each attempt was
  stored as a separate run: "Attempts" never counted, and deleting the failed
  run left its retries and their files behind. The upgrade re-attaches the
  retries already stored.
- **Deleting a job removes its report files.** Before, the files stayed on
  disk for good, because the clean-up finds them through the runs.
- **Start-up names the runs it missed.** When Anaphora was down at a job's
  firing, the log says so. The job runs at its next firing, not late.
- **No false alarm about zombie processes.** Under `init: true` in compose,
  the process manager logged that "zombie reaping won't work". It did work;
  the message is gone.
- **A typo in a text block no longer takes the job editor down.** `{{ hits`
  with no closing braces, or an `{% if %}` with no `{% endif %}`, threw while
  the Compose tab drew the block. The whole job page closed and lost the
  unsaved changes of every section, and the job could not open Compose again.
  The block now shows the error in its place, and a syntax error cannot be
  saved. The text editor keeps **Ok** disabled. The message, rich message and
  JSON body editors of a delivery refuse it. A job or template write through
  the JSON API or an import is refused with the field's path. A template that
  fails only on example values (a colour filter on a captured text) can still
  be saved.
- **Quotes and comparisons work in a text block.** The text editor stores `"`,
  `'`, `<` and `>` as HTML entities, so `{{ v | default: "n/a" }}` and
  `{% if n > 5 %}` never rendered. They are decoded inside the Liquid tags
  before the template is read.
- **A report whose text block does not render is not delivered.** Before, the
  whole report was replaced by "There was an error building the report" and
  that page went to the recipients. Now the report is built with the error in
  place of the broken block and kept on the run, so you can open it and see
  where the template breaks; no recipient, bucket or webhook gets it. The Jobs
  list shows the job as **Not delivered**, job health counts the run as failed
  (so the health alert fires), and every delivery of the run names the page,
  row and column of each broken block; the job log carries the error itself.
  The delivery interfaces are not blamed: their health ignores such a run. The
  run does not count as sent, so a throttled job sends the next run with the
  fixed template. A Test withholds the same way and says so. A report that
  could not be built at all is withheld the same way, and the run fails. For a job with no delivery interface, the Runs page names the row
  "No delivery interface" instead of "Unknown delivery config".
- **A failed delivery shows on the job.** When a mail server, Slack or a
  webhook refused the report, the Runs page said "Delivery issue", but the
  Jobs list showed the job as **Success** and job health stayed green, so no
  health alert fired. The Jobs list now shows **Delivery issue**. Job health
  counts a run whose report reached nobody as failed, as it counts a failed
  capture, and a run whose report reached some interfaces or recipients but
  not all as partly delivered: one address that refuses the mail keeps the job
  yellow, not red. In `/guest/api/health`, the `state` of a recent run can now
  be `partial`. If you monitor that endpoint: the first health check after the
  upgrade rates the last five runs of each job under this rule, so it can turn
  a job yellow or red, and send the health mail once, for a failed delivery
  that is days old.
- **A renderer failure is retried.** When the server could not start the
  separate process that renders the report (out of memory, out of processes),
  the report was withheld as if a text block were wrong. The run now fails,
  and the job's retries run it again.
- **The S3 copy matches the PDF.** The HTML copy for S3 rendered the text
  blocks a second time, and could fail on a block the PDF showed; it now shows
  the blocks the run rendered. With "PDF and HTML", nothing is uploaded when
  the HTML copy cannot be built; before, the bucket got the PDF alone.
- **The S3 HTML copy shows a snapshot that was not taken.** A snapshot inside
  a condition that did not hold made the HTML uploaded to S3 the error page;
  it now shows the "Snapshot not caught" placeholder, as the PDF does.
- **A webhook that refuses the report is no longer a green delivery.** The
  webhook call ignored the answer. A rotated token, a moved URL or a receiver
  that was down was recorded as a successful delivery, of a report the webhook
  never took. A webhook that answers anything but 2xx now fails the delivery,
  and the run shows the status and the answer the webhook gave. The Test button, the health
  monitor, the licence alert and the AI budget alert read the same call, so
  they report the failure too.
- **A report with no page is no longer possible.** A template whose page list
  was empty rendered nothing and every run of the job died in the PDF step,
  with no message that named the cause. An install upgraded from the legacy
  storage carried such rows; the migration gives each one a default page,
  keeping the row's own colours and font, and a write that would create one is
  refused with a message that names the field. A template that already has no
  page can still be hidden, renamed or cloned: the page is repaired on the way
  through rather than the write being refused.
- **Grafana 12 and 13 dashboards are captured again.** The capture waited for
  every panel to draw, but Grafana draws a panel only when it comes into view,
  and it now scrolls the dashboard inside the page: the panels below the fold
  never drew, and the capture failed after a minute. Each panel is now brought
  into view in turn. A whole-dashboard snapshot held only the first screen;
  it now holds every panel. A panel that shows "No data" no longer holds the
  capture, and a dashboard that does not exist fails at once with "The Grafana
  dashboard was not found".
- **Kibana hit counts over 999 are read whole.** Kibana prints the count
  grouped by thousands ("1,470,592"), and Anaphora kept only the first group
  (here, 1). Every alert or conditional report that compared hits above 999
  compared the wrong value. The count is now read whole, in any grouping style.
- **A cron the scheduler cannot run no longer takes Anaphora down.** A
  pattern such as `0 */25 * * *` passed the form but crashed the scheduler
  at start, and the scheduler serves the login page. Such a pattern is now
  refused on save, and a job that has one shows "Never runs".
- **One job that cannot be read no longer takes the pages down.** A stored
  job row that does not parse broke the overview, the lists and the
  scheduler start. Now it is left out and named: the Jobs page shows it with
  a Delete action, and its runs are kept.
- **A snooze link only snoozes.** An empty snooze duration was stored as an
  unsubscribe. A snooze now lasts 5 minutes to 8 days, and the button stays
  off until you pick a duration. The unsubscribe link still unsubscribes.
- **The Runs page shows what a run ended as.** The Status and Report filters
  read the first attempt, so a run whose retry succeeded was listed under
  Error. They read the latest attempt now, as the row does. The Duration
  column was always empty, sorting by job name reset every filter, and the
  Attempts filter did nothing: all three work. A malformed filter or time
  range in the address no longer crashes the page, and deleting the last
  rows of the last page moves to the page before instead of "No data".
- **Lists in reports have their bullets and numbers again.** They were gone
  from every text block since the editor upgrade, in the delivered report and
  in the previews.
- **A job with a missing or broken URL says so.** It failed with an internal
  browser message. It now fails with "Found no valid URL to navigate to"
  before the navigation starts.
- **A test run that fails after the capture is recorded.** It showed only as
  a stream error, with no run to open.
- Every page with a card logged a rendering mismatch in the browser console.
  It is gone.
- The nightly database compaction (02:00) can no longer start during a
  database restore.
- **Cells you removed from a row stay removed.** Setting a row from three
  columns back to one hid the last two cells but left them in storage, and the
  report followed the hidden count. The row now holds exactly the cells you
  see, the migration trims the rows that drifted, and the editor and the
  delivered report can no longer disagree about how many cells a row has.
  Dragging a block to the side of a row no longer loses it when the row's
  stored count was wrong, and "delete cell" can no longer empty a row.
- **A colour is checked before it is used.** A colour must now be `#rrggbb`, `rgb()`,
  `rgba()`, `hsl()`, `hsla()` or a colour name; anything else is refused on
  save, and a value already stored is ignored when the report renders.
- **A refused template save says what was wrong.** Hiding, renaming, cloning
  or bulk-editing a template answered with a generic failure, and the Visible
  switch moved without saving anything. Each of those now shows the field and
  the reason.
- **A legacy JSON import in "autofix" mode repairs the whole file.** A file
  carrying both an old field shape and a template with no page needed two
  repair passes and got one, so the import was refused with the very message
  the autofix exists to remove. A refused import now also names the blueprint
  and the field instead of showing a generic error.
- **The licence-expiry alert reaches you.** The warning is sent once, and it
  was marked as sent whether or not the mail went out. A check during a
  restart, with no delivery interface, or with an S3 interface (which carries
  no message) used up the only warning there was. Now the warning counts as
  sent only after a real delivery. An address that bounces no longer stops the
  addresses after it. An alert that cannot be delivered at all gives up after
  three tries, instead of calling the mail relay at every monitor check.
- **A job that failed on schedule still retries after you press "Run now".**
  The scheduler read the newest run of any type. A manual run, started to look
  at a failed scheduled one, hid that run's pending retries. A restart or an
  edit then dropped them, and the job waited silently for its next cron slot.
- **The job monitor keeps reporting.** A stalled health check could block the
  monitor (and the licence alert with it) for the life of the process. The
  call now times out.
- **Migration timestamps stay put on a host that is not on UTC.** A datetime
  read during a migration was parsed as local time, so on a host with `TZ` set
  (for example `Europe/Luxembourg`) values shifted by the offset on the way
  through. Note for installs upgraded before this release: the `ai_provider`
  table's `created_at` and `updated_at` may hold values shifted that way. No
  feature reads those two columns and there is no backfill: a shifted value
  cannot be told apart from a correct one.
- Cloning selected templates clones those templates only. Before, every
  built-in template came along as a copy, and a copy of an edited built-in
  took the built-in's place in the list. Stray "(copy)" templates from an
  earlier clone stay in the list; select and delete them.
- A bulk action the licence refuses (a clone or a copy over the free cap)
  says so in a message and keeps the selection; before, nothing happened on
  screen. A bulk clone or delete on Jobs and Templates keeps the search, the
  filters and the sort order, as it does on the other lists.
- A second delivery interface with the same name becomes "Name (1)"; before,
  the renaming never fired and duplicates were kept. Editing a built-in
  blueprint no longer renames it to "Name (1)" on every save, and a copy
  into another space keeps its name.
- A rounded Kibana time range (`now-7d/d`) reaches the capture unchanged;
  the rounding was dropped.
- A snooze for a whole delivery interface shows on the page, is not offered
  twice, and can be revoked. Revoking one always failed with "Cannot snooze
  an unsubscribed recipient".
- A failed Enter step reports its real cause. The error handler threw on its
  own and hid it.
- The AI action reads the links of the captured page as links. Each one was
  a copy of the whole page with an address attached.
- A password with a colon in it reaches the authentication layer whole.
- Every capture step left a 60-second timer running after it finished, so a
  job with many steps kept the process busy long after the run.
- A scheduler request whose handler failed hung with no answer; it answers
  500 now. The browser extension's wait for a page to settle could wait
  forever on a page that never went quiet.
- The disabled slider handle in the dark theme painted black.
- A missing email header printed "undefined" instead of nothing.
- The AI provider set by the environment repairs a broken row instead of
  stopping at it.
- Mail sent through Mailgun now carries the sender as `Name <address>`,
  the form Mailgun documents; it went out as `Name address` before.
- **No write is lost any more.** Two database writes that overlapped could
  run in one transaction, and a rollback of one took the other with it while
  both reported success. Every write now waits its turn.
- **A calculate that gives true or false no longer breaks the Runs page.**
  Such a run could not be read back, so the runs, reports, overview and jobs
  pages of its space failed until the run was removed by hand. The value is
  stored as 1 or 0, the migration repairs the runs already stored, and a run
  is checked before it is stored.
- **A text replacement with "Use regex" off replaces the text as typed.**
  Every search ran as a regular expression, so `.` matched any character and
  `(net)` kept its brackets. Replacements saved before the upgrade keep
  working as they did (see the migrations above).
- **Capture fixes.** An `if` on a variable with no value is false, not a
  compare with an empty text. A cloned `if` block gets new ids, so its
  snapshots no longer share one image. An Enter step can be followed by a
  navigation. A ROR or Grafana path that contains "login" (a space called
  `login-audit`, a dashboard called `login-attempts`) no longer fails every
  run. A scroll that runs out of time goes on instead of failing. One dialog
  handler per page, not one per navigation. A Grafana `redirectTo` with `%`
  in it is decoded once.
- **Delivery fixes.** Two S3 uploads at 08:00 and 20:00 no longer write one
  object: the key uses a 24-hour clock. A form-encoded webhook message is
  encoded once. **A receiver that decoded it twice to work around the old
  bug now gets the plain value.** A webhook message keeps `$&` and `$1` as
  written. Your own `Content-Type` header wins over Anaphora's in any letter
  case. PDF attachment names no longer contain colons, which Windows
  refuses. Rich-text mails keep the editor's alignment, fonts and paragraph
  spacing.
- **Operator alerts never go to a webhook with a custom JSON body.** The
  health report, licence alert and AI budget alert sent plain text to such a
  webhook; they now refuse it with a warning, as the picker does.
- **Background images no longer slow down Anaphora.** Every read of the
  settings parsed every uploaded image: about 220 ms per read after ten
  uploads. The images now live in a table of their own.
- **A job copied to another space starts at once**, not after a restart.
  Copies and jobs made from a template get their own delivery ids, so a
  snooze or an unsubscribe on the original no longer silences the copy.
- **Snooze and unsubscribe links survive a `PUBLIC_URL` change.** Links
  already in mailboxes keep working while `PUBLIC_URL` stays the same.
- **The scheduler keeps running.** A restore longer than five minutes no
  longer answers "Import failed" halfway. A scheduled task that fails no
  longer stops the scheduler. A job deleted during its run is logged, not
  retried.
- **Two imports at once are refused.** A second import while one runs
  answers 409; before, the two shared a rollback file and the live database
  could be lost. An import that runs past one hour answers 504 and the log
  says when the restore ends.
- A space whose name has a dash or a capital letter keeps the page when you
  switch spaces.
- A deleted delivery interface no longer crashes the Deliver tab, and one
  that a template still uses cannot be deleted.
- A run whose author name holds a backslash (`DOMAIN\alice`) no longer
  crashes the Runs page or the Deliver tab.
- Server actions work behind a proxy that rewrites the `Host` header.
- The SAML and OIDC settings pages, and the Calculate editor, no longer
  crash in the light theme.
- The capture extension loads 0.2 MB into a page instead of 1.1 MB: its
  interface loads only in the recording window.
- The demo seed's alert throttle is 3 hours, not 3 milliseconds.

### 🧐 Dependencies

- The libraries behind the AI actions (OpenAI client 7), Mailgun (14), SMTP
  mail (Nodemailer 10) and the cron descriptions (cronstrue 3) moved to
  their current majors. Each was read against how Anaphora calls it, and each
  has a test that runs the real library: the AI client against an
  OpenAI-compatible server, SMTP against a real mailbox, and Mailgun's
  attachment bytes read back off the wire. Nothing changes in what you see or
  configure.
- The database layer runs on TypeORM 1 and on SQLite 3.53 with SQLite3
  Multiple Ciphers 2.4. Existing databases open unchanged and no schema
  migration runs for this. The SQLite engine now arrives prebuilt for every
  supported platform, so an install compiles nothing.
- The authentication layer (Authfish 1.0.163) moves with it: the same
  TypeORM and SQLite driver, the same Node 24, the YAML library's next
  major, and a stricter command line for the activation-key tool, where an
  extra argument is an error instead of being ignored.
- Two majors were declined on purpose: `iframe-resizer` 5 moved from MIT
  to GPL-3.0, and zod 4 is a migration of the schema module, tracked
  separately.

### 🧐 Platform

- The runtime moves from Node 22 to Node 24 LTS, the current long-term
  support line, maintained until April 2028. No configuration change on
  your side.
- The runtime image is a fifth smaller: about 210 MB less to pull.

### 🧐 Quality

- The capture engine, the scheduler's run lifecycle, report delivery and the
  browser connectors are under test. The suite grew from about 880 to more
  than 2300 tests, and the scheduler suites pass in every time zone.
- Dead files, dead exports and import cycles fail the build; every workspace
  is linted with the same rules, which found and fixed twelve unhandled
  failures.

---

## [0.15.0] - 2026-09-08: Dark mode

### 🚀 New

- A dark theme, in the note of Solarized Dark and tinted to match the navy
  sidebar. Choose Light, Dark or System under Theme, at the bottom of the
  sidebar; System follows your operating system and switches with it. The
  choice is stored per browser, in a cookie, once you make it.
- Reports stay on white paper in both themes: the template page, the text
  editor and the preview show what your recipients will read.
- The login page and the Authentication panel under Settings > System follow
  the same theme and the same palette as the rest of the app.
- A demo dataset for a fresh instance: with `SEED_DEMO=1` an empty database
  fills with jobs, runs, delivery interfaces and settings on start, and
  `DEMO_USERS` adds local users next to the admin. Meant for preview
  deployments; a database that holds a job is left alone.

### 🐞 Fixes

- Saving a form could answer "Error occurred while trying to proxy" with a 500. The auth layer forwarded a non-JSON request body as an empty
  placeholder object instead of the real body, and the app rejected it. It
  now forwards non-JSON bodies unchanged.
- Delete ALL on the runs page is disabled while the list is empty; it
  answered an error before.
- The footer background one step lighter than the page now applies; it was
  written in a place the page's own styles overrode.

---

## [0.14.0] - 2026-09-05: Provider keys and equation cost

### 🚨 Security

- Testing an AI provider checks your access. The connection test and the
  model list check your access to the space that owns the stored provider, and
  answer an identifier you may not read the same way as one that does not
  exist.
- Sending a test message through a delivery interface requires admin access
  to the space.

### 🐞 Fixes

- Reading a job no longer runs its equations. The previous release moved one of
  the two checks that do this; a second one remained, because working out
  whether a step returns a number or text meant running the equation. The
  scheduler reads every job when it starts, so one saved equation could hold the
  server for half a minute on every read of that job. Equations now run when you
  save a job, and when a run reaches the step.
- The limit on equation size now also covers the operations whose cost grows
  faster than their result: matrix multiplication, matrix powers, determinants
  and inverses. An equation whose every value was inside the size limit could
  still occupy the server for tens of seconds.

### 🧐 Quality

- Publishing a release image retries a failed upload inside a time budget that
  fits, so the third attempt can actually run.

---

## [0.13.0] - 2026-09-04: Browser-callable data access

### 🚨 Security

- Every browser-callable read and write of jobs, runs and AI providers checks
  your access to the space first.

### 🐞 Fixes

- A saved equation can no longer stop the scheduler from starting. Reading a job
  ran its equations, so one job whose equation the new limits no longer accept
  ended the process, and with it every schedule in the install. Equations are
  checked when you save a job, not when the server reads one.
- Free-edition limits now apply to installs whose activation key spells the
  edition in capitals, which is what the key issuer produces. Those installs ran
  without the free limits until now. If you hold more than two jobs or two
  delivery interfaces on a free key, the interface asks you to upgrade before
  you add another, and an existing job with more than three capture actions
  cannot be saved again until you upgrade.

### 🧐 Quality

- The equation worker and the space checks are now proven inside the container
  image that customers run, not only in unit tests. The arm64 image is started
  and checked before it is published.

---

## [0.12.0] - 2026-09-04: Access control

### 🚨 Security

- Every action on jobs, blueprints, delivery interfaces and AI providers checks
  your access to the space it names, and so does the start of a run.
- The runs page and the job editor no longer send delivery interface
  credentials to the browser. Names and types are all the page needs.
- Exporting and importing the database, and changing application settings,
  require the System role.
- Report file paths reject a user name or id that could point outside the
  reports folder.
- Equations in a `calculate` step run with a time and memory limit, cannot
  reach the functions that load code, and cannot allocate matrices of more
  than a million cells. An equation can no longer stall or exhaust the
  server, at run time or while a saved job is read back.
- Replaced the `query-string` package with `qs`, which clears the
  `decode-uri-component` advisory.
- `uuid` 11 and `qs` 6.16 close the two remaining runtime dependency
  alerts; a stale lockfile that carried twelve more alerts is gone. Weekly
  automated dependency updates now open pull requests instead of alerts.

### 🧐 Platform

- The runtime moves from Node 20, which reached end of life in April 2026,
  to Node 22 LTS. No configuration change on your side.
- Preview builds now carry version numbers above the last release, so
  `preview-latest` is never older than `latest`.

### 🐞 Fixes

- PDF attachment names use a 24-hour clock. Two runs twelve hours apart no
  longer share a file name.
- The equation editor now reports errors on `-`, `/`, `<`, `>`, `%`, `==`
  and `!=`; before, an equation such as `title - 2` saved without a warning
  and failed at run time.
- Typing an assignment (`hits = "x"`) into the equation editor no longer
  breaks validation of the equations you type after it.

### 🧐 Quality

- The automated test suite grew to more than four hundred tests. They
  guard the run pipeline, report delivery, report file layout, equation
  validation, and every access check listed above. A coverage gate fails a
  build that lowers test coverage.

---

## [0.11.0] - 2026-09-03: Security and reliability

### 🚨 Security

- Cleared every critical and high dependency vulnerability, in the app
  and in the developer tooling. `npm audit` now reports zero high or
  critical advisories.
- Untrusted HTML in job variables can no longer run on the app origin.
  Report previews render captured content in isolation.

### 🧐 Reliability and performance

- The health endpoint answers in milliseconds. It took ~8 seconds on
  installations with a large run history.
- The hourly clean-up no longer loads the whole run history into memory.
- The database closes cleanly on container shutdown, so an unlucky restart
  can no longer corrupt state.
- Headless-browser zombie processes are reaped. Long-running containers
  stay healthy instead of slowly filling the process table.
- Deleted runs now reclaim their report files from disk, and old runs are
  removed by a default retention policy.

### 🧐 Platform

- Upgraded to Next.js 16 and React 19.
- A large new automated test suite now guards report rendering, the
  customer upgrade path, exports, health monitoring, and the
  unsubscribe/resubscribe flow on every change.

---

## [0.10.0] - 2026-03-04

### 🚀 Enhancement: Create delivery interfaces directly from job configuration

<details>  
<summary>Enables creating delivery interfaces inside job configuration without navigation</summary>

When setting up a job's delivery configuration, you can now create new delivery interfaces directly within the job
configuration flow. You no longer need to go to the separate Delivery Interfaces page during setup.

</details>  

### 🚀 Feature: License expiration warning

<details>  
<summary>Display warning when license is close to expiration and send notification</summary>  

When the Anaphora license is nearing its expiration date, a warning message is now displayed in the Anaphora Web UI.

If health alerts are configured, a notification will also be sent to the defined channel. This enables administrators to
renew the license in time and prevent a service interruption.

</details>  

### 🐞 Fix: Kibana Discover hits variable could not be used in reports

<details>  
<summary>Fixed issue where Kibana Discover hits variable was not available in report composition</summary>  

The Kibana Discover hits variable, which returns the number of results from a Discover query, was not available during
report composition. This issue is fixed. You can now use the variable to include hit counts dynamically
in reports.

</details>  

### 🚨 Security fix: Removal of YAML import/export for system settings

<details>  
<summary>Removed YAML import/export of system settings to prevent corrupted data</summary>  

The YAML import/export functionality for system settings is removed. This capability is no longer required because of
the new Import/Export feature available under `/settings/data`.

The updated approach supports exporting and importing all relevant data at once (including settings, jobs, delivery
interfaces, and more). It also handles version changes correctly. This prevents data corruption and makes sure that exports
created in older versions stay compatible with newer versions of Anaphora.

</details>

### 🧐 Enhancement: Storage optimization

<details>
<summary>Optimized database to reduce storage usage</summary>

We optimized storage in the Anaphora database. This reduces disk usage for large datasets.

- Deletions will now free up space more effectively
- Removal of unnecessary internal data will immediately reduce storage usage

</details>

### 🧐 Enhancement: Performance improvements

<details>
<summary>Optimized loading and saving times for Anaphora instances with large numbers of runs</summary>

We improved the Anaphora database to handle large datasets more efficiently. This results in faster loading and saving
times.

</details>

---

## [0.9.0] - 2026-01-15

### 🚀 New feature: Grafana connector

<details>
<summary>Capture and report on Grafana dashboards</summary>

The new Grafana connector lets Anaphora capture Grafana dashboards out of the box. It supports:

- Configurable authentication using the Grafana credentials
- Capture entire dashboards with automatic waiting for panels to load
- Capture individual panels for granular reporting

</details>
