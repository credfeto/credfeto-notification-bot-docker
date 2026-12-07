# credfeto-notification-bot-docker

Docker compose for notification bot.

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

### One-time migration cleanup

If this host previously ran the rootless-podman deployment (see
`docs/README.md`), run `./cleanup-podman-migration --yes` once before
`./install` to remove the `notification-bot` system user, the podman-era
systemd units, and the extra firewall rules it opened.

## Required local files

- `notification/appsettings-local.json`
- `dispatcher/appsettings-local.json`
- `workflow-mcp/appsettings-local.json`
- `proxy/credentials.json` (copy from `proxy/credentials.example.json`)

## Host firewall (ingress)

`install` and `update` (after `docker compose up`) run `firewall/configure` as
root. It loads an nftables table, `inet notify_ingress`, through
`notify-ingress-firewall.service`, which starts before Docker so there is no
unfiltered window after a reboot. firewalld cannot filter Docker-published
ports (Docker DNATs them and firewalld accepts DNATed traffic before its own
rules), so the table hooks the forward path ahead of both and matches the
original (published) destination port.

Only the reverse proxies (`192.168.140.250`, `192.168.140.251` and
`2a02:8010:61d5:140::250`, `::251`) may open new connections to the published
ports `3000` (github-api-proxy), `8081` (dispatcher-bot) and `8091`
(workflow-mcp). Port `8080` is no longer published.

`NOTIFY_FIREWALL_ENFORCE` in `.env` picks the verdict for anything else:

- `false` (default): observation mode. Unmatched connections are allowed and
  logged with the prefix `notify-ingress-unmatched:`
  (`journalctl -k --grep notify-ingress-unmatched`).
- `true`: unmatched connections are dropped.

Run in observation mode first, check the log for legitimate callers (for
example a proxy connecting from a SLAAC or privacy IPv6 address rather than
`::250`/`::251`), then set `NOTIFY_FIREWALL_ENFORCE=true` and run `./update`.
`nft list table inet notify_ingress` shows the live rules.

## Update flow

Run the `update` script to pull the repo and redeploy containers.

During `update`:

- `certs/dispatcher.pfx` is created automatically if it does not exist.
- If `certs/dispatcher.pfx` exists as an empty directory, `update` removes it
  and recreates the file.
- If `certs/dispatcher.pfx` exists as a non-empty directory, `update` fails
  with an explicit error.
- The certificate is self-signed and generated with `openssl`.
- The compose mount for `dispatcher-bot` maps:
  - `./certs/dispatcher.pfx:/usr/src/app/server.pfx:ro`
- `certs/workflow-mcp.pfx` is created automatically in the same way, with the
  same empty/non-empty directory handling. `update` then sets its owner to
  `1654:1654`, the non-root `app` user the `workflow-mcp` image runs as, so the
  container can read it while it stays mode `600`.
- `workflow-mcp/appsettings-local.json` also has its owner set to `1654:1654`
  on every run, so the container can read it. Its mode is left unchanged
  because it may hold secrets.
- The compose mount for `workflow-mcp` maps:
  - `./certs/workflow-mcp.pfx:/usr/src/app/server.pfx:ro`
- `workflow-mcp` serves HTTPS on host port `8091`, mapped to container port
  `8081`. `update` opens TCP port `8091` in the firewall for private networks
  only; the ingress table above then limits it to the reverse proxies.
- When the pull brings a new commit, `update` re-runs itself, so new steps
  apply on the same run.

If you want to regenerate a certificate, delete `certs/dispatcher.pfx` or
`certs/workflow-mcp.pfx` and run `./update` again. `update` does not recreate a
container whose configuration is unchanged, and a running container's file
bind mount keeps pointing at the old certificate, so recreate the affected
container afterwards:

```bash
sudo docker compose up -d --force-recreate dispatcher-bot
sudo docker compose up -d --force-recreate workflow-mcp
```

Run only the line for the certificate you regenerated.
