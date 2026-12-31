# MiAxion 公共接口与协议

本目录随 v0.2.0 公开，来源为 [3aa5af2b](docs/source-map.json)。**当前快照尚未与 0.3.0 基础 Bridge 完成兼容核验。**

Linux 独立构建和协议测试已通过。Java 协议 336/336、C# 协议 265/265；示例游戏实测与 Windows 独立构建未验证。不是完整客户端或基础 Bridge 源码，不含用户数据、模型、语音和知识正文，也不包含开发 Git 历史。

| 组件 | 公开快照版本 | 合同／目标 |
|---|---|---|
| 聚合 Bridge API | dev.miaxion.public:bridge-extension-api:0.1.0 | 只读、动作、配方／术语和平台注册类型；Java 17 字节码 |
| 动作 API 子制品 | miaxion-bridge-action-api-1.2.0.jar | 既有动作 API 1.2.0；不是安装 Mod |
| 配方 API 子制品 | miaxion-bridge-recipe-api-0.1.9.jar | 既有配方 API 0.1.9；不是安装 Mod |
| Java 协议 | dev.miaxion.public:protocol-java:0.1.0 | 协议信封 1.0；Java 21 |
| C# 协议 | MiAxion.Protocol 0.1.0 | .NET 10，无外部运行包引用 |
| 只读示例 | MiAXion Standing Block Example 0.1.0 | MC 1.21.1 / NeoForge 21.1.238 / Java 21 |

公共组件版本不等于原产品版本，也不改变动作／配方 API 版本。新坐标采用独立 group，避免用同一原产品坐标替换不同产物；尚未上传 Maven/NuGet，以下用本地 JAR。

- [独立构建与测试](docs/BUILD.zh-CN.md)
- [接入与运行所有者](docs/INTEGRATION.zh-CN.md)
- [协议导航](docs/PROTOCOL.zh-CN.md)
- [许可与依赖](THIRD-PARTY-NOTICES.md)
- [实际结果和待办](docs/VALIDATION.zh-CN.md)
- [公开版接入 skill](skills/bridge-mod-integration/SKILL.md)

自有选定代码和文档按 MIT，组件目录附 LICENSE；第三方条款单列。源文件映射见 docs/source-map.json。独立构建通过，游戏内注册和查询待验。
