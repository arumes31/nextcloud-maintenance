<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <img src=".github/assets/banner-light.svg" width="100%" alt="Nextcloud Maintenance: Schedule maintenance for an existing Nextcloud container.">
  </picture>
</p>

<p align="center"><strong>Schedule maintenance for an existing Nextcloud container.</strong></p>

# Nextcloud Maintenance

This repository contains a Python script designed to automate essential maintenance tasks for your Nextcloud instance running in a Docker container. It uses the Docker SDK for Python to connect to your Nextcloud container and execute `occ` commands periodically, ensuring your instance stays updated and healthy.

## Features

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/features-dark.svg">
  <img src=".github/assets/features-light.svg" width="100%" alt="Docker API, Structured status, Upgrade checks, App updates, Stale-mode guard, Heartbeat">
</picture>


-   **Stale Maintenance Mode Handling:** Disables maintenance mode only after it has been observed continuously for `MAINTENANCE_STALE_MINUTES` (default 60), so a deliberate maintenance window (backup, migration) is not interrupted. While maintenance mode is on, the cycle is skipped. Can be turned off entirely with `AUTO_DISABLE_MAINTENANCE=false`.
-   **Core Upgrade Detection & Execution:** Reads the structured `needsDbUpgrade` field from `occ status --output=json` (stdout only) and runs `occ upgrade` when the installed code needs its database upgrade, e.g. after the Nextcloud image was updated. Free-text output is not used for this decision, and an unparseable status fails the cycle. An optional pre-upgrade hook (for example a backup) must succeed first. Can be turned off with `AUTO_UPGRADE=false`.
-   **Application Updates:** Automatically updates all installed Nextcloud applications using `occ app:update --all`. Can be turned off with `AUTO_APP_UPDATE=false`.
-   **Containerized Operation:** Provided with a `Dockerfile` for easy deployment as a standalone Docker container.
-   **Configurable Interval:** Runs maintenance cycles at a user-defined interval.
-   **Health and Shutdown Support:** Publishes a heartbeat health check and handles `SIGTERM` without waiting for the full maintenance interval.
-   **Least-Privilege Runtime:** Runs as UID/GID `10001` with no Docker CLI in the image.

## How It Works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/how-it-works-dark.svg">
  <img src=".github/assets/how-it-works-light.svg" width="100%" alt="Read Nextcloud status; Apply enabled tasks; Record the result">
</picture>


The script operates by:
1.  Connecting to the Docker daemon to identify the specified Nextcloud container.
2.  Periodically executing `php /var/www/html/occ <command>` within the Nextcloud container as the `www-data` user.
3.  Logging all actions and outputs to the console.

## Installation and Setup

### Prerequisites

-   Docker installed and running on your host system.
-   An existing Nextcloud Docker container.
-   To run this bot, provide a Docker API broker that restricts the target container and authorized commands. If such a broker is not available, prefer the socket-free job below.

### Recommended: run maintenance in the Nextcloud stack

If you only need scheduled maintenance, use a job inside the existing Nextcloud stack. Run `php /var/www/html/occ status --output=json` as the Nextcloud user (normally `www-data`) to verify the target, then schedule only the commands you intend to run. Do not automatically clear deliberate maintenance mode or run upgrades before verifying your backup and restore plan. This setup needs neither this bot nor access to the Docker API. See the [official `occ` guide](https://docs.nextcloud.com/server/stable/admin_manual/occ_command.html).

### Run the bot with a restricted Docker API

The published image is `ghcr.io/arumes31/nextcloud-maintenance:latest` (Linux amd64). Pin its immutable digest in production. Before starting the bot, provide a Docker API broker on a private network that permits only the intended Nextcloud container and approved `occ` commands as `www-data`. Do not grant all container requests merely to allow Docker exec. The broker must check the target and user/argv when creating an exec session and authorize subsequent requests only for sessions it created. If Docker SDK compatibility calls are necessary, allow only the read-only version/health information it actually uses.

A generic socket proxy configured with `CONTAINERS=1`, `EXEC=1` and `POST=1` is **not** this boundary: it still permits other container lifecycle operations and exec into other containers. An HTTP proxy with only method/path restrictions cannot enforce the `exec` command or user without inspecting the request body. An internal network or a `:ro` socket mount does not reduce the permissions available through the Docker API. Do not mount the raw socket into a general-purpose bot container. If you cannot enforce the broker policy, use the socket-free Nextcloud job above.

Set `DOCKER_HOST` to the restricted endpoint, `NEXTCLOUD_CONTAINER` to the exact target and initially set `AUTO_DISABLE_MAINTENANCE`, `AUTO_UPGRADE` and `AUTO_APP_UPDATE` to `false`. Verify that the approved status command works and that a request for a different container or non-allowed command is rejected in a disposable setup before enabling writes. Only configure a pre-upgrade hook if the broker explicitly permits that specific command, user and target.

### Build locally

From the repository root, run `docker build -t nextcloud-maintenance:local .`. Use that image only with the same restricted API policy in an isolated test stack.

### Image tags

The daily build pushes a `candidate` tag, scans that exact digest with Trivy
for fixable HIGH/CRITICAL vulnerabilities, and only then points `latest`, the
commit SHA tag and the date tag (`DDMMYYYY`) at the scanned digest. Pin the
image by digest (`@sha256:...`) in production and update it deliberately
rather than following `latest`. Do not deploy the `candidate` tag. To update,
backup your Nextcloud data and database first, then run `docker compose pull`
and `docker compose up -d` using the same Compose configuration.

## Environment Variables

You can configure the bot's behavior using the following environment variables:

-   `NEXTCLOUD_CONTAINER`: **(Optional)** The name of your Nextcloud Docker container. Defaults to `nextcloud-cron-1`.
-   `INTERVAL_MINUTES`: **(Optional)** The interval in minutes between each maintenance cycle. Defaults to `30` minutes.
-   `HEALTH_MAX_AGE_SECONDS`: **(Optional)** Maximum heartbeat age. Defaults to the configured interval plus 15 minutes.
-   `DOCKER_HOST`: **(Optional)** Restricted Docker API endpoint for the bot. Set explicitly; the Docker SDK otherwise defaults to the local socket.
-   `AUTO_DISABLE_MAINTENANCE`: **(Optional)** Disable maintenance mode once it is stale. Defaults to `true`. Set to `false` to never touch maintenance mode; cycles are then skipped while it is on.
-   `MAINTENANCE_STALE_MINUTES`: **(Optional)** How long maintenance mode must be observed continuously before it is disabled. Defaults to `60`; `0` restores the previous behaviour of disabling it immediately. The window is measured from the first cycle that sees it enabled, so the effective delay is rounded up to the next cycle.
-   `AUTO_UPGRADE`: **(Optional)** Run `occ upgrade` when a core upgrade is needed. Defaults to `true`.
-   `AUTO_APP_UPDATE`: **(Optional)** Run `occ app:update --all` each cycle. Defaults to `true`.
-   `PRE_UPGRADE_COMMAND`: **(Optional)** Command run via `docker exec` before `occ upgrade`, for example a backup script. It is split shell-style into an argument vector (no shell). If it exits non-zero, the upgrade and the rest of the cycle are skipped. Its output is never logged (only its size), since backup scripts may print secrets. Unless `PRE_UPGRADE_USER` is set it runs as the container's default user, which is **root** in the official Nextcloud image, so keep the script and its directory unwritable by `www-data`.
-   `PRE_UPGRADE_USER`: **(Optional)** User (`name`, `uid` or `uid:gid`) that runs `PRE_UPGRADE_COMMAND`. Defaults to the container's default user.
-   `PRE_UPGRADE_CONTAINER`: **(Optional)** Container in which `PRE_UPGRADE_COMMAND` runs. Defaults to `NEXTCLOUD_CONTAINER`. Requires `PRE_UPGRADE_COMMAND`.

`INTERVAL_MINUTES` must be a positive integer and `MAINTENANCE_STALE_MINUTES` a
non-negative integer; boolean flags accept `true/false`, `yes/no`, `on/off` or
`1/0`. Docker API requests use a
30-second client timeout, and `occ` is executed as an argument vector rather
than through a shell.

## Contributing

Feel free to open issues or submit pull requests if you have suggestions or improvements.

## License

This project is open-source and available under the [MIT License](LICENSE).
