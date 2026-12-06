# Rock’s Simple Storage

English | [简体中文](README.zh-CN.md)

Rock’s Simple Storage brings a centralized storage system to Minecraft Bedrock Edition. Connect chests and other containers to search, store, retrieve, and craft items from a terminal. Use cables, filters, and automation devices to organize your storage.

This project is a port of [Tom’s Simple Storage](https://github.com/tom5454/Toms-Storage).

## Features

- **Storage networks**: Connect containers using inventory connectors, storage trims, and cables.
- **Storage terminal**: View, search, sort, store, and retrieve items across your network from one interface.
- **Crafting terminal**: Craft directly with materials from the network, with recipe autofill and automatic ingredient replenishment.
- **Wireless access**: Open your storage remotely with wireless terminals. Use beacons and remote channels to connect distant networks.
- **Automation**: Move items and control redstone signals with inventory interfaces, basic inventory hoppers, open crates, and level emitters.
- **Storage management**: Set container priorities, access sides, and filtering rules with filters and the inventory configurator.
- **Filing cabinets and camouflage**: Store unstackable items of the same type in a filing cabinet and change the appearance of selected blocks with a paint kit.

The terminal supports Chinese names, full Pinyin and initials, as well as filtering by namespace, item ID, and tag.

## Compatibility

| Environment | Supported version |
| --- | --- |
| Operating system | Windows x64 |
| Minecraft Bedrock client | 1.26.60.05 |
| Bedrock Dedicated Server | 1.26.60.6 |
| Loader | LeviLamina 26.60.13 |

For multiplayer, install matching versions of Rock’s Simple Storage on both the client and the server.

## Download and installation

Download the file for your environment from this repository’s **Releases** page.

| File | Purpose |
| --- | --- |
| `RocksStorage-v<version>-client-win-x64.zip` | Windows client |
| `RocksStorage-v<version>-server-win-x64.zip` | Windows dedicated server |
| `RocksStorage-v<version>-client.lip.zip` | Offline client package |
| `RocksStorage-v<version>-server.lip.zip` | Offline server package |
| `RocksStorage-v<version>-all.lip.zip` | Offline package containing both client and server builds |

To install manually, extract the appropriate `-win-x64.zip` to a temporary folder, then place its contents in the game instance’s or server’s `mods/RocksStorage/` directory. Keep the included `manifest.json`, DLL, and `resource_packs` directory together. Restart the game or server after installation.

To install the offline server package with Lip, run the following command from the server directory, replacing the path with the location of your download:

```powershell
lip install "C:\Downloads\RocksStorage-v0.1.0-server.lip.zip"
```

The offline client package can be installed through a version of LeviLauncher that supports Lip format 4.

## Reporting issues

Please describe the problem on this repository’s **Issues** page and include:

- Your Rock’s Simple Storage, Minecraft, and LeviLamina versions.
- Whether you are playing in a single-player world or on a dedicated server.
- Steps to reproduce, the expected result, and what happened.
- Relevant screenshots and client or server logs.

## Acknowledgments

Thanks to the author and contributors of Tom’s Simple Storage for creating the original project.

