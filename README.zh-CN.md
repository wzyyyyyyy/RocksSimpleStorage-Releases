# Rock’s Simple Storage

[English](README.md) | 简体中文

Rock’s Simple Storage 为 Minecraft 基岩版带来集中式仓储系统。连接箱子和其他容器后，你可以通过终端搜索、存取和合成物品，也可以使用线缆、过滤器和自动化设备整理仓库。

本项目移植自 [Tom’s Simple Storage](https://github.com/tom5454/Toms-Storage)

## 功能

- **存储网络**：使用存储连接器、桥接方块和线缆，将多个容器连接起来。
- **存储终端**：在一个界面查看、搜索、排序和存取网络中的物品。
- **合成终端**：直接使用网络中的材料合成，支持配方快捷填充和自动补料。
- **无线访问**：使用无线终端远程打开仓库，配合信标和远程频道连接更远的存储网络。
- **自动化**：使用存储接口、基础存储漏斗、开口木箱和存量发信器搬运物品或控制红石信号。
- **仓库管理**：通过过滤器和存储配置器设置容器优先级、访问面及过滤规则。
- **档案柜与伪装**：档案柜可存放同类不可堆叠物品，喷漆套件可为部分方块改变外观。

终端支持中文名称、拼音全拼和首字母搜索，也支持按命名空间、物品 ID 和标签筛选。

## 兼容性

| 环境 | 支持版本 |
| --- | --- |
| 操作系统 | Windows x64 |
| Minecraft 基岩版客户端 | 1.26.60.05 |
| BDS | 1.26.60.6 |
| 加载器 | LeviLamina 26.60.13 |

联机时，客户端和服务端都需要安装对应版本的 Rock’s Simple Storage。

## 下载与安装

在本仓库的 **Releases** 页面下载与你的环境相符的文件。

| 文件 | 用途 |
| --- | --- |
| `RocksStorage-v<版本>-client-win-x64.zip` | Windows 客户端 |
| `RocksStorage-v<版本>-server-win-x64.zip` | Windows 专用服务器 |
| `RocksStorage-v<版本>-client.lip.zip` | 客户端离线安装包 |
| `RocksStorage-v<版本>-server.lip.zip` | 服务端离线安装包 |
| `RocksStorage-v<版本>-all.lip.zip` | 包含客户端和服务端的离线安装包 |

手动安装时，将对应的 `-win-x64.zip` 解压到临时文件夹，再把其中的文件放入游戏实例或服务端的 `mods/RocksStorage/` 目录。保留压缩包里的 `manifest.json`、DLL 和 `resource_packs` 目录。安装后重新启动游戏或服务器。

使用 Lip 安装服务端离线包时，在服务器目录运行以下命令，并将路径替换为实际下载位置：

```powershell
lip install "C:\Downloads\RocksStorage-v0.1.0-server.lip.zip"
```

客户端离线包可通过支持 Lip 格式 4 的 LeviLauncher 安装。



## 反馈问题

请在仓库的 **Issues** 页面描述问题，并尽量附上以下信息：

- Rock’s Simple Storage、Minecraft 和 LeviLamina 的版本。
- 使用的是单人世界还是专用服务器。
- 复现步骤、预期结果和实际结果。
- 相关截图以及客户端或服务端日志。

## 致谢

感谢 Tom’s Simple Storage 的作者和贡献者创作原版项目。

