![MiAxion](images/banner.png)

![TEST 0.3.0](images/build.svg) ![WINDOWS x64](images/os.svg) ![BRIDGE 5 platforms](images/bridge.svg) ![KNOWLEDGE 7 collections](images/packs.svg)

**[简体中文](README.zh-CN.md)** · [Downloads](https://github.com/Kronos0523/MiAxion/releases/tag/v0.3.0) · [Installation guide in Chinese](docs/QUICKSTART.zh-CN.md) · [Report an issue](https://github.com/Kronos0523/MiAxion/issues)

An AI assistant for modded Minecraft. Ask about modpack guides, check recipes against your inventory, and talk to in-game characters by voice.

**[Download 0.3.0 beta · Windows x64](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/MiAxion-0.3.0-test-win-x64.zip)** · [Package guide](docs/DOWNLOADS.zh-CN.md) · [Upgrade guide](docs/UPGRADE.zh-CN.md) · [SHA-256](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/SHA256SUMS.txt)

[Bridge & add-ons](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/MiAXion-JAR-collection.zip) · [SillyTavern](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/sillytavern-miaxion-0.3.0.zip) · [Factory Flow MCP](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/factory-flow-mcp-0.2.1-win-x64.zip)

“What am I missing for this potion?” Look up the recipe in a knowledge pack, then check your character’s stats and inventory in a connected game. Follow up without repeating the item name. Live data depends on the installed adapters and permissions.

| What you want to do | Add to the desktop client |
|---|---|
| Ask follow-up questions about a guide | Import one matching knowledge collection as a ZIP |
| Check inventory, recipes or machine status | Matching Bridge plus JEI, REI or compat as needed |
| Talk to a maid by voice | Forge 1.20.1 Bridge, Touhou Little Maid, its adapter and a speech pack |
| Ask about your game in SillyTavern | Paired game, tavern extension and a tool-capable model |
| Calculate factory throughput | Local Factory Flow MCP plus recipe and machine details |

**Try it**　After configuring a model, ask “How do I give two characters different voices?” The assistant can search the built-in manual. Once paired and in a world, ask “What am I holding?” to check the connection.

## Gameplay clips

Earlier builds, recorded in Chinese. Some clips are sped up.

**“Would a 1×1 boiler work too?”** A follow-up while building a Create steam boiler.

![Follow-up about boiler size](images/boiler.webp)

**“Check my inventory and write a headline.”** Aya turns the player’s gear and supplies into a news story.

![Aya reports on the inventory](images/reporter.webp)

<details>
<summary>Watch a voice command open the waypoint menu</summary>

![Open waypoints by voice](images/waypoints.webp)

</details>

## What’s new in the 0.3.0 test build

### Follow a question from the guide into the game

Import a knowledge collection as a ZIP. Updated chapter search and links between entries help you explore long guides and distinguish items with similar names. In a supported cultivation pack, you can look up alchemy requirements, then check your character’s current stats against them.

Connect Minecraft to ask about structures, machine status, recipes and item uses. Available data depends on the loader, installed mods and server permissions.

### Give each character a voice

Preview a voice, save it with a character and link the character to a maid in a paired game. You can return from voice management to your draft and see when the engine is preparing, synthesizing or playing audio. Voice commands can also trigger supported spells when the required add-ons, equipment and permissions are in place.

### Choose your extensions

- **Minecraft Bridge** ships 15 JARs across Forge 1.20.1, Fabric 1.20.1 and 1.21.1, and NeoForge 1.21.1 and 26.3. Install one matching Bridge and the add-ons you need. Check the upgrade guide before replacing older cultivation or Mekanism adapters with compat.
- **SillyTavern** brings authorized read-only game queries into single-character chats using your existing model and character. The model must support function calling.
- **Factory Flow MCP** calculates theoretical throughput locally from recipe quantities, cycle times and machine counts. Actual output depends on power, supply and bottlenecks.

![SillyTavern and external agent settings](images/tavern.png)

Search the built-in 12-chapter offline manual to jump to a setting, or ask the assistant to look it up. You control pairing, data sharing and actions separately.

## Highlights from recent tests

### 01 · How many tokens does one gameplay question use?

**MiAxion 0.2.322 averaged 97,196 tokens per question** across ten Minecraft questions, each in a fresh chat. This includes input, cached reads and output across every model call for inventory checks, reference searches and recipe lookups.

<details>
<summary>Compare published usage across different workloads</summary>

| Agent | Mean token usage | Workload |
|---|---:|---|
| **MiAxion 0.2.322** | **97,196 / question** | 10 questions in a Forge 1.20.1 cultivation modpack |
| Pi | 558,885 / task | 30 cross-app MCP tasks |
| Codex | 664,772 / task | Same MCP suite |
| OpenCode | 692,195 / task | Same MCP suite |
| Claude Code | 741,659 / task | Same MCP suite |

[Tensorlake](https://www.tensorlake.ai/blog/best-ai-coding-agents-2026) tested the last four agents with DeepSeek V4 Flash. The workloads, tools and measurement environments differ, so the figures provide scale only. Pricing and cache rates affect actual costs.

</details>

### 02 · Switch maids and pick up the right conversation, in the right voice

In 0.2.327, we tested controlled maid entities with two real voice samples. All 12 switches across a restart matched the intended character, chat and voice.

| Choose a voice | Link the character to a maid |
|---|---|
| ![Voice](images/voice.png) | ![Maid](images/maid.png) |

*The settings and library screenshots are from test build 0.2.327.*

### 03 · One ZIP per collection

The cultivation collection brings in 151 packs in one import. All seven collections imported and rebuilt their indexes in separate empty libraries using the 0.3.0 Windows client backend. In-game recipes and state depend on your installed mods.

![Import a knowledge pack](images/knowledge.png)

### What happens when the recipe book draws a blank?

In a test about crafting 骸骨骨粉, searching the recipe book by name returned no matches. MiAxion looked up the output item, found three recipes yielding **64, 9 and 3 units**, then checked their IDs. The player had unlocked none of them.

The assistant also suggested manual crafting was possible. The test confirmed only the unlock flags. Manual crafting still needs an in-game check.

## Get started

Extract [MiAxion-0.3.0-test-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/MiAxion-0.3.0-test-win-x64.zip) and run `MiAxion/client/MiAxion.exe`. Back up your installation before upgrading. Migration from legacy `client/data` is unverified. Configure your own model service. Providers may charge for requests and receive retrieved passages.

<details>
<summary>Legacy knowledge downloads (0.2.0 / 0.2.71)</summary>

[Chapter of Yuusha 3](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.71/chapter-of-yuusha-3.zip) · [knowledge-packs](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/knowledge-packs.zip) · [atm10](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/atm10.zip) · [bmc2](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/bmc2.zip) · [Create-Delight-Remake](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/Create-Delight-Remake.zip) · [minecraft_zh](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/minecraft_zh.zip) · [minecraft_en](https://github.com/Kronos0523/MiAxion/releases/download/v0.2.0/minecraft_en.zip)

</details>

### 0.3.0 R2 knowledge downloads

| ZIP | Packs |
|---|---:|
| [atm10.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/atm10.zip) | 216 |
| [bmc2.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/bmc2.zip) | 306 |
| [Chapter-of-Yuusha-3.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Chapter-of-Yuusha-3.zip) | 260 |
| [Create-Delight-Remake.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Create-Delight-Remake.zip) | 319 |
| [minecraft_en.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/minecraft_en.zip) | 8 |
| [minecraft_zh.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/minecraft_zh.zip) | 14 |
| [七七和小翔修仙世界 · Qiqi-Xiaoxiang-Xiuxian-0.3.377.40.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/Qiqi-Xiaoxiang-Xiuxian-0.3.377.40.zip) | 151 |

Gear Feast uses the filename `Create-Delight-Remake.zip`. The seven collections contain 1,274 entries including overlaps. The eight English vanilla volumes retain their original text, evidence and vectors, with updated chapter search hints and indexes.

[Speech packs 1.0.0](https://pan.baidu.com/s/1Attd0pmh-a8Bm9AV95nrvg?pwd=9999) · Code **9999**. Balanced includes a voice. High Quality requires a [compatible voice pack](https://www.yuque.com/baicaigongchang1145haoyuangong/ib3g1e/nwnaga50cazb2v93). Follow each creator’s license and support them on their original page.

## What we plan to work on next

- Improve lookups for similar item names, alternative ingredients and the difference between unlocking a recipe and meeting its crafting requirements.
- Reduce voice cold-start time and verify maid bindings after reconnecting to a live game.
- Test more loader, modpack and model combinations based on player reports, prioritizing reproducible gaps in sources and tool calls.

When reporting an issue, include your modpack version, loader, model, question and actual result. Redact credentials and pairing details.

[Developer integration](https://github.com/Kronos0523/MiAxion/blob/main/docs/BRIDGE-DEVELOPMENT.zh-CN.md) · [Support on Afdian](https://afdian.com/a/MiAxion)

Selected SDK, protocol and sample code is public. The full client and base Bridge are distributed as binaries.
