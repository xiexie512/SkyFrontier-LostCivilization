# 苍穹边境：失落文明（Sky Frontier: Lost Civilization）v1.3.0

大型开放世界冒险整合包 · Minecraft Java **1.21.1** · **NeoForge** · **Java 21** · 作者 burkerly.xie

> 古风东方风格的开放世界探索整合包：98 条任务、73 名 NPC、11 个遗迹结构、多级加工链与陆海空载具、3 个多阶段 Boss、6 套装备。

---

## 📥 下载

**完整合集（推荐）** → 到本仓库的 [**Releases**](../../releases) 下载：

| 附件 | 大小 | 说明 |
|---|---|---|
| `SkyFrontier-LostCivilization-v1.3.0-full.zip` | 1.31 GB | 全部 6 个压缩包 + 14 份说明文档，一次拿全 |
| SHA-256 | — | `00bcb505f0a145aabc465170ca7f853047acfdded9fa51515870383c2679bce9` |

合集包内含（解压后直接可见）：

| 文件 | 大小 | 用途 |
|---|---|---|
| `SkyFrontier-1.3.0.mrpack` | 706 KB | Modrinth 格式，启动器一键导入（需联网下载模组） |
| `SkyFrontier-1.3.0-hmcl-pcl2.zip` | 267 MB | 自包含完整整合包，45 个模组都在里面 |
| `SkyFrontier-1.3.0-curseforge.zip` | 267 MB | CurseForge 启动器格式 |
| `SkyFrontier-1.3.0-sfq-source.zip` | 26 KB | 可选 Java 扩展 `sfq` 源码 |
| `苍穹边境-失落文明-全部文件-v1.3.0.zip` | 803 MB | 项目全部 491 个文件（源码/脚本/配置/贴图/NBT/文档） |
| `ComplementaryReimagined_r5.10.1.zip` | 554 KB | 光影包（整合包内置，无需单独安装） |

> 说明：由于 GitHub 仓库单文件上限 100 MB，完整合集以及各个成品包不作为仓库文件提交，而是放在 **Releases 附件**中。

---

## 🚀 快速开始

**方式 A（推荐）**：HMCL / PCL2 → 「导入整合包」 → 选 `SkyFrontier-1.3.0.mrpack` → 启动器自动下载模组与 NeoForge → 启动游戏（提示 Java 版本时选 **Java 21**）。

**方式 B（手动）**：安装 NeoForge 1.21.1 → 解压 `SkyFrontier-1.3.0-hmcl-pcl2.zip`，把里面所有内容复制到 `.minecraft` → 启动器选 1.21.1-neoforge 启动。

装好后：按 **J** 打开任务书（任务全部主动接取、不强制），按 **H** 开关任务追踪。首次进世界生成较慢，请耐心等待。

→ 详细步骤见 **[安装_看我就行.md](安装_看我就行.md)**，压缩包选用对照见 **[读我-从这里开始.md](读我-从这里开始.md)**。

---

## 📚 文档

- [安装_看我就行.md](安装_看我就行.md) — 两步安装、按键、常见问题
- [读我-从这里开始.md](读我-从这里开始.md) — 6 个压缩包用途对照 + 路径说明
- [docs/模组清单.md](docs/模组清单.md) — 45 个模组逐一列出
- [docs/安装说明.md](docs/安装说明.md) · [docs/按键说明.md](docs/按键说明.md) · [docs/配置说明.md](docs/配置说明.md)
- [docs/已知问题清单.md](docs/已知问题清单.md) · [docs/故障排查.md](docs/故障排查.md) · [docs/版本兼容说明.md](docs/版本兼容说明.md)
- [docs/测试清单.md](docs/测试清单.md) · [docs/贴图与模型规范.md](docs/贴图与模型规范.md) · [docs/26.4待适配清单.md](docs/26.4待适配清单.md)

---

## 📦 内容规模（v1.3.0）

- **模组**：45 个（NeoForge 1.21.1）
- **任务**：98 条 JustQuests 原生任务（主线 20 · 支线 50 · 日常 20 · 隐藏 8）
- **NPC 与对话**：73 名具体 NPC、38 种职业、19 类对话树、77 条中英台词
- **结构**：11 个 NBT 结构（5 个基础 + 6 个材质/破损变体）
- **系统**：tier0–4 加工链、陆海空载具、10 个精英词缀、3 个多阶段 Boss、6 套装备
- **美术**：10 张 16×16 贴图（本机逐像素绘制，非 AI 生成）+ 中英语言文件
- **校验**：85 项静态校验全部通过

---

## ⚠️ 已知事项

- **对话 / 护送 / 说服类任务**：JustQuests 无对应原生目标类型，当前用 `interact_entity` / `find_structure` 近似判定，不影响通关；精确判定需编译可选的 `sfq` Java 模组（源码在总包的 `modsrc/sf-quest-objectives/`，需 Java 21 + 联网构建），详见 `docs/已知问题清单.md`。
- **版本**：原目标为 MC 26.2+，因 26.x 模组生态不足以支撑大型包，实际交付 1.21.1，待适配清单见 `docs/26.4待适配清单.md`。
- **光影**：同时开启高级光影档与载具可能冲突，见 `docs/已知问题清单.md`。
- 本仓库未包含游戏本体与模组二进制，请通过 Releases 附件获取完整合集。

---

*本仓库内容由作者 burkerly.xie 制作与整理。*
