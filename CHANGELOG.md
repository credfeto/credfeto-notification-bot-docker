# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
Please ADD ALL Changes to the UNRELEASED SECTION and not a specific release
-->

## [Unreleased]
### Security
- Ingress nftables table: only the reverse proxies reach ports 3000, 8081 and 8091; 8080 unpublished
### Added
- Added .ai-instructions and ai/local/index.md from cs-template standard
- Added the workflow-mcp service over HTTPS on host port 8091 (ghcr.io/credfeto/workflow-mcp:latest)
- update makes a self-signed TLS cert for workflow-mcp and opens port 8091 to private networks only
- workflow-mcp runs with a read-only root filesystem, all capabilities dropped and no-new-privileges
### Fixed
- reset starts the containers and waits for them, instead of leaving them down until the timer
- update prunes dangling docker images after a pull changes them, so old images no longer fill /
- install fills in the checkout path in credfeto-notification-bot.service so the timer works anywhere
- update checks the checkout is root-owned before pulling, instead of failing git's ownership check
- Removed NoNewPrivileges=yes from the service; it stopped rootless podman starting containers on boot
- Removed PrivateTmp=yes from the service; a torn-down private /tmp broke rootless podman image pulls
- Corrected the invalid :r mount mode to :ro on both appsettings-local.json mounts
- Renamed the tracked notifications folder to notification to match the compose and script paths
- github-api-proxy always publishes host port 3000, matching the port update opens in the firewall
- install and update replace empty dirs Docker created for missing bind-mounted config or TLS files
### Changed
- The stack runs only watchtower and notification-bot; watchtower is scoped to this stack (#45)
- All containers use `restart: always` instead of `unless-stopped`, so they come back after a reboot
- Watchtower uses a configurable WATCHTOWER_SCHEDULE cron (default every minute) and cleans old images
- Replaced Watchtower with notification-bot-update.timer, an hourly ./update at UPDATE_MINUTE (#48)
### Deprecated
### Removed
- dispatcher-bot, workflow-mcp and github-api-proxy moved to their own repositories (#45)
- The ingress firewall; update removes the old table and its unit from the host (#45)
- cleanup-podman-migration (#45)
### Deployment Changes
- Migrated deployment from root-run docker compose + watchtower to rootless podman via systemd
- Reverted deployment from rootless podman to root-run docker compose + watchtower (podman unreliable)
- Mounted the dispatcher-data volume on dispatcher-bot so its JSON snapshot survives recreation

<!--
Releases that have at least been deployed to staging, BUT NOT necessarily released to live.  Changes should be moved from [Unreleased] into here as they are merged into the appropriate release branch
-->

## [0.0.0] - Project created