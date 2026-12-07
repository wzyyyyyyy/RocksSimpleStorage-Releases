<p align="center">
  <img src="assets/screenshot.png" alt="Rock’s Simple Storage: a storage terminal wired to a wall of chests" width="100%">
</p>

<h1 align="center">Rock’s Simple Storage</h1>

<p align="center">
  <b>A storage network with searchable terminals, crafting, and automation for Minecraft Bedrock Edition.</b>
</p>

<p align="center">
  English | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="Minecraft Bedrock 1.26.60.05" src="https://img.shields.io/badge/Minecraft%20Bedrock-1.26.60.05-3fb950?style=flat-square">
  <img alt="Bedrock Dedicated Server 1.26.60.6" src="https://img.shields.io/badge/BDS-1.26.60.6-3fb950?style=flat-square">
  <img alt="LeviLamina 26.60.13" src="https://img.shields.io/badge/LeviLamina-26.60.13-a371f7?style=flat-square">
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-1f6feb?style=flat-square">
</p>

Rock’s Simple Storage brings a centralized storage system to Minecraft Bedrock Edition. Connect chests and other containers, then search, store, retrieve, and craft from a single terminal. Use cables, filters, and automation devices to keep everything organized.

This project is a port of [Tom’s Simple Storage](https://github.com/tom5454/Toms-Storage).

## ✨ Features

- 📦 **Storage networks** — Connect containers with inventory connectors, storage trims, and cables.
- 🔍 **Storage terminal** — View, search, sort, store, and retrieve items across your whole network from one interface.
- 🛠️ **Crafting terminal** — Craft directly from network materials, with recipe autofill and automatic ingredient replenishment.
- 📡 **Wireless access** — Open your storage remotely with wireless terminals, beacons, and remote channels.
- ⚙️ **Automation** — Move items and control redstone with inventory interfaces, basic inventory hoppers, open crates, and level emitters.
- 🧰 **Storage management** — Set container priorities, access sides, and filtering rules with filters and the inventory configurator.
- 🗄️ **Filing cabinets and camouflage** — Store unstackable items of the same type in filing cabinets, and restyle blocks with a paint kit.

The terminal supports Chinese names, full Pinyin and initials, as well as filtering by namespace, item ID, and tag.

## 🧩 Compatibility

| Environment | Supported version |
| --- | --- |
| Operating system | Windows x64 |
| Minecraft Bedrock client | 1.26.60.05 |
| Bedrock Dedicated Server | 1.26.60.6 |
| Loader | LeviLamina 26.60.13 |

This release includes both the Windows client and the Bedrock Dedicated Server build. For multiplayer, install matching versions on both the client and the server.

## 📦 Download and installation

Download the file for your environment from the **Releases** page.

| File | Purpose |
| --- | --- |
| `RocksStorage-v<version>-client-win-x64.zip` | Windows client |
| `RocksStorage-v<version>-server-win-x64.zip` | Bedrock Dedicated Server |
| `RocksStorage-v<version>-client.lip.zip` | Offline client package (LeviLauncher) |

To install manually, extract the matching `-win-x64.zip` to a temporary folder, then place its contents in the `mods/RocksStorage/` directory of your game instance or server. Keep the included `manifest.json`, DLL, and `resource_packs` directory together. Restart the game or server after installation.

The offline client package can be installed through a version of LeviLauncher that supports Lip format 4.

## 🐛 Reporting issues

Please describe the problem on this repository’s **Issues** page and include:

- Your Rock’s Simple Storage, Minecraft, and LeviLamina versions.
- Whether you are playing in a single-player world or on a dedicated server.
- Steps to reproduce, the expected result, and what happened.
- Relevant screenshots and client or server logs.

## 🙏 Acknowledgments

Thanks to the author and contributors of Tom’s Simple Storage for creating the original project.
