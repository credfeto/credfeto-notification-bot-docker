# credfeto-notification-bot-docker

Docker compose for the notification bot. `notification-bot-update.timer` keeps it on its `latest`
image (see [Scheduled updates](#scheduled-updates)).

| Service            | Image                                      |
|--------------------|--------------------------------------------|
| `notification-bot` | `ghcr.io/credfeto/notification-bot:latest` |

No ports are published.

The services this stack used to run as well have moved to their own repositories:

- `dispatcher-bot`: [credfeto-dispatcher-docker](https://github.com/credfeto/credfeto-dispatcher-docker)
- `workflow-mcp` and `github-api-proxy`:
  [credfeto-git-services-docker](https://github.com/credfeto/credfeto-git-services-docker)

## Documentation

- Additional notes live in `docs/`.

## Operations

Use these scripts from the repository root:

```bash
./install
./update
./reset
```

`reset` stops and removes the containers, prunes Docker, runs `install`, then
starts the stack again (`docker compose up -d --wait`) and prints the container
state. It exits non-zero if any service fails to start.

## Required local files

- `notification/appsettings-local.json`
- `.env` (copy from `env.example`)

## Scheduled updates

`update` installs and enables `notification-bot-update.timer`, which runs `update` as root through
`notification-bot-update.service` once an hour, at a fixed minute with no random delay. Nothing
else updates the containers. It replaces the old `credfeto-notification-bot.timer`, which ran
`update` every 5 minutes; `install` removes that timer.

Each run:

1. Pulls the checkout (`git pull --ff-only`) and, when that brought new commits, re-runs the new
   `update` once.
2. When run by hand, or when the pull brought new commits, runs `install`.
3. Pulls the images (`docker compose pull`) and runs `docker compose up -d --remove-orphans`,
   which recreates only the containers whose image or config changed, then removes dangling
   images (`docker image prune -f`). A run with nothing new recreates nothing.
4. Exits non-zero on any failure, so a failed run shows in `systemctl --failed`.

A manual `update` and the timer both hold `/run/notification-bot-update.lock`, so they never
overlap: a manual run while the timer's run is active stops with an error, and a timer run while a
manual one is active is skipped. As root, `update` runs git as the checkout's owner, so the
scheduled pull leaves no root-owned files in the checkout.

| Variable        | Required | Default                              | Description                                                                     |
|-----------------|----------|--------------------------------------|---------------------------------------------------------------------------------|
| `UPDATE_MINUTE` | No       | minute of `WATCHTOWER_SCHEDULE`, `0` | Minute past each hour (`0`-`59`) at which `notification-bot-update.timer` runs. |

When `UPDATE_MINUTE` is unset, the minute comes from the minute field of an old
`WATCHTOWER_SCHEDULE` still in `.env` (`0 17 * * * *` or `17 * * * *` gives minute `17`), so a host
keeps its old Watchtower slot without an `.env` edit; with neither set, the timer runs on the hour.
A schedule whose minute is not a single number (such as the old default `0 * * * * *`, every
minute) stops `update` before it changes anything: set `UPDATE_MINUTE` instead. After changing
`UPDATE_MINUTE`, run `./update` to apply it.

To update by hand and check the timer:

```bash
./update
systemctl list-timers notification-bot-update.timer
journalctl -u notification-bot-update.service --since -1d
```

## Update flow

Run the `update` script to pull the repo and redeploy containers (the timer runs it hourly).

- When the pull brings a new commit, `update` re-runs itself, so new steps apply on the same run.
- `update` removes the ingress firewall this stack used to load (`notify-ingress-firewall.service`
  and `/etc/credfeto-notification-bot`) if it is still installed. The firewalld rules that opened
  ports `3000` and `8091` to private networks are left alone, because `credfeto-git-services-docker`
  adds the same rules when it runs on this host.
- `docker compose up -d` does not remove containers for services that are no longer in
  `docker-compose.yml`. Stop and remove `dispatcher-bot`, `workflow-mcp` and `github-api-proxy`
  from this checkout as part of moving them (see their repositories' READMEs).
