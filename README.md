# MaFl's Umbrel Community App Store

A private Umbrel Community App Store maintained by MaFl. This repository contains
app definitions only. **Never commit Playit secrets, passwords, game worlds,
backups, or other private data.**

## Add the store to Umbrel

1. Commit and push the desired app definitions to the `master` branch.
2. In umbrelOS, open **App Store → settings → Community App Stores → Add**.
3. Add `https://github.com/EnigmaEngien/MaFls-store`.
4. Open **Playit** from the **MaFl App Store** and install it.

## Apps

### `mafl-playit`

Packages `wisdomsky/playit-docker-web` 2.1.0 with a verified multi-architecture
image digest. It runs the Playit agent and its setup dashboard, stores the agent
configuration in the Umbrel app-data directory, and supports amd64, arm64, and
armv7 hosts.

The web dashboard has no built-in authentication. **Keep Umbrel's app login
protection enabled.** The dashboard binds only to the host's loopback address
and is reachable through Umbrel's app proxy on port 18888. Host TCP port 8888
must be free; do not expose either port directly to the internet.

### Connect a tunnel to a game server

Playit uses host networking. For a server published on the Umbrel host, set the
tunnel's local target to:

```text
127.0.0.1:<game-server-port>
```

Use the correct protocol and port for the server, for example
`127.0.0.1:25565` for a Minecraft Java server published on TCP 25565. This
reaches the Umbrel host directly, including Crafty's published ports, without
container names or manual Docker-network changes. For a server on another LAN
device, use that device's IP address instead.

## MaFl Status

`mafl-status` is a separate read-only dashboard and Umbrel widget for Crafty,
Minecraft and Playit. Application code and multi-architecture container builds
live in https://github.com/EnigmaEngien/mafl-status; this store contains only
the Umbrel package and icon.

The dashboard opens through Umbrel's authenticated app proxy on port 18889.
The `MaFl Status` home-screen widget shows Crafty WebUI, Minecraft LAN status
and player count, Playit WebUI, and the independently tested public tunnel.

Default targets match the official Crafty app and `mafl-playit`. Change target
addresses, ports, TLS verification, timeouts and refresh intervals in the app
settings. Set `PLAYIT_TUNNEL_HOST` and `PLAYIT_TUNNEL_PORT` locally to enable
the public end-to-end tunnel check; without them its state is `unknown`.

The service performs read-only checks only. It needs no admin credentials,
Playit agent secret, host networking, Docker socket, or Arcane installation.
Never put credentials into `EXTRA_HTTP_TARGETS` or other app settings.

## Migrating the existing Arcane Playit agent

Installing the app does **not** automatically migrate the existing tunnel.
Perform the following as a separate, explicitly approved migration after the
app has been published to the store:

1. Inspect the current Arcane project and the native Crafty app. Check every
   required game port for conflicts and record the tunnel's local target.
2. Back up the complete Arcane Playit configuration volume and the native
   Crafty data. Keep the old volume unchanged as a rollback copy.
3. Stop **only** the old Arcane Playit service so two agents cannot run with the
   same identity. Do not delete its volume.
4. Install `mafl-playit`, then stop the new app before transferring data.
5. Copy the existing `/config` content into the new app's persistent
   `${APP_DATA_DIR}/data/config` directory, preserving file ownership and
   permissions. Do not copy the secret into this repository or chat output.
6. Start the new app and update the tunnel target to the native Crafty server,
   for example `127.0.0.1:25566`, using the correct protocol.
7. Verify the web dashboard, agent connection, server status, and an external
   Playit client connection before declaring success.
8. Only after a successful test and explicit approval, remove the old Arcane
   Playit service. Keep its backup until rollback is no longer needed.

Rollback: stop the new app, restore its original data directory if necessary,
and start the unchanged old Arcane Playit service with its original volume.

## Validation

Before publishing changes, validate YAML syntax and Docker Compose rendering,
check the `mafl-` app-ID prefix and proxy hostname, verify image tags/digests,
and review the diff for secrets and unintended files. A repository validation
is not a substitute for an installation and connectivity test on Umbrel.
