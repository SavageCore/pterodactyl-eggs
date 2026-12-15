# SixM

A Pterodactyl egg for a dedicated [SixM](https://github.com/traidy2222/sixm) server. It builds the native Linux server from source, so you do not need the game, Wine or a GPU.

The [SixM hosting guide](https://github.com/traidy2222/sixm/blob/main/apps/sixm-server/HOSTING.md) covers the server itself.

## Requirements

| | |
| --- | --- |
| Ports | One primary allocation is enough. SixM speaks **UDP** (QUIC) on it; Pterodactyl maps TCP on the same port too, but SixM does not use TCP. |
| Memory | 4096 MB is comfortable for the install (the Rust build); 1 GB is plenty once it runs. Wings gives install containers at least `docker.installer_limits.memory` (1024 MB by default) or the server's memory limit, whichever is higher. |
| Disk | About 200 MB for the binary and the default resources, plus your saved data and backups. The build runs in the install container, not in the server folder, so it does not use the server's disk quota. |
| Network | The install node needs access to github.com and crates.io. The running server needs outbound internet for the public SixM list and reachability checks. |

## Installation

SixM releases only the Windows server program. The official Linux path from the hosting guide (["On Linux, without Docker"](https://github.com/traidy2222/sixm/blob/main/apps/sixm-server/HOSTING.md#10-on-linux-without-docker-systemd)) is to build it with cargo, so the install script:

1. Clones [traidy2222/sixm](https://github.com/traidy2222/sixm) at the chosen release tag.
2. Runs `cargo build --locked --release -p sixm-server` in `rust:1.98.1-bookworm`, the same image SixM's own Dockerfile uses.
3. Installs the binary into the server folder and runs `sixm-server init` to write `server.toml`, `admins.txt` and the default resources.

The build takes several minutes, up to around 20 on a slow node. Reinstalling the same version reuses the installed binary and only refreshes the resources.

If the install log shows the compiler being killed (`signal: 9, SIGKILL`, or `cc: fatal error: Killed`), the install container ran out of memory. Raise `docker.installer_limits.memory` in the node's Wings config (for example to `4096`), or give the server a higher memory limit, then reinstall. The script sizes cargo's parallelism from the container's memory and warns when it is tight.

The server runs on `ghcr.io/pterodactyl/yolks:debian_bookworm`. Wings fixes file ownership at startup (`check_permissions_on_boot`, on by default), because install scripts run as root.

## Variables

| Variable | Default | What it does |
| --- | --- | --- |
| SixM Version | empty | Release tag to build, such as `p11.196`. Empty means the newest release. Reinstall to apply. |
| Build Jobs | empty | Cargo parallelism during the build. Empty sizes it from the install container's memory. Reinstall to apply. |
| Server Name | `SixM Server` | Name on the SixM list and in the game browser (48 characters). |
| Description | empty | Optional listing description (300 characters). |
| Tags | `[]` | TOML array of listing tags, such as `["eu", "chill"]`. The list keeps up to eight. |
| Join Mode | `friends` | `home` is your network only; `friends` uses an invite code and is not listed; `everyone` also lists it publicly. |
| Max Players | `32` | Players allowed at once, 1 to 1024. |
| First Join | `false` | `true` requires a unique saved character name. Back up `sixm-server.character-names.json`. |
| Fluxer Required | `false` | `true` lets only players signed in with Fluxer join. The server needs no Fluxer secret. |
| List Story Mode | `false` | `true` lists the server twice, free roam and story mode. Used only with Join Mode `everyone`. |
| Admin Keys | empty | Comma-separated player public keys added to `admins.txt` at install. Reinstall to apply; `admin add #id` in the console is easier. |
| Old Builds | `warn` | `warn` lets older game builds in with a notice; `refuse` turns them away. |

### Join modes

- **home**: players on the same network find it through local discovery. It is useful for testing, but not for players on the internet.
- **friends**: not on the public list. Type `invite` in the console and send the line it prints to the people you want.
- **everyone**: also listed at [sixm-servers.vercel.app](https://sixm-servers.vercel.app).

These modes control discovery, not access: in `friends` mode, anyone with the invite code or address can join.

## server.toml

The startup command is just `./sixm-server`. Before each start, Wings' file parser writes the panel variables into `server.toml`: `bind`, `open_port`, `who`, `max_players`, `old_builds`, `first_join`, `[list] name`/`description`/`tags`/`story`, and `[fluxer] required`. That keeps values with spaces, such as the server name, in one piece.

Settings without a matching panel variable can be edited in `server.toml` from the file manager; restart after a change: `welcome`, world `time`/`weather`/`ambient`, `name_filter`, `[fluxer] trust`, `[list] public` for a tunnel, `min_build`, a custom `[list] site`, `update_resources` and so on. See the [server.toml reference](https://github.com/traidy2222/sixm/blob/main/docs/hosting/server-toml.md).

`open_port` is kept false, because there is no router to ask from inside the container.

## Connecting

In the game, with SixM loaded:

- **F8** server browser, or
- **F9** console: `connect <ip:port>` or `connect <invite-code>`.

For the invite code, type `invite` in the server console. It stays the same as long as you keep `sixm-server.cert`.

## Admins

With the player online:

```
players
admin add #1
admin
```

`admin add` saves the player's key in `admins.txt`, so it survives restarts and name changes. The Admin Keys variable adds keys to the same file at install, so reinstall to apply changes; the console itself is never restricted.

## Files to keep

These hold the server's identity and world, so back them up together:

| Path | Why |
| --- | --- |
| `sixm-server.key`, `sixm-server.cert` | The server's identity for the list and for players' games. Keep them private. |
| `server.toml` | Settings. |
| `admins.txt`, `bans.json`, `whitelist*.json` | Access data managed by the console. |
| `sixm-server.character-names.json` | Only if First Join was used. |
| `resources/` | Default and custom resources, with their saved data. |
| `data/` | The resource database. |

## Backups

The install script writes a `.pteroignore`, so a Panel backup keeps:

- the server identity: `sixm-server.key`, `sixm-server.cert`, and `sixm-server.story.key` and `sixm-server.character-names.json` when present
- `server.toml`, `admins.txt`, `bans.json`, `whitelist*.json` and `names.txt`
- the whole `resources/` tree, including `resources/save` and each resource's `store.json`/`kvp.json`
- `data/`, the resource database

It leaves out the rebuilt `sixm-server` program. Edit `.pteroignore` if you add data outside those folders. Stop the server cleanly before copying or restoring the database; the [database notes](https://github.com/traidy2222/sixm/blob/main/docs/modding/database.md) say why.

## Updating

1. Back up the files above.
2. Set SixM Version (or leave it empty for the newest) and click **Reinstall**.
3. Compare `server.toml` with the new version's template in a fresh folder. A setting the new server no longer knows stops startup, and the error names the key.
4. Start the server. `init` updates the default resources and keeps the files you changed; new versions of changed files wait in `resources/.new/`.

The console's `restart` restarts the server but does not update the binary, because SixM publishes no signed Linux server program. Reinstall to update.

Downgrading takes the same steps, but a newer resource set may not run on an older server. Watch the console and `resources/.new/`.

## Stopping

The egg's stop command is `^C`, which Pterodactyl sends as SIGINT. SixM handles it like Ctrl+C: it leaves the server list and saves before exiting. Use **Kill** only if the server is stuck.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| `not listed:` followed by a reason | The list rejected the heartbeat. Check the server's outbound HTTPS access, and that `[list] public` is right if the allocation address differs. |
| Players cannot connect | Check that the allocation is the UDP port the server bound (the startup log line says which), that the node firewall allows it, and that Join Mode is what you expect. |
| `UDP port ... is in use ... using ... instead` | Another process in the container has the allocation port. Players cannot reach the fallback port: restart the server and check for a second instance. |
| The build is killed | Out of memory in the install container (`SIGKILL`, `cc1: Killed`). Raise `docker.installer_limits.memory` in the node's Wings config or the server's memory limit, and reinstall. Lower Build Jobs if it still happens. |
| `Permission denied` on start | Wings could not fix ownership. With the server stopped, reinstall it, or check `check_permissions_on_boot` in the Wings config. |
| The server refuses to start and names a TOML key | Check `server.toml`. Tags must be a TOML array, such as `["eu", "chill"]`, and the name and description cannot contain a quote or backslash. |
| `your sixm is older` / `this server runs an older sixm` | Update the game or the server (reinstall) so the protocol matches. `min_build` and Old Builds tune the check; they do not fix a protocol mismatch. |
| Fluxer sign-in is refused | Join Mode is unrelated; check Fluxer Required and the reason printed in the console. Players need a signed-in game. |

The server's own [troubleshooting notes](https://github.com/traidy2222/sixm/blob/main/apps/sixm-server/HOSTING.md) cover reachability, strict networks, tunnels and firewall details.

## Credits

SixM is made by [traidy2222](https://github.com/traidy2222) and licensed under GPL-3.0-or-later. This egg packages the upstream Linux build.
