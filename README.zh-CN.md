![MiAxion](images/banner.png)

![TEST 0.3.14](images/build.svg) ![WINDOWS x64](images/os.svg) ![BRIDGE 5 platforms](images/bridge.svg) ![KNOWLEDGE 7 collections](images/packs.svg)

简体中文 · [English](README.md) · [发布与下载](https://github.com/Kronos0523/MiAxion/releases/tag/v0.3.14) · [安装与升级](docs/QUICKSTART.zh-CN.md) · [反馈问题](https://github.com/Kronos0523/MiAxion/issues)

MiAxion 是面向 Minecraft 整合包玩家的 AI 助手。导入知识包就能查攻略、看出处、接着追问。连接游戏后，还能按当前配方核对背包缺料，用语音施法，或和绑定了独立音色的女仆聊天。

[玩法实验室](#play) · [平台选型](#mods) · [角色与语音](#voices) · [外部工具](#tools) · [开发者接入](#dev) · [接口实例](#wire) · [排障](#fix)

**[下载 0.3.14 测试版 · Windows x64](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAxion-0.3.14-test-win-x64.zip)** · [选择组件](docs/DOWNLOADS.zh-CN.md) · [升级指南](docs/UPGRADE.zh-CN.md) · [SHA-256](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/SHA256SUMS.txt)

**从 0.3.12 升级**　退出客户端和游戏，备份完整程序目录、数据与 mods。同步更新对应平台的基础 Bridge。Forge 1.20.1 按需更新女仆 0.1.12 和 DangoMusic 0.1.2，移出旧版。语音包 1.0.0 可沿用。

**异常退出后**　启动时检查草稿和未保存的回答。只在允许保存且记录有效时尝试补存。遇到提示先到「设置 → 会话与数据」检查并重读。确认损坏后再考虑「备份并重建」，新库为空，原内容需用完好备份恢复或重新导入。

仅 Forge 1.20.1 可选 [单独基础包](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-Bridge-mc1.20.1-forge-0.1.72-all.jar)，与合集内文件相同，二选一。

游戏聊天栏读取默认关闭。在「工具与扩展 → 动作目录 → 读取动作目录」按需启用玩家公开聊天或未开放局域网的本地单人系统与模组消息。显示名与正文可能发送给获授权的模型，请先检查权限。第三方插件改写频道时可能误分类。

酒馆扩展使用本版校验清单。产线 MCP 与知识包沿用 [0.3.0 校验清单](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/SHA256SUMS.txt)

[游戏桥接与附属](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-JAR-collection.zip) · [SillyTavern](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/sillytavern-miaxion.zip) · [产线计算 MCP](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/factory-flow-mcp-0.2.1-win-x64.zip)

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

**看语音操作实录 · “帮我打开路径点界面，我要回家了”**

![语音打开路径点菜单](images/waypoints.webp)



<a id="play"></a>

## 先玩一局，看看它能帮上哪一步

下面是可以自己试的问法。每组都给出了核对方法。先用文字跑通，换成语音后就能分清问题出在识别、检索还是游戏连接。

### 01　新开档，第一本任务书就看不懂

> 把这段任务要求翻成中文，保留物品原名。哪些是提交条件，哪些只是提示？

1. 粘贴一条任务原文，保留数量、单位和章节名。有任务查询能力时，也可以先请求列出当前任务，再指定其中一条。
2. 追问“只讲第一步，给我一个能在配方浏览器里搜的名字”。用原名交叉搜索，避免译名撞车。
3. 回任务书核对检测、提交和领取奖励三个动作。资料解释无法替游戏判定任务完成。

### 02　攻略写得很对，可我玩的是改过配方的包

> 这个机械压榨机在当前包怎么做？把资料里的做法和游戏返回的做法分开。

- 先在知识库启用对应合集，问用途、前置和资料出处。打开引用，看原文有没有限定版本或机器类型。
- 接着限定模组与物品 ID，例如 `create:mechanical_press`。同名翻译可能对应不同注册项。
- 让助手按产物找配方，逐个列出来源、工作站、输入和产量。只拿到说明文字时，先到 JEI 或 REI 核实。
- 最后追问“按第二条做两台，我包里还缺什么？”把选定配方的每批产量和身上物品数量一起核对。

### 03　把锅炉问题问到底

| 追问顺序 | 可以直接问 | 回到游戏检查 |
|---|---|---|
| 结构 | 最小锅炉怎么搭？把流体储罐和热源分开讲。 | 模组版本、结构尺寸 |
| 边界 | 那这个 1×1 的能用吗？哪里写了这个限制？ | 原文章节中的宽、高和体积 |
| 供水 | 结构不变，只改水源，有哪些原因会让它停？ | 泵是否转动、方向、管线 |
| 复测 | 我已经换了泵，下一步只检查一项，查什么？ | 一次改变一个条件 |

换存档后重新说明模组和目标，必要时新开会话。上一轮里的机器读数可能已经过期。

### 04　找结构前，先弄清自己在哪

> 我现在在哪个维度？能判断我当前所在的结构吗？再帮我找附近的同类结构。

先看世界上下文。若结果只给出维度，就把当前位置的结构留作未知。再用名称查注册项，确认命名空间和目标 ID 后请求定位。附近命中一座结构，不能证明你已进入它的边界。

定位范围、服务器权限和可用世界数据都会影响结果。查不到时，先核对维度与目标，再决定是否扩大范围。

### 05　流水线停了，哪一台没在跑？

> 只看附近已加载的机器，列出能读到进度的设备。哪些只是没有数据？

1. 站在一台已知运行的 Mekanism 设备旁，打开它的界面，记下当前进度。
2. 确认相应平台的 compat 可用。先只问这台机器，再查周围同类设备。
3. 等一个加工周期再查。把没有读数、读数为零和进度不变分开。
4. 回游戏看能源、输入、输出槽和红石控制。只凭某一帧进度无法确定堵塞原因。

### 06　背包有一堆材料，能做什么？

> 先确认我主手的物品，查它能用在哪些配方里。只列三种当前阶段值得做的东西。

- “怎么做煤炭”查产物，“煤炭能做什么”查用途。把两个方向拆开，容易发现查反的情况。
- 询问替代材料时，要求把同一槽位的候选放在一起。几种木板能任选一种，就不该把每种都列为缺料。
- 背包、附近容器和远端仓库的范围不同。回答里标明查过哪些范围，未读到的库存保持未知。

### 07　让文文写一条真的和你有关的新闻

> 只用刚刚看到的装备和背包物品写个标题。下面另起一行，列出你用到的三件物品。

换一件装备，要求重新读取，再写第二版。这样既能玩角色梗，也能检查角色是在沿用聊天记录，还是看到了新状态。直播前先确认允许展示哪些背包信息。

### 08　七套知识库该从哪一句问起？

| 合集 | 从这里开始 | 接着核对 |
|---|---|---|
| ATM10 | 这台机器有哪些前置模组？ | 按物品 ID 查当前配方 |
| BMC2 | 这个结构属于哪个模组？ | 找原文中的维度和生成条件 |
| 勇者之章3 | 这一步要求交什么？ | 附任务原文，区分提交与持有 |
| 齿轮盛宴 | 这条生产线第一步用什么设备？ | 查输入、产物和下一台机器 |
| 七七和小翔修仙世界 | 这炉丹有哪些门槛？ | 分别检查人物条件、设备和材料 |
| 原版中文 | 这个附魔能和哪些共存？ | 看对应版本的冲突条件 |
| 原版英文 | 给我保留英文物品名的中文解释。 | 用原名在英文资料中反查 |

这些是检索思路。找不到出处时，带上具体条目名、章节标题或原文重问。导入成功仅说明客户端能读取该合集，实际内容覆盖和游戏联动分别核对。
## 0.3.0 测试版有什么变化

### 一边玩，一边查资料

选择与你的整合包匹配的知识合集，在知识库直接导入 ZIP。新版整理了章节检索和资料关联，长条目可以接着读。遇到同名物品时，可以结合模组名和物品标识继续查。比如玩修仙整合包时，先查炼丹需要什么条件，再让助手读取当前人物状态，看看还缺哪一步。

连接游戏后，还能查询世界与结构、附近机器状态、配方和用途。优先核对当前实例实际返回的内容。不同加载器、模组和服务器开放的信息各有差异。

### 让角色用自己的声音说话

在“设置 → 个性化 → 角色、音色与世界书”里选音色、试听并保存。管理音色后可以直接回到角色草稿，试听时能看到准备、合成和播放进度。装好东方女仆附属并完成配对后，还可以把角色关联到具体女仆，在聊天中切换对话对象。

想腾出双手，可以用语音提问，或给已适配的法术设置口令。施法需要相应附属、装备、授权和游戏条件。

### 按玩法选择扩展

- **游戏桥接**覆盖 Forge 1.20.1、Fabric 1.20.1／1.21.1、NeoForge 1.21.1／26.3。五个平台共 16 个 JAR，每个实例只装对应的基础桥接和所需附属。新版 compat 整合了部分修仙和 Mekanism 查询，升级前请看安装说明。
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

角色音色与实体关联的设置截图见下方操作步骤。

*本页设置与知识库截图来自 0.2.327 测试版。*

### 03｜七套知识合集，选一套就能整包导入

玩修仙世界时，直接选一个 ZIP 就能导入 151 个子包。七套合集都在 0.3.0 Windows 客户端后端分别从空白库导入并重建了索引。具体配方和游戏状态还要看你装的模组。

![导入知识包](images/knowledge.png)

### 实测里，问一句“骸骨骨粉怎么做？”会查到什么？

修仙整合包的配方书按名称搜不到结果。MiAxion 按产物查到三条配方，标称产量分别是 **64、9 和 3 份**，再用配方编号逐条核对，发现当前玩家三条都没解锁。

当时助手还推断可以手动制作，实测只核对到解锁状态。能否直接做出来，仍需在游戏里确认。

## 第一次下载

首次安装请完整解压 [MiAxion-0.3.14-test-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAxion-0.3.14-test-win-x64.zip)，打开 `MiAxion/client/MiAxion.exe`。升级前请先看[备份与回退](docs/UPGRADE.zh-CN.md)。请自行配置模型服务，在线服务可能收费，检索片段可能发送给所选模型。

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


<a id="mods"></a>

## 对照实例挑组件

从启动器查看 Minecraft 版本、加载器和实例目录。退出游戏，解压 [JAR 合集](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-JAR-collection.zip)，在 `mods` 下只打开一行对应的目录。把 `base` 中一个 JAR 和所选 `addons` 中的 JAR 放进该游戏客户端的 `mods` 根目录。目标模组与前置另装。

| 目录 | Java | 加载器与 API | 配方浏览器 |
|---|---:|---|---|
| mc-1.20.1-forge | 17 | Forge ≥47.2, <48 | JEI 15 |
| mc-1.20.1-fabric | 17 | Loader ≥0.16.14, Fabric API ≥0.92.7+1.20.1 | REI 12 |
| mc-1.21.1-fabric | 21 | Loader ≥0.16.14, Fabric API ≥0.116.1+1.21.1 | JEI 19 |
| mc-1.21.1-neoforge | 21 | NeoForge ≥21.1.238, <21.2 | JEI 19 |
| mc-26.3-neoforge | 25 | NeoForge ≥26.3.0.92, <26.4 | JEI 31 |

### 解压后按文件名找，五个基础包只选一个

| 组件文件 | 用途 |
|---|---|
| `MiAXion-Bridge-mc1.20.1-fabric-0.1.42.jar` | 基础连接与配对 |
| `MiAXion-Addon-rei-mc1.20.1-fabric-0.1.16.jar` | 接入 REI 配方和用途 |
| `MiAXion-Bridge-mc1.20.1-forge-0.1.72-all.jar` | 基础连接与配对 |
| `MiAXion-Addon-compat-mc1.20.1-forge-0.1.4.jar` | 小翔修仙、Mekanism |
| `MiAXion-Addon-jei-mc1.20.1-forge-0.1.9.jar` | 接入 JEI 配方和用途 |
| `MiAXion-Addon-touhou-maid-mc1.20.1-forge-0.1.12.jar` | 东方女仆 1.5.x 实体联动 |
| `MiAXion-Addon-dangomusic-mc1.20.1-forge-0.1.2.jar` | DangoMusic 1.7.5 本地播放控制 |
| `MiAXion-Bridge-mc1.21.1-fabric-0.1.40.jar` | 基础连接与配对 |
| `MiAXion-Addon-jei-mc1.21.1-fabric-0.1.6.jar` | 接入 JEI 配方和用途 |
| `MiAXion-Bridge-mc1.21.1-neoforge-0.1.45.jar` | 基础连接与配对 |
| `MiAXion-Addon-ars-nouveau-mc1.21.1-neoforge-0.1.3.jar` | 新生魔艺法术页 |
| `MiAXion-Addon-compat-mc1.21.1-neoforge-0.1.4.jar` | Mekanism |
| `MiAXion-Addon-irons-spellbooks-mc1.21.1-neoforge-0.1.5.jar` | 铁魔法动作 |
| `MiAXion-Addon-jei-mc1.21.1-neoforge-0.1.13.jar` | 接入 JEI 配方和用途 |
| `MiAXion-Bridge-mc26.3-neoforge-0.1.28.jar` | 基础连接与配对 |
| `MiAXion-Addon-jei-mc26.3-neoforge-0.1.7.jar` | 接入 JEI 配方和用途 |

### 第一次连接，按顺序检查四个信号

1. **发现。** 进世界，在“连接”中找到刚启动的实例。多个实例同时运行时，先核对版本和目标世界。
2. **配对。** 从桌面端发起，在游戏内核对并批准。等待连接成功且世界就绪。
3. **可见范围。** 打开“工具与扩展”，核对已启用能力和当前模型可接收的数据。只测试读取时保留动作关闭。
4. **新鲜度。** 拿着火把问主手物品，再切换到石头要求重读。两次都对应当前手持物，再继续查背包与配方。

### 语音施法，先看游戏能提供哪些动作

- **铁魔法。** 在 NeoForge 1.21.1 装对应附属和目标模组。先确认游戏中能正常使用法术。饰品相关能力还要看 Curios 和实际装备。
- **新生魔艺。** 在同平台装 Ars Nouveau 和对应附属，先看配置页是否列出预期法术页。换法术书后再核对一遍。
- **口令。** 给一个明确动作选短句，避开日常对话里的常用词。先核对识别结果和目标，确有需要再批准操作。
- **验收。** 在安全场景试一次，核对动作回执和实际游戏效果。遇到冷却、缺少装备或未授权时先处理条件，避免反复触发。

<a id="voices"></a>

## 从第一次出声到两位女仆轮流聊天

### 第一步　选安装方式

| 需求 | 导入顺序 |
|---|---|
| 单独一个档位 | 选对应 `independent` ZIP |
| 多个档位共享资源 | 先 `shared-base`，再导入同版本 `pack-extension` |
| 继续使用已安装的 1.0.0 | 先试听，正常就保留 |

不要混装两种布局。在“设置 → 语音 → 安装与管理语音包”导入，选本地语音和对应档位。运行包、参考音频、音色包分别处理。

### 第二步　只验证声音

均衡款先用默认音色。高品质款在“音色与朗读”导入兼容音色包。首次准备可能需要几十秒，留意准备、合成和播放进度。

### 第三步　把声音存到角色

在“设置 → 个性化 → 角色、音色与世界书”新建或编辑角色，选具体音色再试听。“跟随全局”不能单独试听。从“管理音色”返回角色后，重新选择并保存。

![voice · 0.2.327](images/voice.png)

### 第四步　关联已加载的女仆

使用 Forge 1.20.1、东方女仆本体 1.5.x 和同平台附属。完成配对，靠近目标，在“关联游戏实体”刷新列表，选中目标并关联已保存角色。同名对象逐个确认。

试试让 A 记住“回家带木头”，让 B 记住“去矿洞带火把”。切回 A，检查对话对象、历史和声音。重进世界后再核实绑定。需要换人时可单独解除关联。

![maid · 0.2.327](images/maid.png)

<a id="tools"></a>

## 扩展的两个方向

### 让 SillyTavern 读游戏

酒馆保留自己的模型、角色和聊天记录。随包说明基于 SillyTavern 1.20.2。先在 MiAxion 确认游戏已配对、已进入世界。

1. 将整个 `sillytavern-miaxion` 放进 `data/<用户目录>/extensions/`。打开扩展文件夹应直接看到 `manifest.json`。
2. 刷新酒馆，启用扩展，使用单人聊天并开启函数调用。模型也要支持调用工具。
3. 在 MiAxion 的“工具与扩展”关闭“仅显示已选”，搜索 SillyTavern。填入浏览器实际来源，例如 `http://127.0.0.1:8000`，不要附路径或尾斜杠。
4. 核对实例与只读范围，开启服务并批准。用同一浏览器账号完成绑定，再问主手物品。不要分享临时链接。
5. 工具结果可能发往酒馆模型。换浏览器要重新绑定。停用前按需撤权，单纯断开仍保留许可。

### 让 MiAxion 调本地计算工具

完整解压 Factory Flow MCP 0.2.1，保留随附运行环境。到“工具与扩展 → 外部服务 → 添加服务”选择 `factory-flow-mcp/mcp.windows.json`，核对本地程序路径后导入、连接并授权。检查是否出现“计算产线”。

> 每次消耗 3 个原料，5 秒产出 2 个成品。3 台并行，一分钟要备多少原料？如果每分钟只能送来 72 个呢？

| 手算核对 | 满供料 | 限流后稳态上限 |
|---|---:|---:|
| 每分钟批次 | 3 × 60 ÷ 5 = 36 | 72 ÷ 3 = 24 |
| 每分钟原料 | 108 | 72 |
| 每分钟成品 | 72 | 48 |

以上假设没有库存缓冲、随机产出和停机。工具只计算传入的参数，不读存档。检查工具回执才能确认模型是否真的调用了它。移动目录后从新位置重新导入。

<a id="dev"></a>

## 给自己的模组做适配

**先选一条最小路线。** 如果玩家只想问“这台机器现在做到了几成”，先做一个只读能力。如果需要让整合包能查到新配方，走配方提供者接口。需要按玩家口令改变状态时，单独做动作适配。

| 想交付的功能 | 从哪里开始 | 第一项验收 |
|---|---|---|
| 读取一个状态 | [ExtensionCapability](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ExtensionCapability.java) | 只返回约定字段 |
| 查制作与用途 | [RecipeProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProvider.java) | 同一物品查两个方向 |
| 识别浏览器术语 | [TerminologyBrowserProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/TerminologyBrowserProvider.java) | 在有焦点与无焦点时分别检查 |
| 执行一个明确动作 | [ClientActionAdapter](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionAdapter.java) | 未授权时不能执行 |
| 做外部协议消费者 | [协议目录](components/public-contracts/protocol/) | 离线验证一对报文 |
| 移植到新加载器 | [移植前置](docs/BRIDGE-DEVELOPMENT.zh-CN.md) | 先取得宿主代码授权与版本基线 |

### 先把版本对齐

**公开代码仍是首次发布时的快照。** 0.3.14 客户端配套 0.3.14 桥接合集。当前 [SDK 源码](components/public-contracts/src/mod/bridge-extension-api/) 对应[清单](components/public-contracts/docs/source-map.json)中的 `3aa5af2b`。五个 0.3.12 基础 JAR 都能找到 `ClientActionAudioOutput`、`ContainerStockSource` 和 `RecipeWorkstations`，该公开 SDK 没有这三个类型。新项目先避开这些依赖。类名相同也要另外验证签名和运行行为。

| 版本标识 | 在哪里用 |
|---|---|
| `bridge-extension-api-0.1.0.jar` | 聚合 SDK，编译时引用，Java 17 字节码 |
| `miaxion-bridge-action-api-1.2.0.jar` | 动作子集 |
| `miaxion-bridge-recipe-api-0.1.9.jar` | 配方子集 |
| `BridgeExtension.API_MAJOR = 1` | 只读 SPI 注册时核对 |
| `1.0` | 本例能力版本，单独跟踪协议封装版本 |
| `0.1.45` | 本次 NeoForge 1.21.1 基础 Bridge |

### 1　从干净检出构建

用 JDK 21 和仓库内 Gradle Wrapper。以下命令从仓库根目录开始，包含两套协议测试。运行 C# 部分需要 .NET SDK 10.0.302 或 `global.json` 允许的版本。只做附属时可以跳过两条 dotnet 命令。首次构建需要下载依赖。
~~~bash
cd components/public-contracts
cd src/mod
./gradlew --no-daemon --dependency-verification strict \
  :bridge-extension-api:verifyActionApiArtifact \
  :bridge-extension-api:verifyActionApiLink \
  :bridge-extension-api:verifyRecipeApiArtifact \
  :bridge-extension-api:verifyAggregateApiLink \
  :protocol-java:jar :protocol-java:verifyIndependentConsumer
./gradlew --no-daemon --dependency-verification strict :protocol-java:test
cd ../..
dotnet restore tests/dotnet/MiAxion.Protocol.Tests/MiAxion.Protocol.Tests.csproj --locked-mode
dotnet test --project tests/dotnet/MiAxion.Protocol.Tests/MiAxion.Protocol.Tests.csproj --no-restore
cd examples/neoforge-1.21.1-readonly
../../src/mod/gradlew --no-daemon --dependency-verification strict build verifyExampleArtifact
~~~

- Windows 下用相同相对路径的 `gradlew.bat`。示例有自己的 Gradle 根目录，在示例目录执行最后一条命令。
- SDK 输出在 `components/public-contracts/src/mod/bridge-extension-api/build/libs/`。示例默认读这里的聚合 JAR，也可用 `-PsdkJar=/absolute/path/bridge-extension-api-0.1.0.jar`。
- 查看[示例构建配置](components/public-contracts/examples/neoforge-1.21.1-readonly/build.gradle)。使用 `compileOnly`，涉及 `JsonNode` 的接口还需编译期 Jackson。运行时由 Bridge 提供 API。检查产物中没有重复的 API、Jackson、游戏类和宿主实现。
- 在测试实例只安装示例 `build/libs` 里的模组和对应基础 Bridge。SDK、独立消费者和测试 JAR 都留在构建目录。

[历史构建记录](components/public-contracts/docs/VALIDATION.zh-CN.md)覆盖 Linux 独立构建、Java 336/336 和 C# 265/265。Windows 独立构建、示例在当前游戏里的注册与调用仍待验证。

### 2　跑通最小示例，读取脚下方块

[完整 Java 文件](components/public-contracts/examples/neoforge-1.21.1-readonly/src/main/java/dev/miaxion/extension/example/StandingBlockExtension.java)使用 NeoForge 21.1.238、Minecraft 1.21.1。这里读的是玩家方块坐标向下移一格的位置。站在完整石头方块上测试最直观，半砖和悬空时要考虑坐标语义。
~~~java
package dev.miaxion.extension.example;

import dev.miaxion.bridge.extension.api.*;
import net.minecraft.client.Minecraft;
import net.minecraft.core.registries.BuiltInRegistries;
import net.neoforged.api.distmarker.Dist;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.fml.InterModComms;
import net.neoforged.fml.common.Mod;
import net.neoforged.fml.event.lifecycle.InterModEnqueueEvent;
import java.util.List;

@Mod(value = "miaxion_extension_example", dist = Dist.CLIENT)
public final class StandingBlockExtension {
    public StandingBlockExtension(IEventBus bus) {
        bus.addListener(InterModEnqueueEvent.class, event -> event.enqueueWork(() ->
            InterModComms.sendTo("miaxion_bridge", BridgeExtension.IMC_METHOD, StandingBlockExtension::registration)));
    }

    public static BridgeExtension registration() {
        return new BridgeExtension("miaxion_extension_example", "0.1.0", BridgeExtension.API_MAJOR, List.of(), List.of(
            new ExtensionCapability("miaxion_extension_example:standing_block", "1.0", "Standing block",
                "Reads only the loaded block directly under the local player; no coordinates or container data.",
                "{\"type\":\"object\",\"additionalProperties\":false}",
                "{\"type\":\"object\",\"properties\":{\"blockId\":{\"type\":\"string\",\"maxLength\":256}},\"required\":[\"blockId\"],\"additionalProperties\":false}",
                List.of(), ExtensionExecutionContext.CLIENT, 1000, 1024, (context, arguments) -> {
                    context.ensureCurrent();
                    var minecraft = Minecraft.getInstance();
                    if (!minecraft.isSameThread() || minecraft.player == null || minecraft.level == null)
                        throw new IllegalStateException("Game thread unavailable.");
                    var position = minecraft.player.blockPosition().below();
                    if (!minecraft.level.hasChunkAt(position)) throw new IllegalStateException("Chunk unavailable.");
                    var id = BuiltInRegistries.BLOCK.getKey(minecraft.level.getBlockState(position).getBlock()).toString();
                    context.ensureCurrent();
                    // Registry identifiers have a restricted alphabet; no player text is serialized.
                    return "{\"blockId\":\"" + id + "\"}";
                })));
    }
}
~~~

**改成自己的探针时，先改这五处。**

1. 同步修改模组元数据、`@Mod` 和 [BridgeExtension](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/BridgeExtension.java) 的发送者 ID。保留宿主接收方 `miaxion_bridge`。
2. 给能力用自己的命名空间，例如 `yourmod:machine_progress`。把描述、输入、返回字段和能力版本一起维护。
3. 先限制成零参数，只读当前目标。声明允许返回的字段、单位、最大长度和范围。明确“没有目标”和“进度为零”的差别。
4. 在声明的线程执行 [ExtensionHandler](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ExtensionHandler.java)。读取前后用 [ExtensionInvocation](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ExtensionInvocation.java) 检查有效性。检查区块是否已加载，避免为查询加载世界或读取无关容器。
5. 示例预算为 1,000 毫秒、1,024 字节。按你的结果大小设计上限。切换世界、取消和超时后丢弃旧结果。

### 3　核对注册和调用

先查 `capabilities.list` 确认宿主支持的协议操作，再看 `extensions.list`。从同一世界的目录读取能力 ID、版本和 `catalogRevision`。下面仅展示 `extensions.call` 的 payload，替换修订值后才能用于对应会话。

~~~json
{
  "capabilityId": "miaxion_extension_example:standing_block",
  "capabilityVersion": "1.0",
  "catalogRevision": "<from extensions.list>",
  "arguments": {}
}
~~~

预期成功载荷示意，脚下为石头时应核对游戏注册 ID。

~~~json
{"status":"SUCCESS","data":{"blockId":"minecraft:stone"}}
~~~

[离线样本](components/public-contracts/protocol/fixtures/valid/extensions-call-request.json)使用 `example:standing_block`。实际示例用 `miaxion_extension_example:standing_block`。处理器只返回 `blockId` 对象，状态封装交给宿主。

| `extensions.call` 状态 | 先查哪里 |
|---|---|
| `UNAVAILABLE` / `DEPENDENCY_MISSING` | 目标是否加载、依赖是否齐备 |
| `UNSUPPORTED_VERSION` | 重新比较能力版本 |
| `INVALID_ARGUMENTS` | 对照输入 schema，删除多余参数 |
| `AUTHORITY_CHANGED` | 丢弃旧目录，核对世界与权限 |
| `RATE_LIMITED` | 降低请求频率 |
| `TIMED_OUT` / `CANCELLED` | 检查截止时间和上下文 |
| `EXECUTION_FAILED` | 缩小到单个目标，检查线程与状态 |
| `UNSUPPORTED_RESULT` / `RESULT_TOO_LARGE` | 验证输出结构和序列化字节数 |

[返回合同](components/public-contracts/protocol/schema/extensions.schema.json)要求失败时 `data` 为 `null`。把失败展示给调用者，避免用旧结果伪装成当前读数。

### 4　不同加载器从哪里注册

| 目标 | 入口源码 | 调用与限制 |
|---|---|---|
| Fabric | [ReadOnlyExtensionEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ReadOnlyExtensionEntrypoint.java) | `miaxion:read_only_extension` → `extension()` |
| NeoForge 1.21.1 | [BridgeExtension](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/BridgeExtension.java) | `InterModEnqueueEvent` → `register_read_only_extension_v1` |
| Fabric | [FabricRecipeProviderEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/fabric/api/FabricRecipeProviderEntrypoint.java) | `register` → [FabricRecipeProviderRegistrar](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/fabric/api/FabricRecipeProviderRegistrar.java) |
| Forge | [ForgeRecipeProviderEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/forge/api/ForgeRecipeProviderEntrypoint.java) | `miaxion:recipe_provider` → [ForgeRecipeProviderRegistrar](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/forge/api/ForgeRecipeProviderRegistrar.java) |
| NeoForge | [NeoForgeRecipeProviderEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/NeoForgeRecipeProviderEntrypoint.java) | `register` → [NeoForgeRecipeProviderRegistrar](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/NeoForgeRecipeProviderRegistrar.java) |
| Fabric | [FabricTerminologyBrowserEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/fabric/api/FabricTerminologyBrowserEntrypoint.java) | `create()` → [TerminologyBrowserProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/TerminologyBrowserProvider.java) |
| Forge | [ForgeTerminologyBrowserEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/forge/api/ForgeTerminologyBrowserEntrypoint.java) | `miaxion:terminology_browser` → `create()` |
| NeoForge | [NeoForgeTerminologyBrowserEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/NeoForgeTerminologyBrowserEntrypoint.java) | `register` → [NeoForgeTerminologyBrowserRegistrar](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/NeoForgeTerminologyBrowserRegistrar.java) |
| SPI | [ClientActionEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionEntrypoint.java) | `miaxion:client_action` → [ClientActionRegistrar](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionRegistrar.java) |
| NeoForge | [NeoForgeClientActionEntrypoint](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/NeoForgeClientActionEntrypoint.java) | IMC → [NeoForgeClientActionRegistrar](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/NeoForgeClientActionRegistrar.java) |

这些是源码入口，实际宿主是否加载某个入口需要逐平台验证。特别是 NeoForge 两个游戏版本，不要直接复用同一个编译产物。

### 5　配方适配，先跑一个正反查询

假设你的模组把矿石磨成粉，且两种磨球可以任选一种。用这条简单配方验收以下步骤。

1. **注册一次。** 在对应 registrar 注册 [RecipeProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProvider.java)，分别报告 `status()` 和操作级 `readiness()`。世界还没准备好时避免返回成功空表。
2. **查产物。** `query` 收到粉末 ID 后，从输出槽匹配。传入 `preferredRecipeId` 时仅匹配指定配方。
3. **查用途。** `uses` 从输入和催化剂匹配。把两种磨球放在同一 [RecipeSlotCandidate](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeSlotCandidate.java) 的备选中，分别验证两个 ID。
4. **保留身份。** [RecipeQuery](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeQuery.java) 区分 `item`、`subset-components` 和 `exact-components` 三种匹配方式。给带组件物品准备一个近似但不完全相同的反例。
5. **保留资源类型。** `item`、`fluid`、`chemical`、`energy` 和 `custom` 可能有同名 ID。保留类型 UID、单位和未知数量。支持混合槽位后再启用 `supportsTypedResources()`。
6. **处理翻页。** 用 [RecipeSourcePageCollector](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeSourcePageCollector.java) 检查 `sourcePageSize` 和 `afterSourceKey`。重载后能保证代次递增才实现 `sourceGeneration()`，否则保留默认值 `-1`。
7. **报告缺口。** 用 [RecipeProviderDiagnostics](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProviderDiagnostics.java) 和 [RecipeProviderResult](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProviderResult.java) 保留不完整信息。目录检索是单独的可选能力，支持后再实现 `ingredients` 与 [IngredientDirectoryQuery](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/IngredientDirectoryQuery.java)。

### 6　动作附属，先验证拒绝路径

- 用 [ClientActionRegistration](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionRegistration.java) 声明稳定 ID，配置页按 [ClientActionConfiguration](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionConfiguration.java) 组织。不要用翻译后的标题作标识。
- `availability(actionId)` 检查当前条件。由宿主核对专门授权后，`dispatch(actionId)` 只触发一次，禁止自行排队、模拟长按、广播输入或失败后自动重试。
- 在隔离存档依次测试未授权、授权后可用、切换装备、撤权和重进世界。每次记录可用状态、回执与实际动作次数。
<a id="wire"></a>

## 协议实验室，按一问一答看数据

这是公开快照中的离线样本。点操作名看请求，点字段看对应响应。下面只摘录 payload 的一部分，完整字段、空值、错误分支与长度以链接内的文件和 schema 为准。固定样本不能直接发往实际游戏。

**建议阅读顺序**

1. [发现 v1](components/public-contracts/protocol/schema/discovery.schema.json) 与 [v2](components/public-contracts/protocol/schema/discovery-v2.schema.json)。先识别实例和进程生命周期，避免把重启前的对象用于新连接。
2. [请求信封](components/public-contracts/protocol/schema/request-envelope.schema.json)与[公共类型](components/public-contracts/protocol/schema/common.schema.json)。在封装层核对 `protocolVersion`、`requestId`、UTC 时间和截止时间。
3. [请求分支](components/public-contracts/protocol/schema/request.schema.json)和[响应分支](components/public-contracts/protocol/schema/response.schema.json)。按 `action` 校验载荷，按请求 ID 关联结果。先处理外层错误，再读取业务状态。
4. [运行限额](components/public-contracts/protocol/runtime-limits.json)。Java 和 C# 应使用同一份资源。将 schema URI 当作标识符，离线解析相对引用。
### 会话与能力目录

先确认世界可用，再读取能力。取消时用原请求 ID，撤销会话要单独验证。

- [`health.ping`](components/public-contracts/protocol/fixtures/valid/health-ping-request.json) → [`nonce, gameReady, protocolVersion`](components/public-contracts/protocol/fixtures/valid/health-ping-response.json)
  - 输入节选　`{"nonce": "fixed-nonce"}`
  - 返回结构　`nonce` string · `gameReady` boolean · `protocolVersion` string

- [`capabilities.list`](components/public-contracts/protocol/fixtures/valid/capabilities-list-request.json) → [`capabilities`](components/public-contracts/protocol/fixtures/valid/capabilities-list-response.json)
  - 输入节选　`{}`
  - 返回结构　`capabilities` array

- [`extensions.list`](components/public-contracts/protocol/fixtures/valid/extensions-list-request.json) → [`worldScope, catalogRevision, capabilities, nextCursor`](components/public-contracts/protocol/fixtures/valid/extensions-list-response.json)
  - 输入节选　`{"cursor": null, "catalogRevision": null}`
  - 返回结构　`worldScope` string · `catalogRevision` string · `capabilities` array · `nextCursor` string

- [`extensions.call`](components/public-contracts/protocol/fixtures/valid/extensions-call-request.json) → [`status, data`](components/public-contracts/protocol/fixtures/valid/extensions-call-response.json)
  - 输入节选　`{"capabilityId": "example:standing_block", "capabilityVersion": "1.0", "catalogRevision": "catalog-1", "arguments": {}}`
  - 返回结构　`status` string · `data` object

- [`request.cancel`](components/public-contracts/protocol/fixtures/valid/request-cancel-request.json) → [`targetRequestId, cancelled, state`](components/public-contracts/protocol/fixtures/valid/request-cancel-response.json)
  - 输入节选　`{"targetRequestId": "9c84c889-4766-412d-8c5a-235dd7d52cb4"}`
  - 返回结构　`targetRequestId` string · `cancelled` boolean · `state` string

- [`session.revoke`](components/public-contracts/protocol/fixtures/valid/session-revoke-request.json) → [`revoked`](components/public-contracts/protocol/fixtures/valid/session-revoke-response.json)
  - 输入节选　`{"reason": "user_requested"}`
  - 返回结构　`revoked` boolean

### 玩家与屏幕

对照采集时间、选中槽位与目标。两次独立读取之间玩家可能已经移动。

- [`player.status`](components/public-contracts/protocol/fixtures/valid/player-status-request.json) → [`capturedAt, status, player, effects, armor`](components/public-contracts/protocol/fixtures/valid/player-status-response.json)
  - 输入节选　`{}`
  - 返回结构　`capturedAt` string · `status` string · `player` object · `effects` array

- [`player.snapshot`](components/public-contracts/protocol/fixtures/valid/player-snapshot-request.json) → [`dimensionId, position, health, food, experienceLevel`](components/public-contracts/protocol/fixtures/valid/player-snapshot-response.json)
  - 输入节选　`{}`
  - 返回结构　`dimensionId` string · `position` object · `health` number · `food` number

- [`inventory.view`](components/public-contracts/protocol/fixtures/valid/inventory-view-request.json) → [`capturedAt, status, sources, selectedSlot, slots`](components/public-contracts/protocol/fixtures/valid/inventory-view-response.json)
  - 输入节选　`{}`
  - 返回结构　`capturedAt` string · `status` string · `sources` array · `selectedSlot` number

- [`inventory.snapshot`](components/public-contracts/protocol/fixtures/valid/inventory-snapshot-request.json) → [`revision, slots`](components/public-contracts/protocol/fixtures/valid/inventory-snapshot-response.json)
  - 输入节选　`{"includeEmpty": true}`
  - 返回结构　`revision` string · `slots` array

- [`screen.snapshot`](components/public-contracts/protocol/fixtures/valid/screen-snapshot-request.json) → [`capturedAt, status, title, screenType, menuId`](components/public-contracts/protocol/fixtures/valid/screen-snapshot-response.json)
  - 输入节选　`{}`
  - 返回结构　`capturedAt` string · `status` string · `title` string · `screenType` string

- [`target.snapshot`](components/public-contracts/protocol/fixtures/valid/target-snapshot-request.json) → [`capturedAt, status, kind, registryId, displayName`](components/public-contracts/protocol/fixtures/valid/target-snapshot-response.json)
  - 输入节选　`{}`
  - 返回结构　`capturedAt` string · `status` string · `kind` string · `registryId` string

- [`world.context`](components/public-contracts/protocol/fixtures/valid/world-context-request.json) → [`capturedAt, status, dimensionId, position, blockPosition`](components/public-contracts/protocol/fixtures/valid/world-context-response.json)
  - 输入节选　`{}`
  - 返回结构　`capturedAt` string · `status` string · `dimensionId` string · `position` object

### 物品、任务与合成

先搜索再取详情。注意缺失项和截断标记，有限列表不代表所有可用结果。

- [`entities.resolve`](components/public-contracts/protocol/fixtures/valid/entities-resolve-request.json) → [`revision, matches, truncated`](components/public-contracts/protocol/fixtures/valid/entities-resolve-response.json)
  - 输入节选　`{"query": "动力臂怎么用", "namespaces": ["create", "minecraft"]}`
  - 返回结构　`revision` string · `matches` array · `truncated` boolean

- [`entities.describe`](components/public-contracts/protocol/fixtures/valid/entities-describe-request.json) → [`revision, descriptions, missing`](components/public-contracts/protocol/fixtures/valid/entities-describe-response.json)
  - 输入节选　`{"entities": [{"kind": "item", "resourceId": "create:mechanical_press"}, {"kind": "block", "resourceId": "minecraft:crafting_table"}]}`
  - 返回结构　`revision` string · `descriptions` array · `missing` array

- [`quests.query`](components/public-contracts/protocol/fixtures/valid/quests-query-request.json) → [`quests, matchedCount, truncated`](components/public-contracts/protocol/fixtures/valid/quests-query-response.json)
  - 输入节选　`{"scope": "active"}`
  - 返回结构　`quests` array · `matchedCount` number · `truncated` boolean

- [`quests.detail`](components/public-contracts/protocol/fixtures/valid/quests-detail-request.json) → [`questId, chapterTitle, title, subtitle, descriptionVisibility`](components/public-contracts/protocol/fixtures/valid/quests-detail-response.json)
  - 输入节选　`{"questId": "chapter-1:quest-1"}`
  - 返回结构　`questId` string · `chapterTitle` string · `title` string · `subtitle` string

- [`recipe.query`](components/public-contracts/protocol/fixtures/valid/recipe-query-request.json) → [`recipes, truncated`](components/public-contracts/protocol/fixtures/valid/recipe-query-response.json)
  - 输入节选　`{"itemId": "minecraft:diamond"}`
  - 返回结构　`recipes` array · `truncated` boolean

- [`recipe.uses`](components/public-contracts/protocol/fixtures/valid/recipe-uses-request.json) → [`recipes, truncated`](components/public-contracts/protocol/fixtures/valid/recipe-uses-response.json)
  - 输入节选　`{"itemId": "minecraft:coal"}`
  - 返回结构　`recipes` array · `truncated` boolean

### 世界注册表与定位

把注册项存在、定位成功和目标覆盖范围分别展示。可用游标时保留原搜索条件继续翻页。

- [`world.registry.search`](components/public-contracts/protocol/fixtures/valid/world-registry-search-request.json) → [`revision, entries, total, nextCursor`](components/public-contracts/protocol/fixtures/valid/world-registry-search-response.json)
  - 输入节选　`{"kind": "structure", "query": "", "pageSize": 32}`
  - 返回结构　`revision` string · `entries` array · `total` number · `nextCursor` null

- [`world.registry.resolve`](components/public-contracts/protocol/fixtures/valid/world-registry-resolve-request.json) → [`revision, matches, truncated`](components/public-contracts/protocol/fixtures/valid/world-registry-resolve-response.json)
  - 输入节选　`{"kind": "structure", "query": "Ancient City"}`
  - 返回结构　`revision` string · `matches` array · `truncated` boolean

- [`world.registry.describe`](components/public-contracts/protocol/fixtures/valid/world-registry-describe-request.json) → [`revision, descriptions, missing`](components/public-contracts/protocol/fixtures/valid/world-registry-describe-response.json)
  - 输入节选　`{"entries": [{"kind": "structure", "resourceId": "minecraft:ancient_city"}]}`
  - 返回结构　`revision` string · `descriptions` array · `missing` array

- [`world.structure.locate`](components/public-contracts/protocol/fixtures/valid/world-structure-locate-request.json) → [`summary, targetId, displayName, x, z`](components/public-contracts/protocol/fixtures/valid/world-structure-locate-response.json)
  - 输入节选　`{"targetId": "minecraft:village", "range": "standard"}`
  - 返回结构　`summary` object · `targetId` string · `displayName` string · `x` number

- [`world.biome.locate`](components/public-contracts/protocol/fixtures/valid/world-biome-locate-request.json) → [`summary, targetId, displayName, x, z`](components/public-contracts/protocol/fixtures/valid/world-biome-locate-response.json)
  - 输入节选　`{"targetId": "minecraft:plains", "range": "near"}`
  - 返回结构　`summary` object · `targetId` string · `displayName` string · `x` number

- [`world.structure.targets`](components/public-contracts/protocol/fixtures/valid/world-structure-targets-request.json) → [`summary, structureId, coverage, targets`](components/public-contracts/protocol/fixtures/valid/world-structure-targets-response.json)
  - 输入节选　`{"structureId": "minecraft:ancient_city", "blockId": "minecraft:gold_block"}`
  - 返回结构　`summary` object · `structureId` string · `coverage` string · `targets` array

### 设备与界面反馈

核对扫描的水平和垂直范围。HUD 展示会影响界面，测试时单独确认展示权限。

- [`world.machines.scan`](components/public-contracts/protocol/fixtures/valid/world-machines-scan-request.json) → [`summary, chunkRange, verticalRange, machines`](components/public-contracts/protocol/fixtures/valid/world-machines-scan-response.json)
  - 输入节选　`{"chunkRange": "3x3", "verticalRange": "10"}`
  - 返回结构　`summary` object · `chunkRange` string · `verticalRange` string · `machines` array

- [`world.containers.scan`](components/public-contracts/protocol/fixtures/valid/world-containers-scan-request.json) → [`summary, chunkRange, verticalRange, containers`](components/public-contracts/protocol/fixtures/valid/world-containers-scan-response.json)
  - 输入节选　`{"chunkRange": "1x1", "verticalRange": "50"}`
  - 返回结构　`summary` object · `chunkRange` string · `verticalRange` string · `containers` array

- [`hud.show`](components/public-contracts/protocol/fixtures/valid/hud-request.json) → [`shown`](components/public-contracts/protocol/fixtures/valid/hud-response.json)
  - 输入节选　`{"severity": "info", "durationMs": 3000}`
  - 返回结构　`shown` boolean

字段类型只描述这条样本中出现的值，包括 `null`。实现解析器请对照完整 schema。以下四组适合加入第一次回归。

| 反例 | 要防止的问题 |
|---|---|
| [时间顺序](components/public-contracts/protocol/fixtures/invalid/deadline-order-request.json) | 已失效的请求进入执行路径 |
| [多余字段](components/public-contracts/protocol/fixtures/invalid/additional-property-request.json) | 忽略协议未接受的输入 |
| [负槽位](components/public-contracts/protocol/fixtures/invalid/inventory-view-negative-slot.json) | 将异常槽位直接当数组索引 |
| [缺失必填字段](components/public-contracts/protocol/fixtures/invalid/missing-required-request.json) | 靠默认值掩盖输入不完整 |

### 把适配结果交给下一位开发者

建议在适配仓库附上这份记录，分别填写“已构建”“已注册”“实机调用成功”。要接入开发助手时，让它从[公开接入 Skill](skills/bridge-mod-integration/SKILL.md)开始阅读，保留整个仓库的相对目录。

~~~text
Minecraft / loader / Java
Base Bridge JAR / target mod / add-on version
SDK revision / build command / artifact SHA-256
Registration hook / capability ID / version
Expected fields and units / sanitized observed result
Denied / cancelled / world changed / disconnected
Known limitations / license / reproduction steps
~~~

[构建说明](components/public-contracts/docs/BUILD.zh-CN.md) · [运行时职责](components/public-contracts/docs/INTEGRATION.zh-CN.md) · [协议导航](components/public-contracts/docs/PROTOCOL.zh-CN.md) · [MIT 范围](components/public-contracts/LICENSE) · [第三方依赖](components/public-contracts/THIRD-PARTY-NOTICES.md)

MIT 覆盖组件目录内选定的自有代码与文档。客户端、基础 Bridge、第三方模组、知识内容、语音模型和音色分别核对分发条件。

<a id="fix"></a>

## 出问题时，先找最小复现

| 现象 | 先做一次小检查 |
|---|---|
| 第一句都发不出去 | 用普通文字测试模型地址、模型名和凭据，先不调用游戏 |
| 有答案却没有出处 | 检查知识来源是否启用，用原名和章节标题重试 |
| 看不到实例 | 核对启动器的实际实例目录和加载器，进世界后看连接诊断 |
| 已配对但不能查 | 检查世界就绪、模型数据许可和工具开关 |
| 配方浏览器能看，助手查不到 | 检查 JEI 或 REI 本体与附属，记录配方 ID 和来源 |
| 女仆列表为空 | 靠近目标，确认实体已加载、实例正确且已允许观测 |
| 试听正常但回复无声 | 检查自动朗读、静音、输出设备和当前角色已保存的音色 |
| 酒馆找不到工具 | 核对浏览器来源、单人聊天、扩展状态和模型函数调用 |
| 计算工具失联 | 检查目录是否移动，从新位置重新导入 JSON |

### 升级和撤回

- 旧版 0.2.71 使用 `client/data`。跨格式迁移待确认。完整备份后把新版解压到独立空目录，避免改名混用数据库。
- 已使用 `client/data-avalonia` 的便携版，退出客户端和相关服务，备份整个旧目录。保持同一用户和原绝对路径，首次启动前复制完整数据目录及隐藏文件。
- 更新 compat 时移走旧 cultivation 和 mekanism 独立附属，保留目标模组本体。每个组件只留一个版本。回退时同时恢复原客户端、数据与匹配的模组备份。
- 先撤销不再使用的授权，再移除对应服务。仅断开连接会保留信任。确实要清除游戏端持久信任时，确认影响范围后再使用 `/miaxiontrust clear`。

[提交问题](https://github.com/Kronos0523/MiAxion/issues)时可附一条脱敏问答和预期结果。不要上传完整数据目录、会话数据库、访问密钥、临时链接或配对令牌。
## 下一步计划

- **减少查错和重复查找。** 继续测试同名物品、替代材料、配方解锁和实际制作条件，让玩家更容易看清还缺什么。
- **缩短第一次使用的等待。** 继续优化语音冷启动、试听和角色切换，复测真实游戏中女仆重连后的绑定状态。
- **扩大实机验证。** 按玩家反馈补测不同加载器、整合包和模型组合，优先处理能复现的资料缺口与工具调用问题。

反馈时请附整合包版本、加载器、模型、原问题和实际结果，截图请遮住密钥及配对信息。

[开发接入](docs/BRIDGE-DEVELOPMENT.zh-CN.md) · [爱发电支持](https://afdian.com/a/MiAxion)

公开源码范围包括选定的 SDK、协议和示例。完整客户端与基础 Bridge 以发行包提供。
