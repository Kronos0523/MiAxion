![MiAxion](images/banner.png)

![TEST 0.3.14](images/build.svg) ![WINDOWS x64](images/os.svg) ![BRIDGE 5 platforms](images/bridge.svg) ![KNOWLEDGE 7 collections](images/packs.svg)

**[简体中文](README.zh-CN.md)** · [Downloads](https://github.com/Kronos0523/MiAxion/releases/tag/v0.3.14) · [Installation guide in Chinese](docs/QUICKSTART.zh-CN.md) · [Report an issue](https://github.com/Kronos0523/MiAxion/issues)

An AI assistant for modded Minecraft. Ask about modpack guides, check recipes against your inventory, and talk to in-game characters by voice.

[Try it in game](#play) · [Loader matrix](#mods) · [Characters & speech](#voices) · [External tools](#tools) · [Build an add-on](#dev) · [Protocol examples](#wire) · [Troubleshooting](#fix)

**[Download 0.3.14 beta · Windows x64](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAxion-0.3.14-test-win-x64.zip)** · [Package guide](docs/DOWNLOADS.zh-CN.md) · [Upgrade guide](docs/UPGRADE.zh-CN.md) · [SHA-256](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/SHA256SUMS.txt)

**Upgrading from 0.3.12** Close the client and game. Back up the installation, data and mods. Replace the matching base Bridge. On Forge 1.20.1 replace optional Maid and DangoMusic adapters with 0.1.12 and 0.1.2 respectively. Keep speech packs 1.0.0.

**After an interruption**　Check restored drafts and pending replies. Recovery depends on saving being enabled and valid local records. Check data and retry reading before rebuilding. Rebuilding starts an empty database. Restore lost content from a good backup or reimport it.

Forge 1.20.1 only · [Standalone base JAR](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-Bridge-mc1.20.1-forge-0.1.72-all.jar). Skip this file if using the collection.

Game chat reading is off by default. In Tools & Extensions → Action catalog, load the catalog and select public chat or local single-player system messages. Check model permissions before sharing names or messages. Plugins may mislabel channels.

Use the current checksums for SillyTavern. Factory Flow and knowledge packs · [0.3.0 checksums](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/SHA256SUMS.txt)

[Bridge & add-ons](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-JAR-collection.zip) · [SillyTavern](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/sillytavern-miaxion.zip) · [Factory Flow MCP](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.0/factory-flow-mcp-0.2.1-win-x64.zip)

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

**Watch a voice command open the waypoint menu**

![Open waypoints by voice](images/waypoints.webp)



<a id="play"></a>

## A playthrough in questions

These are prompts to try, with a way to check each answer. Start with text. Once that works, switch to speech so you can tell a misheard name from a missing source or a disconnected game.

### 01　The quest book starts in a language you don’t read

> Translate this quest into English. Keep the original item names. What must I hand in and what’s just a hint?

1. Paste one quest with its counts, units and chapter. If your instance exposes quests, ask for active entries and pick one.
2. Follow up with “Give me just the first step and a name I can search in the recipe browser.” Use the original name to catch translation collisions.
3. Check detection, hand-in and reward collection in the quest book. The game decides completion.

### 02　The wiki is right for a different pack

> How do I craft a mechanical press in this pack? Separate the guide’s instructions from the recipe returned by my game.

- Enable the matching collection. Ask for the purpose, prerequisites and source. Open the citation and check for version or machine restrictions.
- Narrow the search to a mod and an item ID such as `create:mechanical_press`. Localized names can refer to different registry entries.
- Ask for recipes by output. Compare source, workstation, inputs and yield. When you get descriptive text alone, cross-check it in JEI or REI.
- Ask “For the second recipe, what am I missing for two machines?” Compare batch yield and inventory counts side by side.

### 03　Keep the boiler conversation going

| Turn | Try asking | Check in game |
|---|---|---|
| Structure | What is the smallest boiler? Explain tanks and heat separately. | Mod version and dimensions |
| Limit | Will a 1×1 work? Where is that limit documented? | Width, height and volume in the cited section |
| Water | If only the water supply changes, why might it stop? | Pump rotation, direction and pipes |
| Retest | I swapped the pump. What single check should I do next? | Change one variable at a time |

After switching saves, restate the mod and goal or start a new conversation. Machine readings in an older reply can be stale.

### 04　Orient yourself before looking for a structure

> Which dimension am I in? Can you identify the structure I’m standing in? Then look for another one nearby.

Check world context first. If you only get the dimension, leave the current structure unknown. Resolve the name to a registry ID before locating it. A nearby match alone cannot establish that you are inside its bounds.

Range, server permissions and available world data can all affect a search. Check dimension and target before widening it.

### 05　Find the stalled machine

> Check loaded machines nearby. Which ones report progress and which have no readings?

1. Stand beside a working Mekanism machine. Open its UI and note the progress.
2. Confirm the matching compat adapter is available. Ask about one machine, then nearby machines of the same type.
3. Check again after a processing cycle. Distinguish a missing value, a zero reading and an unchanged value.
4. Inspect power, inputs, output slots and redstone controls. A single progress sample cannot establish the cause.

### 06　What can I do with this stack?

> Identify my main-hand item and look up recipes that consume it. Pick three useful options for my current stage.

- “How do I make coal?” searches outputs. “What uses coal?” searches inputs. Split them to spot a reversed lookup.
- Group alternatives by slot. When any one plank works, the shopping list should not require every plank type.
- Player inventory, nearby containers and remote storage have different scopes. Ask which were checked and leave the rest unknown.

### 07　Give your reporter something real to write about

> Write a headline using only the equipment and inventory you just saw. On a separate line, list the three items you used.

Change one piece of equipment, request a fresh read and ask for a second edition. The item list makes it easy to spot a reply based on old chat history. Check what you are comfortable showing before streaming.

### 08　A first question for each collection

| Collection | Start here | Follow up |
|---|---|---|
| ATM10 | Which mods do I need for this machine? | Check its recipe by item ID |
| BMC2 | Which mod adds this structure? | Look for dimension and generation rules |
| Chapter of Yuusha 3 | What do I turn in here? | Paste the quest and distinguish submission from possession |
| Create Delight Remake | What starts this production chain? | Identify inputs, outputs and the next machine |
| Qiqi & Xiaoxiang | What are the conditions for this pill? | Separate character, device and ingredient requirements |
| Vanilla Chinese | Which enchantments can coexist? | Check conflicts for your version |
| Vanilla English | Explain the entry while retaining English item names. | Search the original terms in the English source |

These prompts are search strategies. If no source turns up, try an entry name, chapter heading or exact phrase. Import checks establish readability. Source coverage and game integration need their own checks.
## What’s new in the 0.3.0 test build

### Follow a question from the guide into the game

Import a knowledge collection as a ZIP. Updated chapter search and links between entries help you explore long guides and distinguish items with similar names. In a supported cultivation pack, you can look up alchemy requirements, then check your character’s current stats against them.

Connect Minecraft to ask about structures, machine status, recipes and item uses. Available data depends on the loader, installed mods and server permissions.

### Give each character a voice

Preview a voice, save it with a character and link the character to a maid in a paired game. You can return from voice management to your draft and see when the engine is preparing, synthesizing or playing audio. Voice commands can also trigger supported spells when the required add-ons, equipment and permissions are in place.

### Choose your extensions

- **Minecraft Bridge** ships 16 JARs across Forge 1.20.1, Fabric 1.20.1 and 1.21.1, and NeoForge 1.21.1 and 26.3. Install one matching Bridge and the add-ons you need. Check the upgrade guide before replacing older cultivation or Mekanism adapters with compat.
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

See the character setup walkthrough below for both screens.

*The settings and library screenshots are from test build 0.2.327.*

### 03 · One ZIP per collection

The cultivation collection brings in 151 packs in one import. All seven collections imported and rebuilt their indexes in separate empty libraries using the 0.3.0 Windows client backend. In-game recipes and state depend on your installed mods.

![Import a knowledge pack](images/knowledge.png)

### What happens when the recipe book draws a blank?

In a test about crafting 骸骨骨粉, searching the recipe book by name returned no matches. MiAxion looked up the output item, found three recipes yielding **64, 9 and 3 units**, then checked their IDs. The player had unlocked none of them.

The assistant also suggested manual crafting was possible. The test confirmed only the unlock flags. Manual crafting still needs an in-game check.

## Get started

Extract [MiAxion-0.3.14-test-win-x64.zip](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAxion-0.3.14-test-win-x64.zip) and run `MiAxion/client/MiAxion.exe`. Back up your installation before upgrading. Migration from legacy `client/data` is unverified. Configure your own model service. Providers may charge for requests and receive retrieved passages.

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


<a id="mods"></a>

## Match one instance to one set of files

Check the Minecraft version, loader and instance folder in your launcher. Close the game, extract the [JAR collection](https://github.com/Kronos0523/MiAxion/releases/download/v0.3.14/MiAXion-JAR-collection.zip) and open one matching folder under `mods`. Copy one JAR from `base` and selected JARs from `addons` into that game client’s `mods` directory. Install the target mods and dependencies separately.

| Folder | Java | Loader and API | Recipe browser |
|---|---:|---|---|
| mc-1.20.1-forge | 17 | Forge ≥47.2, <48 | JEI 15 |
| mc-1.20.1-fabric | 17 | Loader ≥0.16.14, Fabric API ≥0.92.7+1.20.1 | REI 12 |
| mc-1.21.1-fabric | 21 | Loader ≥0.16.14, Fabric API ≥0.116.1+1.21.1 | JEI 19 |
| mc-1.21.1-neoforge | 21 | NeoForge ≥21.1.238, <21.2 | JEI 19 |
| mc-26.3-neoforge | 25 | NeoForge ≥26.3.0.92, <26.4 | JEI 31 |

### Pick one base JAR by filename

| File in archive | Purpose |
|---|---|
| `MiAXion-Bridge-mc1.20.1-fabric-0.1.42.jar` | Base connection and pairing |
| `MiAXion-Addon-rei-mc1.20.1-fabric-0.1.16.jar` | REI recipes and uses |
| `MiAXion-Bridge-mc1.20.1-forge-0.1.72-all.jar` | Base connection and pairing |
| `MiAXion-Addon-compat-mc1.20.1-forge-0.1.4.jar` | Xiaoxiang cultivation and Mekanism |
| `MiAXion-Addon-jei-mc1.20.1-forge-0.1.9.jar` | JEI recipes and uses |
| `MiAXion-Addon-touhou-maid-mc1.20.1-forge-0.1.12.jar` | Touhou Little Maid 1.5.x entities |
| `MiAXion-Addon-dangomusic-mc1.20.1-forge-0.1.2.jar` | DangoMusic 1.7.5 local playback controls |
| `MiAXion-Bridge-mc1.21.1-fabric-0.1.40.jar` | Base connection and pairing |
| `MiAXion-Addon-jei-mc1.21.1-fabric-0.1.6.jar` | JEI recipes and uses |
| `MiAXion-Bridge-mc1.21.1-neoforge-0.1.45.jar` | Base connection and pairing |
| `MiAXion-Addon-ars-nouveau-mc1.21.1-neoforge-0.1.3.jar` | Ars Nouveau spell pages |
| `MiAXion-Addon-compat-mc1.21.1-neoforge-0.1.4.jar` | Mekanism |
| `MiAXion-Addon-irons-spellbooks-mc1.21.1-neoforge-0.1.5.jar` | Iron’s Spells ’n Spellbooks actions |
| `MiAXion-Addon-jei-mc1.21.1-neoforge-0.1.13.jar` | JEI recipes and uses |
| `MiAXion-Bridge-mc26.3-neoforge-0.1.28.jar` | Base connection and pairing |
| `MiAXion-Addon-jei-mc26.3-neoforge-0.1.7.jar` | JEI recipes and uses |

### Four checks for the first connection

1. **Discovery.** Enter a world and find the running instance under Connections. With several games open, verify the version and world.
2. **Pairing.** Initiate pairing on the desktop, review it in game and wait for both a connection and a ready world.
3. **Scope.** Review available tools and the data allowed for your model under Tools & Extensions. Keep actions disabled for a read test.
4. **Freshness.** Hold a torch, ask what you are holding, switch to stone and request a fresh read. Check both answers before trying inventory and recipes.

### Voice casting starts with the available actions

- **Iron’s Spells ’n Spellbooks.** Install the mod and matching add-on on NeoForge 1.21.1. Confirm manual casting works first. Accessory support depends on Curios and your equipment.
- **Ars Nouveau.** On the same platform, install the mod and its add-on. Check the available spell pages and recheck after switching spell books.
- **Phrase.** Pick a distinctive short phrase for one action. Check recognition and the selected target before granting execution.
- **Test.** Try once in a safe setting and compare the receipt with the game. Check cooldowns, equipment and permission before trying again.

<a id="voices"></a>

## From a voice preview to two distinct companions

### Step 1　Choose a speech layout

| Goal | Import order |
|---|---|
| One tier | Import its `independent` ZIP |
| Multiple tiers | Import `shared-base` first, then matching `pack-extension` files |
| Existing 1.0.0 install | Preview a voice and keep a working setup |

Keep the layouts separate. In Settings → Speech → Manage speech packs, import the runtime and choose the local tier. Runtime ZIPs, reference recordings and voice packs have separate import paths.

### Step 2　Test speech on its own

Start with the default Balanced voice. For High Quality, import a compatible voice pack under Voice & Read-aloud. Initial preparation can take tens of seconds. Watch preparation, synthesis and playback separately.

### Step 3　Save the voice on the character

Open Settings → Personalization → Characters, voices & world books. Edit a character and choose a specific voice for preview. Global inheritance has no separate preview. After managing voices, return to the character, select one and save.

![voice · 0.2.327](images/voice.png)

### Step 4　Bind a loaded maid

Use Forge 1.20.1 with Touhou Little Maid 1.5.x and the matching adapter. Pair the game, approach the entity, refresh the entity list and link a saved character. Double-check entities with identical names.

Tell A to bring wood home and B to take torches mining. Switch back to A and check the selected partner, history and voice. Recheck after rejoining the world. Unlink the entity separately to change partners.

![maid · 0.2.327](images/maid.png)

<a id="tools"></a>

## Two ways to extend a session

### Let SillyTavern read game state

SillyTavern keeps its model, characters and chat history. The bundled guide targets SillyTavern 1.20.2. Check pairing and enter a world in MiAxion first.

1. Put the entire `sillytavern-miaxion` folder under `data/<user>/extensions/`. Its first level should contain `manifest.json`.
2. Refresh Tavern, enable the extension and turn on function calling in a one-on-one chat with a compatible model.
3. In Tools & Extensions, turn off the selected-only filter and find SillyTavern. Enter your actual browser origin such as `http://127.0.0.1:8000` without a path or trailing slash.
4. Check the instance and read scope, start the service and approve it. Bind with the same browser profile, then ask about your main hand. Keep temporary links private.
5. Tool results may reach the Tavern model. Rebind when switching browsers. Revoke access to remove the binding. Disconnecting preserves permission.

### Give MiAxion a local production calculator

Extract all of Factory Flow MCP 0.2.1 with its bundled runtime. Under Tools & Extensions → External services → Add service, select `factory-flow-mcp/mcp.windows.json`. Review the executable path, import, connect and authorize. Check for the production calculation tool.

> Each cycle uses 3 inputs and produces 2 outputs in 5 seconds. How much supply do three machines need per minute? What if I can only deliver 72 inputs?

| Hand check | Full supply | Supply-limited steady state |
|---|---:|---:|
| Cycles per minute | 3 × 60 ÷ 5 = 36 | 72 ÷ 3 = 24 |
| Inputs per minute | 108 | 72 |
| Outputs per minute | 72 | 48 |

This assumes no buffers, random yields or downtime. The calculator works on supplied parameters and has no save access. Check the tool receipt to verify a call happened. Reimport after moving its folder.

<a id="dev"></a>

## Build an integration for your mod

**Pick the smallest integration that answers the question.** For machine progress, start with a read-only capability. To make recipes searchable, implement a recipe provider. Keep anything that changes game state in a separately authorized action adapter.

| Goal | Start with | First check |
|---|---|---|
| Read one value | [ExtensionCapability](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ExtensionCapability.java) | Return only the promised fields |
| Look up recipes and uses | [RecipeProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProvider.java) | Test both directions for one item |
| Inspect browser terminology | [TerminologyBrowserProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/neoforge/api/TerminologyBrowserProvider.java) | Compare focused and unfocused states |
| Trigger a specific action | [ClientActionAdapter](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionAdapter.java) | Check denial before granting access |
| Build a protocol consumer | [Protocol directory](components/public-contracts/protocol/) | Validate a request and response offline |
| Port to another loader | [Porting prerequisites](docs/BRIDGE-DEVELOPMENT.zh-CN.md) | Establish access to the host and a target revision |

### Know which revision you are building against

**The public code is still the first release snapshot.** The 0.3.14 client uses the 0.3.14 Bridge collection. The [SDK sources](components/public-contracts/src/mod/bridge-extension-api/) map to `3aa5af2b` in the [source manifest](components/public-contracts/docs/source-map.json). All five 0.3.12 base JARs contain `ClientActionAudioOutput`, `ContainerStockSource` and `RecipeWorkstations`. The published SDK lacks these types. Avoid depending on them for now. Matching names still require signature and runtime checks.

| Identifier | Where it applies |
|---|---|
| `bridge-extension-api-0.1.0.jar` | Aggregate compile-time SDK, Java 17 bytecode |
| `miaxion-bridge-action-api-1.2.0.jar` | Action subset |
| `miaxion-bridge-recipe-api-0.1.9.jar` | Recipe subset |
| `BridgeExtension.API_MAJOR = 1` | Read-only SPI registration |
| `1.0` | Example capability version, tracked separately from the envelope |
| `0.1.45` | Bundled NeoForge 1.21.1 base Bridge |

### 1　Build from a clean checkout

Use JDK 21 and the checked-in Gradle wrapper. Start at the repository root. This sequence includes both protocol suites. The C# steps require .NET SDK 10.0.302 or a compatible version allowed by `global.json`. Skip the two dotnet commands for an add-on-only build. The first build needs dependency downloads.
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

- On Windows use `gradlew.bat` at the corresponding path. The example is a separate Gradle project. Run the last command from its directory.
- Find the SDK in `components/public-contracts/src/mod/bridge-extension-api/build/libs/`. The example uses the aggregate JAR there by default. Override with `-PsdkJar=/absolute/path/bridge-extension-api-0.1.0.jar`.
- Inspect the [sample build](components/public-contracts/examples/neoforge-1.21.1-readonly/build.gradle). Use `compileOnly` and supply Jackson at compile time for interfaces exposing `JsonNode`. Bridge supplies the runtime API. Inspect the output for duplicate API, Jackson, game or host classes.
- Install the mod from the example’s `build/libs` and the matching base Bridge in a test instance. Leave SDK, consumer and test JARs in the build tree.

The [historical validation record](components/public-contracts/docs/VALIDATION.zh-CN.md) covers the standalone Linux build, Java 336/336 and C# 265/265. Windows standalone builds and in-game registration and invocation on the current host remain unverified.

### 2　Read the block under the player

The [complete Java file](components/public-contracts/examples/neoforge-1.21.1-readonly/src/main/java/dev/miaxion/extension/example/StandingBlockExtension.java) targets NeoForge 21.1.238 and Minecraft 1.21.1. It reads one block below the player’s block position. Start on a full stone block. Slabs and airborne players make the coordinate rule more visible.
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

**Five edits for your own probe**

1. Match the sender ID across mod metadata, `@Mod` and [BridgeExtension](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/BridgeExtension.java). Keep `miaxion_bridge` as the recipient.
2. Use your namespace, for example `yourmod:machine_progress`. Maintain the description, inputs, output fields and version together.
3. Start with no arguments and the current target. Specify output fields, units, limits and bounds. Distinguish no target from zero progress.
4. Run [ExtensionHandler](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ExtensionHandler.java) on the declared thread. Check [ExtensionInvocation](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/extension/api/ExtensionInvocation.java) before and after reading. Require a loaded chunk and avoid unrelated container access.
5. The example allows 1,000 ms and 1,024 bytes. Size your own budget deliberately. Discard stale results on cancellation, timeout or world change.

### 3　Verify registration and invocation

Check `capabilities.list` for host operations, then inspect `extensions.list`. Read the capability ID, version and `catalogRevision` from the catalog for the same world. This is only the `extensions.call` payload. Replace the revision with the value returned for that session.

~~~json
{
  "capabilityId": "miaxion_extension_example:standing_block",
  "capabilityVersion": "1.0",
  "catalogRevision": "<from extensions.list>",
  "arguments": {}
}
~~~

Expected success payload when the sampled block is stone. Compare the registry ID with the game.

~~~json
{"status":"SUCCESS","data":{"blockId":"minecraft:stone"}}
~~~

The [offline fixture](components/public-contracts/protocol/fixtures/valid/extensions-call-request.json) uses `example:standing_block`. The actual mod uses `miaxion_extension_example:standing_block`. The handler returns just the `blockId` object. The host wraps it with status.

| `extensions.call` status | First check |
|---|---|
| `UNAVAILABLE` / `DEPENDENCY_MISSING` | Target availability and installed dependencies |
| `UNSUPPORTED_VERSION` | Compare capability versions again |
| `INVALID_ARGUMENTS` | Validate input and remove extra arguments |
| `AUTHORITY_CHANGED` | Discard stale catalog and check world and grants |
| `RATE_LIMITED` | Reduce request frequency |
| `TIMED_OUT` / `CANCELLED` | Inspect deadline and context |
| `EXECUTION_FAILED` | Isolate one target and check thread and state |
| `UNSUPPORTED_RESULT` / `RESULT_TOO_LARGE` | Validate output shape and serialized byte count |

The [response contract](components/public-contracts/protocol/schema/extensions.schema.json) requires `data` to be `null` on failure. Surface the failure and keep previous readings separate.

### 4　Find the registration hook for your loader

| Target | Entry point | Hook and limits |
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

These are source-level hooks. Verify host discovery on each target. Build and test separately for the two NeoForge game versions.

### 5　Implement both directions of a recipe lookup

Suppose your mod grinds ore into dust using either of two grinding balls. Use this one recipe as a test case.

1. **Register once.** Supply [RecipeProvider](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProvider.java) via the matching registrar. Report `status()` and operation-specific `readiness()`. Distinguish an unavailable world from an empty result.
2. **Output lookup.** Match the dust ID against outputs in `query`. Honor `preferredRecipeId` when supplied.
3. **Uses lookup.** Match inputs and catalysts in `uses`. Put both grinding balls in one [RecipeSlotCandidate](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeSlotCandidate.java) as alternatives and test both IDs.
4. **Preserve identity.** [RecipeQuery](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeQuery.java) distinguishes `item`, `subset-components` and `exact-components`. Test a similar item whose components differ.
5. **Preserve resource kinds.** `item`, `fluid`, `chemical`, `energy` and `custom` may share IDs. Keep type UIDs, units and unknown amounts intact. Opt into `supportsTypedResources()` only with mixed-slot support.
6. **Page safely.** Check `sourcePageSize` and `afterSourceKey` with [RecipeSourcePageCollector](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeSourcePageCollector.java). Override `sourceGeneration()` only if every reload advances the generation. Otherwise keep `-1`.
7. **Report gaps.** Retain partial coverage through [RecipeProviderDiagnostics](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProviderDiagnostics.java) and [RecipeProviderResult](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/RecipeProviderResult.java). Only opt into `ingredients` with [IngredientDirectoryQuery](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/recipe/api/IngredientDirectoryQuery.java) when native directory lookup works.

### 6　Test denial before dispatch

- Declare stable IDs with [ClientActionRegistration](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionRegistration.java). Organize fields with [ClientActionConfiguration](components/public-contracts/src/mod/bridge-extension-api/src/main/java/dev/miaxion/bridge/action/api/ClientActionConfiguration.java). Keep translated labels separate from identifiers.
- Check conditions in `availability(actionId)`. After the host verifies its dedicated grant, `dispatch(actionId)` fires once. Avoid queues, held-key simulation, broadcast input and automatic retries.
- In an isolated save, test denial, authorized use, an equipment swap, revocation and world re-entry. Record availability, receipt and observed action count each time.
<a id="wire"></a>

## Protocol lab, one exchange at a time

These offline examples come from the public snapshot. Open an action for the request and the field list for its response. The excerpts show selected payload fields. See the linked files and schemas for complete objects, nullability, errors and bounds. Never replay fixture credentials or timestamps against a live game.

**Suggested reading order**

1. [Discovery v1](components/public-contracts/protocol/schema/discovery.schema.json) and [v2](components/public-contracts/protocol/schema/discovery-v2.schema.json). Identify the instance and process lifetime before reusing any state across restarts.
2. [Envelope](components/public-contracts/protocol/schema/request-envelope.schema.json) and [common types](components/public-contracts/protocol/schema/common.schema.json). Check `protocolVersion`, `requestId`, UTC timestamps and deadline before dispatch.
3. [Request variants](components/public-contracts/protocol/schema/request.schema.json) and [responses](components/public-contracts/protocol/schema/response.schema.json). Validate payloads by `action` and correlate by request ID. Handle envelope errors before interpreting application status.
4. [Runtime limits](components/public-contracts/protocol/runtime-limits.json). Use one resource for Java and C#. Treat schema URIs as identifiers and resolve references locally.
### Session and capability discovery

Check readiness before enumerating tools. Cancel by the original request ID. Verify revocation separately.

- [`health.ping`](components/public-contracts/protocol/fixtures/valid/health-ping-request.json) → [`nonce, gameReady, protocolVersion`](components/public-contracts/protocol/fixtures/valid/health-ping-response.json)
  - Input excerpt　`{"nonce": "fixed-nonce"}`
  - Response shape　`nonce` string · `gameReady` boolean · `protocolVersion` string

- [`capabilities.list`](components/public-contracts/protocol/fixtures/valid/capabilities-list-request.json) → [`capabilities`](components/public-contracts/protocol/fixtures/valid/capabilities-list-response.json)
  - Input excerpt　`{}`
  - Response shape　`capabilities` array

- [`extensions.list`](components/public-contracts/protocol/fixtures/valid/extensions-list-request.json) → [`worldScope, catalogRevision, capabilities, nextCursor`](components/public-contracts/protocol/fixtures/valid/extensions-list-response.json)
  - Input excerpt　`{"cursor": null, "catalogRevision": null}`
  - Response shape　`worldScope` string · `catalogRevision` string · `capabilities` array · `nextCursor` string

- [`extensions.call`](components/public-contracts/protocol/fixtures/valid/extensions-call-request.json) → [`status, data`](components/public-contracts/protocol/fixtures/valid/extensions-call-response.json)
  - Input excerpt　`{"capabilityId": "example:standing_block", "capabilityVersion": "1.0", "catalogRevision": "catalog-1", "arguments": {}}`
  - Response shape　`status` string · `data` object

- [`request.cancel`](components/public-contracts/protocol/fixtures/valid/request-cancel-request.json) → [`targetRequestId, cancelled, state`](components/public-contracts/protocol/fixtures/valid/request-cancel-response.json)
  - Input excerpt　`{"targetRequestId": "9c84c889-4766-412d-8c5a-235dd7d52cb4"}`
  - Response shape　`targetRequestId` string · `cancelled` boolean · `state` string

- [`session.revoke`](components/public-contracts/protocol/fixtures/valid/session-revoke-request.json) → [`revoked`](components/public-contracts/protocol/fixtures/valid/session-revoke-response.json)
  - Input excerpt　`{"reason": "user_requested"}`
  - Response shape　`revoked` boolean

### Player and screen

Compare capture time, selected slot and target. The player may have moved between independent observations.

- [`player.status`](components/public-contracts/protocol/fixtures/valid/player-status-request.json) → [`capturedAt, status, player, effects, armor`](components/public-contracts/protocol/fixtures/valid/player-status-response.json)
  - Input excerpt　`{}`
  - Response shape　`capturedAt` string · `status` string · `player` object · `effects` array

- [`player.snapshot`](components/public-contracts/protocol/fixtures/valid/player-snapshot-request.json) → [`dimensionId, position, health, food, experienceLevel`](components/public-contracts/protocol/fixtures/valid/player-snapshot-response.json)
  - Input excerpt　`{}`
  - Response shape　`dimensionId` string · `position` object · `health` number · `food` number

- [`inventory.view`](components/public-contracts/protocol/fixtures/valid/inventory-view-request.json) → [`capturedAt, status, sources, selectedSlot, slots`](components/public-contracts/protocol/fixtures/valid/inventory-view-response.json)
  - Input excerpt　`{}`
  - Response shape　`capturedAt` string · `status` string · `sources` array · `selectedSlot` number

- [`inventory.snapshot`](components/public-contracts/protocol/fixtures/valid/inventory-snapshot-request.json) → [`revision, slots`](components/public-contracts/protocol/fixtures/valid/inventory-snapshot-response.json)
  - Input excerpt　`{"includeEmpty": true}`
  - Response shape　`revision` string · `slots` array

- [`screen.snapshot`](components/public-contracts/protocol/fixtures/valid/screen-snapshot-request.json) → [`capturedAt, status, title, screenType, menuId`](components/public-contracts/protocol/fixtures/valid/screen-snapshot-response.json)
  - Input excerpt　`{}`
  - Response shape　`capturedAt` string · `status` string · `title` string · `screenType` string

- [`target.snapshot`](components/public-contracts/protocol/fixtures/valid/target-snapshot-request.json) → [`capturedAt, status, kind, registryId, displayName`](components/public-contracts/protocol/fixtures/valid/target-snapshot-response.json)
  - Input excerpt　`{}`
  - Response shape　`capturedAt` string · `status` string · `kind` string · `registryId` string

- [`world.context`](components/public-contracts/protocol/fixtures/valid/world-context-request.json) → [`capturedAt, status, dimensionId, position, blockPosition`](components/public-contracts/protocol/fixtures/valid/world-context-response.json)
  - Input excerpt　`{}`
  - Response shape　`capturedAt` string · `status` string · `dimensionId` string · `position` object

### Items, quests and crafting

Resolve names before looking up details. Inspect missing entries and truncation flags before treating a list as exhaustive.

- [`entities.resolve`](components/public-contracts/protocol/fixtures/valid/entities-resolve-request.json) → [`revision, matches, truncated`](components/public-contracts/protocol/fixtures/valid/entities-resolve-response.json)
  - Input excerpt　`{"query": "动力臂怎么用", "namespaces": ["create", "minecraft"]}`
  - Response shape　`revision` string · `matches` array · `truncated` boolean

- [`entities.describe`](components/public-contracts/protocol/fixtures/valid/entities-describe-request.json) → [`revision, descriptions, missing`](components/public-contracts/protocol/fixtures/valid/entities-describe-response.json)
  - Input excerpt　`{"entities": [{"kind": "item", "resourceId": "create:mechanical_press"}, {"kind": "block", "resourceId": "minecraft:crafting_table"}]}`
  - Response shape　`revision` string · `descriptions` array · `missing` array

- [`quests.query`](components/public-contracts/protocol/fixtures/valid/quests-query-request.json) → [`quests, matchedCount, truncated`](components/public-contracts/protocol/fixtures/valid/quests-query-response.json)
  - Input excerpt　`{"scope": "active"}`
  - Response shape　`quests` array · `matchedCount` number · `truncated` boolean

- [`quests.detail`](components/public-contracts/protocol/fixtures/valid/quests-detail-request.json) → [`questId, chapterTitle, title, subtitle, descriptionVisibility`](components/public-contracts/protocol/fixtures/valid/quests-detail-response.json)
  - Input excerpt　`{"questId": "chapter-1:quest-1"}`
  - Response shape　`questId` string · `chapterTitle` string · `title` string · `subtitle` string

- [`recipe.query`](components/public-contracts/protocol/fixtures/valid/recipe-query-request.json) → [`recipes, truncated`](components/public-contracts/protocol/fixtures/valid/recipe-query-response.json)
  - Input excerpt　`{"itemId": "minecraft:diamond"}`
  - Response shape　`recipes` array · `truncated` boolean

- [`recipe.uses`](components/public-contracts/protocol/fixtures/valid/recipe-uses-request.json) → [`recipes, truncated`](components/public-contracts/protocol/fixtures/valid/recipe-uses-response.json)
  - Input excerpt　`{"itemId": "minecraft:coal"}`
  - Response shape　`recipes` array · `truncated` boolean

### Registries and locations

Report registry presence, location and target coverage separately. Keep the original search filters when following a cursor.

- [`world.registry.search`](components/public-contracts/protocol/fixtures/valid/world-registry-search-request.json) → [`revision, entries, total, nextCursor`](components/public-contracts/protocol/fixtures/valid/world-registry-search-response.json)
  - Input excerpt　`{"kind": "structure", "query": "", "pageSize": 32}`
  - Response shape　`revision` string · `entries` array · `total` number · `nextCursor` null

- [`world.registry.resolve`](components/public-contracts/protocol/fixtures/valid/world-registry-resolve-request.json) → [`revision, matches, truncated`](components/public-contracts/protocol/fixtures/valid/world-registry-resolve-response.json)
  - Input excerpt　`{"kind": "structure", "query": "Ancient City"}`
  - Response shape　`revision` string · `matches` array · `truncated` boolean

- [`world.registry.describe`](components/public-contracts/protocol/fixtures/valid/world-registry-describe-request.json) → [`revision, descriptions, missing`](components/public-contracts/protocol/fixtures/valid/world-registry-describe-response.json)
  - Input excerpt　`{"entries": [{"kind": "structure", "resourceId": "minecraft:ancient_city"}]}`
  - Response shape　`revision` string · `descriptions` array · `missing` array

- [`world.structure.locate`](components/public-contracts/protocol/fixtures/valid/world-structure-locate-request.json) → [`summary, targetId, displayName, x, z`](components/public-contracts/protocol/fixtures/valid/world-structure-locate-response.json)
  - Input excerpt　`{"targetId": "minecraft:village", "range": "standard"}`
  - Response shape　`summary` object · `targetId` string · `displayName` string · `x` number

- [`world.biome.locate`](components/public-contracts/protocol/fixtures/valid/world-biome-locate-request.json) → [`summary, targetId, displayName, x, z`](components/public-contracts/protocol/fixtures/valid/world-biome-locate-response.json)
  - Input excerpt　`{"targetId": "minecraft:plains", "range": "near"}`
  - Response shape　`summary` object · `targetId` string · `displayName` string · `x` number

- [`world.structure.targets`](components/public-contracts/protocol/fixtures/valid/world-structure-targets-request.json) → [`summary, structureId, coverage, targets`](components/public-contracts/protocol/fixtures/valid/world-structure-targets-response.json)
  - Input excerpt　`{"structureId": "minecraft:ancient_city", "blockId": "minecraft:gold_block"}`
  - Response shape　`summary` object · `structureId` string · `coverage` string · `targets` array

### Machines and feedback

Check horizontal and vertical scan bounds. HUD display affects the interface, so review permission separately.

- [`world.machines.scan`](components/public-contracts/protocol/fixtures/valid/world-machines-scan-request.json) → [`summary, chunkRange, verticalRange, machines`](components/public-contracts/protocol/fixtures/valid/world-machines-scan-response.json)
  - Input excerpt　`{"chunkRange": "3x3", "verticalRange": "10"}`
  - Response shape　`summary` object · `chunkRange` string · `verticalRange` string · `machines` array

- [`world.containers.scan`](components/public-contracts/protocol/fixtures/valid/world-containers-scan-request.json) → [`summary, chunkRange, verticalRange, containers`](components/public-contracts/protocol/fixtures/valid/world-containers-scan-response.json)
  - Input excerpt　`{"chunkRange": "1x1", "verticalRange": "50"}`
  - Response shape　`summary` object · `chunkRange` string · `verticalRange` string · `containers` array

- [`hud.show`](components/public-contracts/protocol/fixtures/valid/hud-request.json) → [`shown`](components/public-contracts/protocol/fixtures/valid/hud-response.json)
  - Input excerpt　`{"severity": "info", "durationMs": 3000}`
  - Response shape　`shown` boolean

Value types above describe only these examples, including `null`. Use the complete schema for parsing. Start regression testing with these four negative cases.

| Negative case | Failure to prevent |
|---|---|
| [Deadline order](components/public-contracts/protocol/fixtures/invalid/deadline-order-request.json) | Executing an expired request |
| [Extra field](components/public-contracts/protocol/fixtures/invalid/additional-property-request.json) | Silently accepting an unexpected field |
| [Negative slot](components/public-contracts/protocol/fixtures/invalid/inventory-view-negative-slot.json) | Passing an invalid slot into an array index |
| [Missing field](components/public-contracts/protocol/fixtures/invalid/missing-required-request.json) | Masking incomplete input with defaults |

### Hand off a reproducible integration

Include this record with your add-on. Report build, registration and successful in-game invocation separately. For a coding assistant, start with the [integration skill](skills/bridge-mod-integration/SKILL.md) and preserve the checkout’s relative paths.

~~~text
Minecraft / loader / Java
Base Bridge JAR / target mod / add-on version
SDK revision / build command / artifact SHA-256
Registration hook / capability ID / version
Expected fields and units / sanitized observed result
Denied / cancelled / world changed / disconnected
Known limitations / license / reproduction steps
~~~

[Build notes](components/public-contracts/docs/BUILD.zh-CN.md) · [Runtime ownership](components/public-contracts/docs/INTEGRATION.zh-CN.md) · [Protocol map](components/public-contracts/docs/PROTOCOL.zh-CN.md) · [Component MIT license](components/public-contracts/LICENSE) · [Third-party notices](components/public-contracts/THIRD-PARTY-NOTICES.md)

MIT covers selected first-party code and documentation in the component tree. Check distribution terms separately for the desktop client, base Bridge, third-party mods, knowledge content, speech models and voices.

<a id="fix"></a>

## Troubleshooting by isolation

| Symptom | Smallest useful check |
|---|---|
| First message fails | Check endpoint, model name and credentials with a plain text message |
| No citation | Check enabled sources, then try the original name and chapter |
| No instance | Check the actual launcher folder and loader, then inspect diagnostics in a world |
| Paired but no readings | Check world readiness, model data scope and enabled tools |
| Recipe visible only in game | Verify JEI or REI and its adapter. Record the recipe ID and source |
| Empty maid list | Approach a loaded entity and check instance and observation permissions |
| Preview works but replies are silent | Check read-aloud, mute, output device and saved character voice |
| Tavern has no tools | Verify origin, single chat, extension state and function calling |
| Calculator disconnected | Check whether files moved and reimport the JSON from its new location |

### Upgrade and rollback

- Version 0.2.71 used `client/data`. Cross-format migration remains unverified. Back up the old folder and extract into a separate empty directory. Keep the databases separate.
- For portable installations already using `client/data-avalonia`, exit the client and dependent services and back up the entire folder. Preserve the user and absolute path. Copy all data including hidden files before first launch.
- When switching to compat, remove the old standalone cultivation and mekanism adapters while keeping the actual mods. Keep one version per component. Restore the matching client, data and mods together when rolling back.
- Revoke unneeded grants before removing services. Disconnecting preserves trust. To clear persistent game-side trust, review the scope before using `/miaxiontrust clear`.

When [filing an issue](https://github.com/Kronos0523/MiAxion/issues), include one redacted question, reply and expected result. Keep data folders, chat databases, keys, temporary links and pairing tokens private.
## What we plan to work on next

- Improve lookups for similar item names, alternative ingredients and the difference between unlocking a recipe and meeting its crafting requirements.
- Reduce voice cold-start time and verify maid bindings after reconnecting to a live game.
- Test more loader, modpack and model combinations based on player reports, prioritizing reproducible gaps in sources and tool calls.

When reporting an issue, include your modpack version, loader, model, question and actual result. Redact credentials and pairing details.

[Developer integration](docs/BRIDGE-DEVELOPMENT.zh-CN.md) · [Support on Afdian](https://afdian.com/a/MiAxion)

Selected SDK, protocol and sample code is public. The full client and base Bridge are distributed as binaries.
