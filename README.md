# MaFl's Umbrel Community App Store

A private Umbrel Community App Store maintained by MaFl. This repository contains
app definitions only.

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

`mafl-status` is a read-only dashboard and Umbrel widget for Crafty,
Minecraft and Playit. Application code and multi-architecture container builds
live in https://github.com/EnigmaEngien/mafl-status; this store contains only
the Umbrel package and icon.

The dashboard opens through Umbrel's authenticated app proxy on port 18889.
The `MaFl Status` home-screen widget shows Crafty WebUI, Minecraft LAN status
and player count, Playit WebUI, and the independently tested public tunnel.
Separate widgets provide Crafty server/host metrics and dedicated Playit status.

Default targets match the official Crafty app and `mafl-playit`. Change target
addresses, ports, TLS verification, timeouts and refresh intervals in the app
settings. Set `PLAYIT_TUNNEL_HOST` and `PLAYIT_TUNNEL_PORT` locally to enable
the public end-to-end tunnel check; without them its state is `unknown`.

The service performs read-only checks only. It needs no admin credentials,
Playit agent secret, host networking, Docker socket, or Arcane installation.
Never put credentials into `EXTRA_HTTP_TARGETS` or other app settings.

The protected **Einstellungen** page stores connection settings in this app's
own `${APP_DATA_DIR}/data/config` directory. Use the unique app password shown
by Umbrel as the settings key. An optional read-only Crafty user API token can
be entered there for server and host metrics; it is never part of this package.
Without a token, unavailable Crafty metrics remain unknown.
