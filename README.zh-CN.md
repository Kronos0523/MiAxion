![MiAxion](images/banner.png)

![TEST 0.3.0](images/build.svg) ![WINDOWS x64](images/os.svg) ![BRIDGE 5 platforms](images/bridge.svg) ![KNOWLEDGE 7 collections](images/packs.svg)

简体中文 · [English](README.md) · [发布与下载](https://github.com/Kronos0523/MiAxion/releases/tag/v0.3.0) · [安装与升级](docs/QUICKSTART.zh-CN.md) · [反馈问题](https://github.com/Kronos0523/MiAxion/issues)

MiAxion 是面向 Minecraft 整合包玩家的 AI 助手。导入知识包就能查攻略、看出处、接着追问。连接游戏后，还能按当前配方核对背包缺料，用语音施法，或和绑定了独立音色的女仆聊天。

**[下载 0.3.0 测试版 · Windows x64](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/MiAxion-0.3.0-test-win-x64.zip)** · [选择组件](docs/DOWNLOADS.zh-CN.md) · [升级指南](docs/UPGRADE.zh-CN.md) · [SHA-256](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/SHA256SUMS.txt)

[游戏桥接与附属](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/MiAXion-JAR-collection.zip) · [SillyTavern](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/sillytavern-miaxion-0.3.0.zip) · [产线计算 MCP](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/factory-flow-mcp-0.2.1-win-x64.zip)

“我想炼这炉丹，还缺什么？”先查丹方，再核对人物状态和背包。换了整合包，还可以追问“这个包里配方改了吗？”资料来自你选的知识包，实时信息取决于实例开放的查询能力。

| 想做什么 | 主包之外还需要什么 |
|---|---|
| 查攻略、连续追问 | 对应知识合集，整包 ZIP 导入 |
| 查背包、配方、机器状态 | 同平台 Bridge，按需选装 JEI、REI 或 compat |
| 和女仆语音聊天 | Forge 1.20.1 桥接、东方女仆本体及附属、语音运行包 |
| 在酒馆里问游戏进度 | 已配对游戏、SillyTavern 扩展及支持工具调用的模型 |
| 算工厂产量 | 本地产线计算 MCP，提供配方和机器参数 |

**先试一句**　配置好模型后，问“怎么给两个角色分别设置声音？”助手可以查内置手册。连接游戏并进入世界后，再问“我手里拿着什么？”核对当前实例。

## 游戏实录

以下为早期版本录屏剪辑，保留原画面和中文字幕，部分片段加速播放。

**“那这个 1×1 的锅炉能用不？”** 在搭建机械动力蒸汽锅炉时，直接接着上一个问题追问尺寸。

![蒸汽锅炉连续追问](images/boiler.webp)

**“看看我的背包，写个头条标题。”** 文文把装备和背包里的物品写进了新闻。

![文文根据背包写新闻](images/reporter.webp)

<details>
<summary>看语音操作实录 · “帮我打开路径点界面，我要回家了”</summary>

![语音打开路径点菜单](images/waypoints.webp)

</details>

## 0.3.0 测试版有什么变化

### 一边玩，一边查资料

选择与你的整合包匹配的知识合集，在知识库直接导入 ZIP。新版整理了章节检索和资料关联，长条目可以接着读。遇到同名物品时，可以结合模组名和物品标识继续查。比如玩修仙整合包时，先查炼丹需要什么条件，再让助手读取当前人物状态，看看还缺哪一步。

连接游戏后，还能查询世界与结构、附近机器状态、配方和用途。优先核对当前实例实际返回的内容。不同加载器、模组和服务器开放的信息各有差异。

### 让角色用自己的声音说话

在“设置 → 个性化 → 角色、音色与世界书”里选音色、试听并保存。管理音色后可以直接回到角色草稿，试听时能看到准备、合成和播放进度。装好东方女仆附属并完成配对后，还可以把角色关联到具体女仆，在聊天中切换对话对象。

想腾出双手，可以用语音提问，或给已适配的法术设置口令。施法需要相应附属、装备、授权和游戏条件。

### 按玩法选择扩展

- **游戏桥接**覆盖 Forge 1.20.1、Fabric 1.20.1／1.21.1、NeoForge 1.21.1／26.3。五个平台共 15 个 JAR，每个实例只装对应的基础桥接和所需附属。新版 compat 整合了部分修仙和 Mekanism 查询，升级前请看安装说明。
- **SillyTavern** 可以沿用酒馆里的角色、模型和会话，在单人聊天中调用已授权的游戏只读工具。需要支持函数调用的模型。
- **产线计算 MCP** 可以根据配方、耗时和机器数在本地计算理论产量。试试问“每台机器每五秒出两个铁锭，三台满负荷跑一分钟能出多少？”实际产量还受供料、能源和堵塞影响。

![酒馆与外部 Agent 接入设置](images/tavern.png)

找不到入口时，可以搜索内置的 12 章离线手册，直接跳到对应设置，也可以让助手查手册。游戏配对、向模型提供数据和执行动作分别授权。

## 这次测试，玩家能感受到什么？

### 01｜问一次游戏问题，平均用多少 Token？

**MiAxion 在修仙整合包十题实测中平均每问 97,196 Token。** 查背包、翻资料、核对配方，一次提问中所有模型调用的输入和输出都计入，含缓存命中。测试使用 0.2.322，每题新开会话。

<details>
<summary>查看其他 Agent 的公开用量与测试条件</summary>

| Agent | 平均 Token 用量 | 测试任务 |
|---|---:|---|
| **MiAxion 0.2.322** | **97,196 / 问** | Forge 1.20.1 修仙整合包，10 个游戏问题 |
| Pi | 558,885 / 任务 | 30 个跨应用 MCP 任务 |
| Codex | 664,772 / 任务 | 同组 MCP 任务 |
| OpenCode | 692,195 / 任务 | 同组 MCP 任务 |
| Claude Code | 741,659 / 任务 | 同组 MCP 任务 |

后四项来自 [Tensorlake 公开实测](https://www.tensorlake.ai/blog/best-ai-coding-agents-2026)，统一使用 DeepSeek V4 Flash。游戏问答与跨应用任务的复杂度、工具和计量环境不同，表中数字仅供了解用量级别。实际费用取决于模型定价与缓存计费。

</details>

### 02｜换女仆，聊天记录和声音也跟着换

每个角色可以保存自己的音色和会话。0.2.327 用受控女仆对象和两份真实参考音色做了测试，重启前后共切换 12 次，12 次都回到了对应角色的会话和音色。

| 为角色选择音色 | 将角色关联到女仆 |
|---|---|
| ![Voice](images/voice.png) | ![Maid](images/maid.png) |

*本页设置与知识库截图来自 0.2.327 测试版。*

### 03｜七套知识合集，选一套就能整包导入

玩修仙世界时，直接选一个 ZIP 就能导入 151 个子包。七套合集都在 0.3.0 Windows 客户端后端分别从空白库导入并重建了索引。具体配方和游戏状态还要看你装的模组。

![导入知识包](images/knowledge.png)

### 实测里，问一句“骸骨骨粉怎么做？”会查到什么？

修仙整合包的配方书按名称搜不到结果。MiAxion 按产物查到三条配方，标称产量分别是 **64、9 和 3 份**，再用配方编号逐条核对，发现当前玩家三条都没解锁。

当时助手还推断可以手动制作，实测只核对到解锁状态。能否直接做出来，仍需在游戏里确认。

## 第一次下载

首次安装请完整解压 [MiAxion-0.3.0-test-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/MiAxion-0.3.0-test-win-x64.zip)，打开 `MiAxion/client/MiAxion.exe`。升级前请先看[备份与回退](docs/UPGRADE.zh-CN.md)。请自行配置模型服务，在线服务可能收费，检索片段可能发送给所选模型。

<details>
<summary>旧版知识包下载（0.2.0 / 0.2.71）</summary>

[勇者之章3](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.71/chapter-of-yuusha-3.zip) · [knowledge-packs](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/knowledge-packs.zip) · [atm10](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/atm10.zip) · [bmc2](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/bmc2.zip) · [Create-Delight-Remake](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/Create-Delight-Remake.zip) · [minecraft_zh](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/minecraft_zh.zip) · [minecraft_en](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/minecraft_en.zip)

</details>

### 0.3.0 R2 知识合集下载

| ZIP | 子包数 |
|---|---:|
| [atm10.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/atm10.zip) | 216 |
| [bmc2.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/bmc2.zip) | 306 |
| [Chapter-of-Yuusha-3.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Chapter-of-Yuusha-3.zip) | 260 |
| [Create-Delight-Remake.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Create-Delight-Remake.zip) | 319 |
| [minecraft_en.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/minecraft_en.zip) | 8 |
| [minecraft_zh.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/minecraft_zh.zip) | 14 |
| [七七和小翔修仙世界 · Qiqi-Xiaoxiang-Xiuxian-0.3.377.40.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Qiqi-Xiaoxiang-Xiuxian-0.3.377.40.zip) | 151 |

齿轮盛宴沿用文件名 `Create-Delight-Remake.zip`。七套共 1,274 个成员位置，含跨合集重复。英文原版八卷沿用原文、证据和向量，本次更新章节检索提示与索引。

[语音运行包 1.0.0](https://pan.baidu.com/s/1Attd0pmh-a8Bm9AV95nrvg?pwd=9999) 提取码 **9999**。均衡款自带音色，高品质款需另装[兼容音色包](https://www.yuque.com/baicaigongchang1145haoyuangong/ib3g1e/nwnaga50cazb2v93)。请遵守作者许可，欢迎去原发布页支持作者。

## 下一步计划

- **减少查错和重复查找。** 继续测试同名物品、替代材料、配方解锁和实际制作条件，让玩家更容易看清还缺什么。
- **缩短第一次使用的等待。** 继续优化语音冷启动、试听和角色切换，复测真实游戏中女仆重连后的绑定状态。
- **扩大实机验证。** 按玩家反馈补测不同加载器、整合包和模型组合，优先处理能复现的资料缺口与工具调用问题。

反馈时请附整合包版本、加载器、模型、原问题和实际结果，截图请遮住密钥及配对信息。

[开发接入](https://github.com/Kronos0523/MiAxion/blob/main/docs/BRIDGE-DEVELOPMENT.zh-CN.md) · [爱发电支持](https://afdian.com/a/MiAxion)

公开源码范围包括选定的 SDK、协议和示例。完整客户端与基础 Bridge 以发行包提供。
