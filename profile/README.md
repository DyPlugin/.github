<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DyPlugin/.github/main/assets/banner-dark.svg">
  <img src="https://raw.githubusercontent.com/DyPlugin/.github/main/assets/banner-light.svg" alt="Dynasty Plugins" width="100%">
</picture>

<p align="center">
  <a href="https://dynastyplugins.com">dynastyplugins.com</a> · <a href="https://modrinth.com/organization/dyplugin">Modrinth</a> · <a href="https://discord.gg/wNCAaDpzve">Discord</a> · <a href="https://github.com/DyPlugin/.github/blob/main/profile/README.tr.md">Türkçe</a>
</p>

Dynasty Plugins is a small set of Minecraft server plugins made by [Claw](https://github.com/cl5w) in Türkiye. Each one does one job, keeps its config readable and works on its own, and they get more useful when installed together.

## Plugins

| Plugin | | |
| --- | --- | --- |
| [DyClaim](https://github.com/DyPlugin/DyClaim) | Chunk claiming and land protection with trust levels, ownership transfer and optional economy. | [Releases](https://github.com/DyPlugin/DyClaim/releases) |
| [DyMarket](https://github.com/DyPlugin/DyMarket) | Multi-currency economy with a Vault provider, transaction log with rollback, an auction house, a web-store credits bridge and land sale and rent on DyClaim. One SQLite file. | [Releases](https://github.com/DyPlugin/DyMarket/releases) |
| [DyHomes](https://github.com/DyPlugin/DyHomes) | Named homes, warps and spawn with rank limits, safe teleports and Folia support. | [Releases](https://github.com/DyPlugin/DyHomes/releases) |
| [DyRTP](https://github.com/DyPlugin/DyRTP) | Random teleport with destination safety checks, world profiles and biome selection. | [Releases](https://github.com/DyPlugin/DyRTP/releases) |
| [DyDiscord](https://github.com/DyPlugin/DyDiscord) | Connects the server to Discord through your own bot: account linking, two-way chat, roles and server updates. | [Releases](https://github.com/DyPlugin/DyDiscord/releases) |

All of them are also on [Modrinth](https://modrinth.com/organization/dyplugin). Supported server versions, Java version and dependencies are listed in each repository.

## How they fit together

- DyRTP can avoid claimed land when it picks a destination.
- DyHomes checks DyClaim trust before a player sets or uses a home inside a claim.
- DyMarket serves its currency through Vault, so DyHomes, DyRTP and other Vault plugins charge their prices in it.
- With DyClaim 1.3.1 or later, DyMarket lets players sell or rent their land; renting gives the tenant timed trust in the claim.
- DyDiscord can post DyClaim and DyRTP events to a Discord channel.

None of these links are required. Install one plugin, and add the rest when you need them.

## Installing

1. Check the plugin's README for the server software and Java version it needs.
2. Download the JAR from the repository's releases or from Modrinth.
3. Stop the server, back up the plugin's old data folder if you are updating, and put the JAR in `plugins/`.
4. Start the server and edit the generated config.

## Help and bug reports

Questions go to [DyHub on Discord](https://discord.gg/wNCAaDpzve). For bugs and feature requests, open an issue in the plugin's repository with the plugin version, server software, Minecraft and Java versions, the steps to reproduce and the relevant log. Remove tokens and passwords from config files before posting them.

Pull requests for fixes, translations and docs are welcome. For anything bigger, open an issue first so we can talk about it.

## License

The plugins use the Dynasty Plugins Source-Available License 1.0. You can use and modify them on any server, commercial ones included. Redistributed versions must be free and come with their source. It is a custom license, not an OSI-approved open-source license; the `LICENSE` file in each repository has the exact terms.