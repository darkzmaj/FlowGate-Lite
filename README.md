<p align="center"><img src=".github/description/banner-v2.png" alt="FlowGate Lite: Sends every player to the best hub on your BungeeCord or Velocity proxy, and keeps them waiting in limbo instead of kicking them when no hub is free."></p>

<p align="center">
  <a href="https://modrinth.com/plugin/flowgate-lite"><img src="https://img.shields.io/modrinth/dt/flowgate-lite?logo=modrinth&label=Modrinth&color=00AF5C" alt=""></a>
  <a href="https://www.spigotmc.org/resources/132152/"><img src="https://img.shields.io/spiget/downloads/132152?logo=spigotmc&label=SpigotMC&color=ED8106" alt=""></a>
  <a href="https://github.com/darkzmaj/FlowGate-Lite/releases/latest"><img src="https://img.shields.io/github/v/release/darkzmaj/FlowGate-Lite?logo=github&label=Release&color=24292f" alt=""></a>
  <a href="https://darkzmaj.com/discord"><img src="https://img.shields.io/badge/Discord-darkzmaj.com%2Fdiscord-5865F2?logo=discord&logoColor=white" alt=""></a>
  <a href="https://github.com/darkzmaj/FlowGate-Lite/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt=""></a>
</p>

<h3 align="center">Sends every player to the best hub on your BungeeCord or Velocity proxy, and keeps them waiting in limbo instead of kicking them when no hub is free.</h3>

FlowGate Lite checks your hubs all the time and sends each new player to the least busy healthy one. When every hub is down or full, players wait on a limbo server and are moved to a hub by themselves as soon as one is free. It runs only on the proxy, and the same jar works on BungeeCord, Waterfall and Velocity.

![Features](.github/description/h-features-v2.png)

- 💓 **Health checks.** Pings every hub in the background and skips a hub that stops answering until it is back.
- ⚖️ **Least busy hub.** New players go to the healthy hub with the fewest players, with optional weights and a player cap.
- ⏳ **Limbo.** When no hub is free, players wait on a fallback server with a "Waiting" title and leave by themselves when a hub is ready.
- 🪂 **Kick fallback.** A player kicked from a backend goes to another hub or to limbo instead of being disconnected.
- ⌨️ **Hub and server commands.** `/hub`, `/lobby` and your own commands such as `/survival`.
- 🔐 **Backend requests.** Checks `Connect` requests from game servers, for example from FlowGate Bridge, against your allow list.
- 🎨 **MOTD.** Server list text and hover lines with `&` codes and hex colours.
- 📊 **Status.** `/flowgate status` shows every server's health and routing counters.

![How it works](.github/description/how.gif)

![Supported platforms](.github/description/h-platforms-v2.png)

| Platform | Versions |
| --- | --- |
| **Velocity** | 3.4 and newer, including 4.x (tested on 3.4.0, 3.5.1, 4.3.1, 4.3.2 and 4.4.0). Minecraft 26.4 players need Velocity 4.4.0 |
| **BungeeCord and Waterfall** | Current builds (tested on BungeeCord 2111, Waterfall 615 and the BungeeCord build with Minecraft 26.4 support). Waterfall has no build for 26.4 |
| **Java** | 17 or newer. Velocity 4 needs Java 25 |

**On Velocity:** restricted-server checks are BungeeCord-only, and backend `Connect` checks need `bungee-plugin-message-channel = false` in `velocity.toml`.

![Installation](.github/description/h-install-v2.png)

1. Download `FlowGate-Lite-1.0.9.jar` from one of the links below.
2. Put it in the proxy's `plugins` folder and restart the proxy.
3. Put your hub and limbo server names in `config.yml`, then run `/flowgate reload`.

➡️ Full setup: **[Install guide](https://darkzmaj.com/docs/flowgate-lite/install/)**

![Commands](.github/description/h-commands-v2.png)

| Command | What it does |
| --- | --- |
| `/hub` | Sends you to the best hub other than the one you are on, or to limbo if none is up. |
| `/<name>` | Your own commands from `slash-servers`, such as `/survival`. |
| `/flowgate status` | Health of each server, routing counters, sessions and players in limbo. |
| `/flowgate reload` | Checks and applies the config and restarts health checks. |

🔒 `flowgate.command.reload` gives both admin commands, `flowgate.command.status` only status. Hub and server commands need no permission. All commands and permissions: [Commands](https://darkzmaj.com/docs/flowgate-lite/commands/).

![Privacy](.github/description/h-privacy-v2.png)

Once a day FlowGate Lite sends an anonymous usage count: an anonymous ID, the plugin version, the platform and that it is a proxy. No IP addresses, server names or player data. Turn it off with `metrics.enabled: false` in `config.yml`. Details: [Privacy Policy](https://darkzmaj.com/privacy/).

![Links](.github/description/h-links-v2.png)

| | |
| --- | --- |
| 📖 **Documentation** | [darkzmaj.com/docs/flowgate-lite/](https://darkzmaj.com/docs/flowgate-lite/) |
| ⬇️ **Download** | [GitHub](https://github.com/darkzmaj/FlowGate-Lite/releases/latest) · [Modrinth](https://modrinth.com/plugin/flowgate-lite) · [SpigotMC](https://www.spigotmc.org/resources/132152/) |
| 💬 **Discord** | [darkzmaj.com/discord](https://darkzmaj.com/discord) |
| 🐛 **Issues** | [github.com/darkzmaj/FlowGate-Lite/issues](https://github.com/darkzmaj/FlowGate-Lite/issues) |
| 💻 **Source code** | [github.com/darkzmaj/FlowGate-Lite](https://github.com/darkzmaj/FlowGate-Lite) |

[![Need help, found a bug or have an idea? Join our Discord: darkzmaj.com/discord](.github/description/discord-v2.png)](https://darkzmaj.com/discord)

<p align="center">Free and open source under the MIT licence. Made by DarkZmaj.</p>

## For developers

Build with JDK 25 (needed to read the Velocity 4 API; Gradle finds an installed JDK 25 through its toolchain support): `bash gradlew clean build`. Output: `build/libs/FlowGate-Lite-<version>.jar`. The version is set once, in `build.gradle`. See [CHANGELOG.md](CHANGELOG.md) for changes and validation limits, and the release notes in [docs/releases](docs/releases/).

The **Publish release JAR** workflow runs for new `vMAJOR.MINOR.PATCH` tags. To attach assets to an existing release, run it manually from `main` with the exact version tag (for example `v1.0.7`). It checks out the resolved tag commit, uses Java 25, runs `clean build` and existing tests, validates plugin metadata and bytecode, and preserves the JAR as an Actions artifact before publishing. The build has read-only repository access; only the separate publishing job has `contents: write`. Existing assets are compared and never overwritten. The audited release tag and original JAR checksum are pinned for v1.0.7; a mismatch stops publication.

Repository Actions must be enabled and permit the workflow's `GITHUB_TOKEN` to request `contents: write` (organization policy must permit it). No personal access token is required. No tag or release needs to be deleted or recreated. See the release notes ([1.0.9](docs/releases/v1.0.9.md), [1.0.8](docs/releases/v1.0.8.md), [1.0.7](docs/releases/v1.0.7.md)) for verified platforms and limitations.
