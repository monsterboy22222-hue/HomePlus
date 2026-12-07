<p align="center">
  <img src="images/icon.png" width="128" alt="HomePlus icon">
</p>

<h1 align="center">HomePlus</h1>

<p align="center">
  GUI homes plugin for Paper with teleport warmup, cooldowns and custom icons.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Paper-1.21.11%2B-blue" alt="Paper 1.21.11+">
  <img src="https://img.shields.io/badge/Java-21%2B-orange" alt="Java 21+">
  <img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-lightgrey" alt="License">
</p>

---

HomePlus lets your players save locations and teleport back to them with a menu that is pleasant to use. Every message and every GUI text lives in `config.yml`, so you can translate and restyle everything without touching code.

## Download

- Modrinth: https://modrinth.com/plugin/homeplus
- PaperMC: https://hangar.papermc.io/Cisso/HomePlus
- Support and questions: https://discord.com/invite/WMAPkNd6tk

## Features

- Clean GUI menu with one clickable icon per home
- Automatic icon from the block under the player, changeable with an icon picker or the item in hand
- Teleport **warmup** and **cooldown** with an action bar countdown
- Teleport is cancelled on movement or damage (both can be switched off)
- Per-player **home limits** through permissions
- Storage: **YAML**, **SQLite** or **MySQL** (database writes are asynchronous)
- Every chat message and GUI text is editable in `config.yml` (MiniMessage)
- Tab completion for home names
- `/homesreload` reloads the configuration without a restart
- Command names do not collide with EssentialsX `/sethome` and `/home`

## Commands

| Command | Description |
|---|---|
| `/shome [name]` | Save a home at your location |
| `/ghome [name]` | Teleport to a home |
| `/dhome [name]` | Delete a home |
| `/homes` | Open the homes GUI |
| `/sethomeicon [name]` | Set a home's icon to the item in your hand |
| `/homesreload` | Reload the configuration (admin) |

## Permissions

| Permission | Description | Default |
|---|---|---|
| `homes.use` | Use all player commands | true |
| `homes.admin` | Reload the configuration | op |
| `homes.limit.<number>` | Maximum number of homes, for example `homes.limit.10` | none |
| `homes.limit.unlimited` | Unlimited homes | false |
| `homes.bypass.cooldown` | Skip warmup and cooldown | false |

## Configuration

```yaml
settings:
  default-limit: 3
  warmup-seconds: 3
  cooldown-seconds: 10
  cancel-on-move: true
  cancel-on-damage: true

storage:
  type: YAML   # YAML, SQLITE or MYSQL
```

## Requirements

- Paper **1.21.11** or newer (Spigot and Bukkit are not supported)
- Java 21 or newer
- No dependencies. Works with LuckPerms or any other permission plugin

## Installation

1. Put the jar into your `plugins` folder
2. Restart the server (do not use `/reload`)
3. Edit `plugins/HomePlus/config.yml` and run `/homesreload`

## Screenshots
<img width="1917" height="293" alt="Snímka obrazovky 2026-12-06 122118" src="https://github.com/user-attachments/assets/a23453cf-c43d-42ec-8d1a-c1479f6bfe15" />
<img width="345" height="77" alt="Snímka obrazovky 2026-12-06 122142" src="https://github.com/user-attachments/assets/d8150810-e4e3-4280-82fa-15743117052c" />
<img width="652" height="90" alt="Snímka obrazovky 2026-12-06 121902" src="https://github.com/user-attachments/assets/bb373664-e6e3-4608-84c0-acd06332a346" />

<!-- Upload your screenshots to the images folder and uncomment these lines:
![Homes GUI](images/gui.png)
![Custom icons](images/icons.png)
![Save and teleport](images/chat.png)
-->

## Reporting bugs

Open an [issue](../../issues/new/choose) and fill in the template. Include your plugin version, Paper version and a console log (use https://mclo.gs).

## License

All rights reserved. This repository contains documentation and issue tracking only. See [LICENSE](LICENSE).
