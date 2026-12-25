# credfeto-notification-bot-docker

Docker compose for the notification bot, with a `watchtower` that keeps it on its `latest` image.

| Service            | Image                                       |
|--------------------|---------------------------------------------|
| `watchtower`       | `nickfedor/watchtower:latest`               |
| `notification-bot` | `ghcr.io/credfeto/notification-bot:latest`  |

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

## Watchtower

`watchtower` only updates the containers labelled with its scope, `notification-bot`, so it can
share a host with the other stacks, which run their own `watchtower`. `WATCHTOWER_SCHEDULE` in
`.env` is a 6-field cron expression (seconds first); it defaults to `0 * * * * *` (every minute).

## Update flow

Run the `update` script to pull the repo and redeploy containers.

- When the pull brings a new commit, `update` re-runs itself, so new steps apply on the same run.
- `update` removes the ingress firewall this stack used to load (`notify-ingress-firewall.service`
  and `/etc/credfeto-notification-bot`) if it is still installed. The firewalld rules that opened
  ports `3000` and `8091` to private networks are left alone, because `credfeto-git-services-docker`
  adds the same rules when it runs on this host.
- `docker compose up -d` does not remove containers for services that are no longer in
  `docker-compose.yml`. Stop and remove `dispatcher-bot`, `workflow-mcp` and `github-api-proxy`
  from this checkout as part of moving them (see their repositories' READMEs).
