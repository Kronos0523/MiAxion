# [MiAxion 0.3.14 测试版](https://github.com/Kronos0523/MiAxion/releases/tag/v0.3.14) · 下载指南

[首次使用](QUICKSTART.zh-CN.md) · [备份与回退](UPGRADE.zh-CN.md)


**首次下载请选 [MiAxion-0.3.14-test-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAxion-0.3.14-test-win-x64.zip)（67.82 MiB）。** 配置模型即可开始聊天，其余附件按玩法选装。

**从 0.3.12 升级**　退出客户端和游戏，备份完整程序目录、数据与 mods。同步更新对应平台的基础 Bridge。Forge 1.20.1 按需更新女仆 0.1.12 和 DangoMusic 0.1.2，移出旧版。语音包 1.0.0 可沿用。

**异常退出后**　启动时检查草稿和未保存的回答。只在允许保存且记录有效时尝试补存。遇到提示先到「设置 → 会话与数据」检查并重读。确认损坏后再考虑「备份并重建」，新库为空，原内容需用完好备份恢复或重新导入。

仅 Forge 1.20.1 可选 [单独基础包](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-Bridge-mc1.20.1-forge-0.1.72-all.jar)，与合集内文件相同，二选一。

游戏聊天栏读取默认关闭。在「工具与扩展 → 动作目录 → 读取动作目录」按需启用玩家公开聊天或未开放局域网的本地单人系统与模组消息。显示名与正文可能发送给获授权的模型，请先检查权限。第三方插件改写频道时可能误分类。

酒馆扩展使用本版校验清单。产线 MCP 与知识包沿用 [0.3.0 校验清单](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/SHA256SUMS.txt)

## 0.3.0 主要功能

- 七套 R2 知识合集更新资料关联与章节检索，支持结合游戏配方、背包和人物状态继续追问。
- 角色设置支持从音色管理返回草稿，试听时显示准备、合成和播放进度。
- 增加可搜索的 12 章离线手册。游戏桥接、酒馆接入和本地产线计算独立下载。

## 安装与升级

桌面聊天先取主包并配置模型服务。主程序未签名，请按文件名比对 [SHA256SUMS.txt](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/SHA256SUMS.txt)。完整解压进入 MiAxion 目录，保留运行库和 miaxionctl.exe。

**已有用户先看这里**。升级上一版便携客户端时，退出程序及调用它的服务，备份整个目录并将旧目录改名。把新版解压到原绝对路径，保持同一 Windows 用户，首次启动前将旧 client/data-avalonia 整个目录连同隐藏文件复制回原位置。旧版只有 client/data 时请保留备份，跨格式迁移尚未确认。回退时另存新增数据，再恢复完整旧目录与旧模组。

首次安装请完整解压并打开 `MiAxion/client/MiAxion.exe`。升级后请更新快捷方式。

## 附件速查

| 用途 | 文件 | MiB |
|---|---|---:|
| Windows 主程序，首次使用先选它 | [MiAxion-0.3.14-test-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAxion-0.3.14-test-win-x64.zip) | 67.82 |
| 本地产线计算 | [factory-flow-mcp-0.2.1-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/factory-flow-mcp-0.2.1-win-x64.zip) | 34.4 |
| 游戏联动，按平台选装 | [MiAXion-JAR-collection.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-JAR-collection.zip) | 43.12 |
| 酒馆只读接入 | [sillytavern-miaxion.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/sillytavern-miaxion.zip) | 0.01 |
| ATM10 | [atm10.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/atm10.zip) | 152.79 |
| BMC2 | [bmc2.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/bmc2.zip) | 27.02 |
| 勇者之章3 | [Chapter-of-Yuusha-3.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Chapter-of-Yuusha-3.zip) | 84.66 |
| 齿轮盛宴 | [Create-Delight-Remake.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Create-Delight-Remake.zip) | 80.22 |
| 原版英文 | [minecraft_en.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/minecraft_en.zip) | 203.3 |
| 原版中文 | [minecraft_zh.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/minecraft_zh.zip) | 28.22 |
| 七七和小翔修仙世界 | [七七和小翔修仙世界 · Qiqi-Xiaoxiang-Xiuxian-0.3.377.40.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Qiqi-Xiaoxiang-Xiuxian-0.3.377.40.zip) | 11.13 |

### 按玩法选择扩展

- **游戏桥接**覆盖 Forge 1.20.1、Fabric 1.20.1／1.21.1、NeoForge 1.21.1／26.3。五个平台共 16 个 JAR，每个实例只装对应的基础桥接和所需附属。新版 compat 整合了部分修仙和 Mekanism 查询，升级前请看安装说明。
- **SillyTavern** 可以沿用酒馆里的角色、模型和会话，在单人聊天中调用已授权的游戏只读工具。需要支持函数调用的模型。
- **产线计算 MCP** 可以根据配方、耗时和机器数在本地计算理论产量。试试问“每台机器每五秒出两个铁锭，三台满负荷跑一分钟能出多少？”实际产量还受供料、能源和堵塞影响。

找不到入口时，可以搜索内置的 12 章离线手册，直接跳到对应设置，也可以让助手查手册。游戏配对、向模型提供数据和执行动作分别授权。

在知识库直接导入所选合集 ZIP。按当前实例选择，避免混装重复资料。

齿轮盛宴沿用文件名 [Create-Delight-Remake.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Create-Delight-Remake.zip)。七套共 1,274 个成员位置，含跨合集重复。英文原版八卷沿用原文、证据和向量，本次更新章节检索提示与索引。

[语音运行包 1.0.0](https://pan.baidu.com/s/1Attd0pmh-a8Bm9AV95nrvg?pwd=9999) 提取码 **9999**。均衡款自带音色，高品质款需另装[兼容音色包](https://www.yuque.com/baicaigongchang1145haoyuangong/ib3g1e/nwnaga50cazb2v93)。请遵守作者许可，欢迎去原发布页支持作者。




## 历史下载

[0.2.71](https://github.com/Kronos0523/MiAxion/releases/tag/v0.2.71) · [0.2.0 与散包超市](https://github.com/Kronos0523/MiAxion/releases/tag/v0.2.0)
