---
sidebar_position: 3
description: Upgrade Anaphora 0.9 to 0.15 to the current version when nginx runs in front of it - one step, the nginx settings that you must set, and how to go back.
keywords: [ Anaphora upgrade, 0.9, nginx, reverse proxy, X-Forwarded-Proto, rollback, Docker Compose ]
---

# Upgrade from 0.9 to 0.15 behind nginx

This page is for an install of Anaphora 0.9 to 0.15 that runs with Docker Compose and has nginx in front of it. A test
upgrade from 0.9.3 to a current version needed one step: no intermediate version. The database, the users, the jobs, the
schedules and the old runs with their reports came through. Read [Upgrading](./upgrading.md) for the script itself.

The upgrade script does not read your nginx file. The nginx settings below are the part that you must do yourself.

## Before you upgrade

1. **Back up all database files.** Copy every file named `authfish.sqlite*` from `storage/`, not only `authfish.sqlite`.
   On 0.9.3 the main file can be about 4 KB, and the data sits in `authfish.sqlite-wal`. See
   [Move the files](../administration/backup.md#move-the-files).
2. **Check the expiry date of your activation key.** See [the key needs an expiry date](#the-key-needs-an-expiry-date).
1. **Put the key in `.env`.** Set `ACTIVATION_KEY` in `.env`. A key file that you mounted in the container in an
   old version, for example `./ACTIVATION_KEY.txt` on `/usr/src/app/node_modules/@beshu-tech/ACTIVATION_KEY.txt`, is
   not read by current versions. Anaphora then starts without error, but on the Free edition.
1. **Change your `docker-compose.yaml`.** Set `image: beshultd/anaphora:${ANAPHORA_TAG}` and put
   `ANAPHORA_TAG` in `.env` (see [Requirements](./upgrading.md#requirements)). Remove the line `version:` (Compose
   prints a warning for it). Remove a `3001:3001` mapping: from 0.19.0 nothing outside the container can reach port 3001.
1. **Aim nginx at port 3000.** Port 3000 is the one that serves the sign-in and the pages. See
   [Port 3001 is closed to other hosts](./installation.md#port-3001-is-closed-to-other-hosts).
1. **Set `AF_TRUSTED_PROXIES`** to the address of nginx, or the range of your Compose network. Without it, one
   user who types a wrong password 10 times locks that user name for everyone. See
   [Failed sign-in limits](./installation.md#failed-sign-in-limits).
1. **Change the nginx file** as in the next section. Do not reload nginx yet.

## The nginx file

This file is for nginx in a container on the same Docker network as Anaphora. The service of Anaphora is named
`anaphora`. Change the host name, the certificate files and the service name to yours.

```nginx
# Docker's DNS. With a variable in proxy_pass, nginx looks the name up again every 10 seconds.
resolver 127.0.0.11 valid=10s;

server {
    listen 80;
    server_name anaphora.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name anaphora.example.com;

    ssl_certificate     /etc/nginx/cert/anaphora.crt;
    ssl_certificate_key /etc/nginx/cert/anaphora.key;

    location / {
        set $anaphora_upstream http://anaphora:3000;
        proxy_pass $anaphora_upstream;

        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
        proxy_buffering off;
        proxy_read_timeout 3600s;
    }
}
```

What each setting does:

- **`X-Forwarded-Proto`.** It is required when nginx ends TLS. Without it, a local login seems to work, and the log of
  Anaphora says that the login is OK. Then the browser goes back to the login page, and no message shows. Keep the line.
- **`resolver` and the variable in `proxy_pass`.** nginx that has a fixed name in `proxy_pass` looks the name up once, at
  start, and keeps the address. The upgrade starts a new container for Anaphora. If the new container gets another
  address, nginx still sends to the old address and answers `502 Bad Gateway` until you restart it. With the
  `resolver` line and a variable, nginx follows the new container. `127.0.0.11` is the DNS of Docker on a Docker network.
- **`proxy_buffering off` and `proxy_http_version 1.1`.** Without them nginx holds the answer back. The page of **Run
  now** and the live event stream then show nothing until the run ends. The long `proxy_read_timeout` keeps the event
  stream open.

nginx reads the file at start. A file that you mount as one file (not as a folder) can stay old in the container after
an editor replaces it. Recreate the container to make sure that it reads the new file.

## Upgrade

1. Get the script from the new version, and test the upgrade: see [Get the script](./upgrading.md#get-the-script) and
   [Upgrade step by step](./upgrading.md#upgrade-step-by-step). Run `check`, then `apply <version> --dry-run`.
2. Run `bash anaphora-upgrade.sh apply <version>`. A small database takes seconds.
3. Recreate nginx so that it reads the new file:

   ```bash
   docker compose up -d --force-recreate <nginx service>
   ```

4. Test. Sign in with a local user and with a directory user (LDAP). Open **Runs** and an old report. Press **Run now**.
   Read the first lines of the log: `docker compose logs anaphora`.
   If the log says that the activation key was rejected, or that Anaphora defaults to Free, see
   [the key needs an expiry date](#the-key-needs-an-expiry-date).

The log of the first start has warnings that are normal for an old install: Anaphora replaced the placeholder session
secret (everyone signs in again), some users have the old password hash, and SAML and OIDC stay off because they hold
sample values.

## Roll back

Use the script. It puts back the database from before the upgrade:

```bash
bash anaphora-upgrade.sh rollback ./anaphora-backups/<date> --yes
```

**Never go back by changing the image tag only.** Version 0.9.3 starts on the upgraded database and looks healthy. It
shows none of your jobs, the Runs page fails with an error, and what it writes can damage the new database. See
[Why a script?](./upgrading.md).

## The key needs an expiry date

A new version of Anaphora accepts an activation key only when the key has an expiry date. With a key that has none,
Anaphora starts, but on the Free edition. Directory users (LDAP) cannot sign in, and every local user gets the System
role. The upgrade script does not warn you.

Before you upgrade, print the expiry date of the key in `.env`:

```bash
python3 -c 'import sys,json,base64,datetime
p=sys.argv[1].split(".")[1]
e=json.loads(base64.urlsafe_b64decode(p+"="*(-len(p)%4))).get("exp")
print(datetime.datetime.fromtimestamp(e,datetime.timezone.utc).date() if e else "no expiry date")' \
  "$(grep '^ACTIVATION_KEY=' .env | cut -d= -f2-)"
```

The command prints a date, or `no expiry date`. In the second case, ask ReadonlyREST for a new key, and set it in
`ACTIVATION_KEY` in `.env`, before you upgrade. To fix an install that already runs on Free, set the new key in
`ACTIVATION_KEY` and restart.
