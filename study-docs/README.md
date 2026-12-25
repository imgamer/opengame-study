# OpenGame 项目新手入门指南（总览与索引）

> 本文档是 `study-docs/` 的入口索引，面向**没有经验的新手**。
> 目标：先建立「流程 + 总体框架 + 术语」的地图，之后每次深入一个主题，把学到的经验沉淀到本目录。
> 阅读顺序建议：本文从头到尾读一遍 → 按第 7 节的学习路径按需深入。

---

## 0. 一句话理解这个项目

**OpenGame 是一个开源的「AI 游戏工作室」：你把一个本地 AI 编程助手（如 Claude Code、Codex）连接到它，它就变成一个能做游戏、测试游戏、发布游戏的完整工作室。**

- 它自带 **475 个游戏模板**（精选 25 个可直接玩），一键 **Remix** 得到可编辑副本；
- AI 通过 **MCP 协议**调用它的 12+ 个游戏工具（创建/写文件/验证/无头试玩/截封面/出预告片/发布）；
- 做好的游戏可以发布到 **9 个游戏平台**（TapTap、微信小游戏、itch.io…）或导出 **9:16 试玩广告**。

仓库根目录：`/workspace`（GitHub 上叫 `nexu-io/opengame`，npm 包名叫 `openmotion`）。

---

## 1. 先搞懂三个名字（最重要的命名语义）

新手最大的困惑来自三个相似的名字。它们是**同一生态的三个层面**：

| 名字 | 是什么 | 在哪出现 |
| --- | --- | --- |
| **OpenGame** | **产品品牌**（门面）：面向游戏创作者的 "Super Game Agent"，GitHub 仓库名 | [README.md](../README.md)、仓库名 `nexu-io/opengame`、入口 Skill `opengame` |
| **OpenMotion** | **应用本体**（底座）：一个独立 npm 应用「多模态创意工作台」，视频/Motion 是它的本源能力，游戏只是其中一个能力域 | [package.json](../package.json) 的 `name: "openmotion"`、MCP 工具前缀 `openmotion_*`、Skill 前缀 `openmotion-*` |
| **OpenDesign** | **公司/云平台**：open-design.ai，提供云端托管、账号体系、统一工具协议、设计系统、UI 组件库 | 云端 Studio、Kernel v2 工具前缀 `opendesign_*`、[packages/design-system](../packages/design-system) |

**关系类比**：OpenMotion 是引擎和车身，OpenGame 是这辆车贴上的「游戏版」品牌，OpenDesign 是造车公司开的 4S 店（云端服务）。

### 工具前缀速查（看到前缀就知道来源）

| 前缀 | 含义 | 例子 |
| --- | --- | --- |
| `opendesign_*` | **Kernel v2 统一工具**（默认，15 个），用 `studio="game"` 参数区分域 | `opendesign_project_write`、`opendesign_publish` |
| `openmotion_*` | **legacy 域工具**（服务端仍兼容），含游戏/视频/设计/媒体 | `openmotion_capability_run` |
| `openmotion_game_*` | **legacy 游戏专用工具**（12 个核心 + 微信/社区/调参等扩展） | `openmotion_game_create`、`openmotion_game_playtest` |
| `openmotion-*` | Skill（指导文档）命名前缀 | `openmotion-game`、`openmotion-video` |
| `openmotion://` / `opendesign://` | MCP Resource 地址前缀（读取工作流指导文档） | `openmotion://workflow/game/start` |

> 历史包袱说明：项目从 OpenMotion（视频工作台）起家 → 加入游戏能力后改名 OpenGame → 现在收敛到 OpenDesign Kernel v2 统一命名。**旧名字没有删，全部向后兼容**，所以仓库里三种前缀并存。

---

## 2. 总体框架（架构分层）

### 2.1 分层架构（自上而下）

来自 [docs/opengame-architecture.md](../docs/opengame-architecture.md)：

| 层 | 职责 | 关键源码 |
| --- | --- | --- |
| **Studio（界面层）** | 浏览器里的创作界面：模板画廊、预览、代码查看、发布面板 | [studio/src/motion/game/GameStudio.tsx](../studio/src/motion/game/GameStudio.tsx) |
| **Agent 执行层** | 接入本地编程助手（Super Agent 运行时、29 个客户端适配） | [gateway/super-agent.ts](../gateway/super-agent.ts)、[shared/local-agents.ts](../shared/local-agents.ts) |
| **HTTP & MCP 入口层** | 本地服务器 + MCP 工具协议（Agent 调用的"插座"） | [server.ts](../server.ts)、[mcp.ts](../mcp.ts) |
| **领域服务层** | 游戏项目生命周期、文件、验证、模拟、试玩 | [game-projects.ts](../game-projects.ts)（根目录，81KB 核心文件） |
| **媒体与资产层** | BYOK 模型发现、生成任务队列、素材库 | [gateway/catalog.ts](../gateway/catalog.ts)、[gateway/asset-library.ts](../gateway/asset-library.ts) |
| **验证层** | 无头浏览器自动化测试、截图、录像 | [browser.ts](../browser.ts) |
| **交付层** | 本地市场、云端静态快照、平台打包、预告片 | [gateway/web-publish.ts](../gateway/web-publish.ts) |

**核心理念：Game Studio 界面和 Agent 操作的是同一份游戏文件**——你在界面上看到的游戏，就是 AI 正在编辑的那份。

### 2.2 目录地图（改哪去哪找）

```
/workspace
├── server.ts / mcp.ts / browser.ts / game-projects.ts ...  ← 根目录大文件：本地运行时各服务入口
│    （mcp.ts = MCP 服务器；server.ts = 本地 HTTP；browser.ts = 无头浏览器；game-projects.ts = 游戏领域）
├── studio/      ← Studio 前端 SPA（React 19 + Vite + Tailwind 4 + Zustand）
├── src/         ← 云端后端（api.ts 入口、routes、services、db、workers）— 和本地是两套部署
├── gateway/     ← 本地网关服务（super-agent、agent 适配、资产、发布、模型目录…160+ 文件）
├── shared/      ← 共享契约与类型（game-tools.ts、phase1-tools.ts、workflow.ts…300+ 文件）
├── packages/    ← 子包：game、design-system、edit-core、multimodal-models、observability、opengame-sdk 等
├── templates/   ← games/（475 个游戏模板）、game-kits/（3D 道具包）、mechanics/（玩法机制）
├── skills/      ← 产品 Skill（opengame 入口 + openmotion 4 域 + opendesign，共 7 个）
├── skills-v2/   ← 新一代 Skill 体系（8 个域：game、video、media、poster、ppt、brand、prototype、publish）
├── library/     ← 可选社区内容（100+ 长尾配方 Skill、模板、组件、Brandkit）
├── desktop/     ← Electron 桌面客户端
├── deploy/      ← Docker Compose 部署
├── docs/        ← 80+ 篇官方文档（见第 7 节索引）
├── .agents/skills/  ← 本仓库贡献者用的开发 Skill（见系统可用 Skill 列表）
└── .harness/    ← od-harness 验证配置（npm run verify）
```

### 2.3 两种运行形态

| 形态 | 入口 | 说明 |
| --- | --- | --- |
| **云端**（推荐小白） | open-design.ai/studio/game | 零安装，浏览器直接用托管 Super Agent |
| **本地源码** | `npm ci` → `npm run build:studio` → `npm start` | 面向贡献者/自托管；需要 Node.js 22.18+（CI 用 26.11.1）+ Git LFS |
| 本地开发模式 | `npm run dev`（统一 dev 服务器） | 前端 HMR + 可选本地云端后端（`--local-backend`） |
| 桌面端 / Docker | `desktop/`、`deploy/` | Electron 客户端 / 容器化部署 |

---

## 3. 核心流程

### 3.1 用户创作主流程（Create → Verify → Deliver）

这是整个产品的主干，所有功能都挂在这条链上：

```
① 想法/Brief ──► ② 创建草稿 ──► ③ Agent 实现游戏 ──► ④ 自动验证（5 道关）──► ⑤ 交付
   │                  │                │                      │                    │
   ├─ 从模板 Remix     ├─ openmotion_game_create      ├─ validate 静态+50 tick  ├─ 本地市场发布
   │  （一键得到       │    或 opendesign_project_write ├─ simulate 3 档平衡模拟  ├─ 云端分享链接
   │   可编辑副本）    ├─ 生成归属你自己的              ├─ playtest 无头 Chrome  ├─ 9 大游戏平台
   └─ 从零描述需求      │   games/<game-id>/ 目录       ├─ capture_cover 截封面  ├─ 9:16 试玩广告
                      └─ Agent 写 index.html/js/css    └─ trailer 自动预告片    └─ MP4 预告片
```

**关键规则**：模板不能直接改，必须先 **Remix** 成自己的副本（owned copy）；「保存」≠「发布」；`ready` 状态本身不证明检查通过。

### 3.2 Agent 接入的两种方式

```
方式 A：Studio 内置（最简单）
  打开本地 Studio（previewUrl/game）→ 界面里选择本地 Agent → 提交需求
  → 系统把 game ID 和指令交给集成的 Super Agent 运行时执行

方式 B：外部 Agent + MCP（Claude Code / Codex / Cursor 等 22 个客户端）
  在客户端配置 mcpServers，指向本仓库的 mcp.ts：
  { "mcpServers": { "opengame": {
      "command": "<node 绝对路径>",
      "args": ["--experimental-strip-types", "<仓库绝对路径>/mcp.ts"],
      "env": { "APP_DATA_DIR": "<工作区绝对路径>" } } } }
  ★ APP_DATA_DIR 必须和 Studio 用同一个目录，否则 Agent 和你看到的是两个世界
```

### 3.3 游戏项目长什么样（Agent 眼中的世界）

```
APP_DATA_DIR/                      ← 工作区（放在仓库外面！）
└── games/
    └── <game-id>/
        ├── game.json              # 身份、元数据、生命周期状态
        ├── index.html             # 可玩入口（必须存在）
        ├── *.js / *.css           # 游戏源码（自带 Three.js）
        ├── assets/                # 图片/音频素材 + 截取的证据
        └── design/
            ├── plan.md            # 体验/美术方向/验收标准
            ├── assets.csv         # 素材来源、许可、费用
            └── verification.md    # 验证记录和遗留问题
```

游戏本体是**纯 HTML/CSS/JS**，浏览器直接可玩，没有私有时区格式。`design/` 是给 Agent 的工作流上下文。

### 3.4 开发者工作流（想改这个仓库本身）

```
环境：Node 22.18+ / Git LFS；npm ci 安装
日常：npm run dev                 ← 唯一的本地开发入口（前端或全栈）
检查：npm run check               ← 仓库综合门禁（路由/i18n/布局/Skill 检查）
      npm run typecheck:studio    ← Studio 类型检查
      npm run build:studio        ← 构建（改 Runtime/Studio 必跑）
      npm test / test:studio      ← 测试
验证：npm run verify              ← od-harness（.harness/）
提交：commit/PR 全部用英文；QA 日常走 npm run daily:start / daily:pr
```

**仓库强规则**（新手最容易踩，全文见 [AGENTS.md](../AGENTS.md)）：
1. UI 样式必须走 [packages/design-system](../packages/design-system) 共享设计系统，禁止页面内写裸调色板；
2. Studio 路由/i18n/布局各有架构契约文档，改前必读；
3. 每个 UI 文案要配全 10 种非英语语言；
4. 用户数据（游戏、素材、API key）永远放 `APP_DATA_DIR`，不放仓库里。

---

## 4. 术语表（按主题分类）

### 4.1 产品与品牌

| 术语 | 含义 |
| --- | --- |
| **Super (Game) Agent** | 产品化的 Agent 体验：把本地编程助手变成全栈游戏工作室 |
| **BYOA** | Bring Your Own Agent —— 接入你自己的本地 AI 客户端（支持 22 个） |
| **BYOK** | Bring Your Own Key —— 多模态生成（画图/音乐/配音）用你自己的 API key |
| **OpenDesign Go** | 官方多模型订阅服务（不想逐个配 key 时的替代方案） |
| **Game Studio** | Studio 界面中的游戏工作室页面（`/game` 路由） |
| **Motion/Design Studio** | 同一工作台里的视频/设计工作室（OpenMotion 本源能力） |

### 4.2 协议与工具（MCP 相关）

| 术语 | 含义 |
| --- | --- |
| **MCP** | Model Context Protocol，AI 客户端调用外部工具的标准协议；本项目支持 stdio 和 Streamable HTTP（`/mcp`）两种传输 |
| **Tool** | MCP 里可调用的函数（如 `openmotion_game_validate`） |
| **Resource** | MCP 里可读取的文档（如 `openmotion://workflow/game/start`，同源文件在 `skills/` 目录） |
| **Kernel v2** | 统一收敛的 15 个 `opendesign_*` 工具集（默认暴露） |
| **legacy profile** | 旧工具名兼容模式（`OPENDESIGN_MCP_KERNEL=legacy` 时暴露 `openmotion_game_*` 等） |
| **phase1** | 一期 MCP 契约，本地注册 39 个工具名（4 能力/资产元工具 + 18 视频/工作区 + 4 设计 + 13 游戏） |
| **requestId** | 幂等键：同一请求重试复用同一 ID，防止重复扣费/重复创建 |
| **expectedVersionId / revision** | 乐观并发保护：写入时声明基于哪个版本，版本过期会被拒绝 |
| **stdio** | 标准输入输出传输：本地 Agent 和 MCP 服务器之间的进程管道 |

**12 个核心游戏工具**（legacy 名，Kernel v2 有等价物）：`create` / `get` / `read_file` / `write_files`（单批≤100 文件/8MiB）/ `update_meta` / `validate` / `simulate` / `playtest` / `capture_cover` / `trailer` / `set_status` / `publish`，另有 `wechat`（微信小游戏）、`community`（社区）、`tune`（调参）、`customize`（Remix 设置）等扩展工具。完整 Schema 见 [shared/game-tools.ts](../shared/game-tools.ts)。

### 4.3 工作区与项目

| 术语 | 含义 |
| --- | --- |
| **APP_DATA_DIR** | 工作区数据目录（游戏、素材、凭据全在这），必须放在仓库 checkout 之外；Studio 与 MCP 必须指向同一路径 |
| **workspace** | 工作区；一个目录即一个世界 |
| **draft / owned copy** | 草稿/归属你的游戏副本（Remix 产物） |
| **Remix** | 把模板复制成独立可编辑副本的动作（核心入口操作） |
| **Re-style / 1-click reskin** | 换皮：保留玩法，替换角色/美术/世界观 |
| **game.json** | 游戏身份文件：ID、元数据、生命周期（building/ready/failed） |
| **template cache** | 模板按需下载缓存（`game-template-cache/<hash>/`），SHA-256 固定版本，来自 R2 不可变存储 |
| **Tidebreaker** | 随包离线的旗舰模板（3D 风暴群岛赛艇），不联网也能玩 |
| **provenance** | 出处记录：素材来源、许可、费用的追踪（`assets.csv`、`PROVENANCE.md`） |

### 4.4 验证与交付

| 术语 | 含义 |
| --- | --- |
| **validate** | 静态检查：index.html 存在、CDN 白名单、确定性导出、50-tick 冒烟测试（每 tick <5ms） |
| **simulate** | 3 档确定性平衡模拟：高手路线能赢 / 弱化路线吃力 / 挂机路线会输（<2500 tick） |
| **playtest** | 无头 Chrome 真实试玩：1–4 客户端、键鼠触摸、390×844 移动端布局、零控制台报错 |
| **3C** | 游戏手感三要素：Camera（镜头）/ Character（角色）/ Control（操控） |
| **deterministic logic** | 确定性规则实现：提供 `logic.js` 供无浏览器模拟（种子随机、无外部状态） |
| **playable ad / 9:16** | 竖屏试玩广告：单文件 HTML/ZIP，面向 9 家广告网络（AppLovin、Meta、TikTok…） |
| **local market** | 本地发布：把游戏登记进本地 Studio 目录 |
| **cloud web / snapshot** | 云端分享：发布压缩静态快照到 HTTPS 链接；之后本地再改不会自动同步 |
| **trailer** | 自动预告片：3 段真实无头录制 + 可编辑 Motion 工程 + 渲染 MP4 |

### 4.5 引擎与基础设施

| 术语 | 含义 |
| --- | --- |
| **Hyperframes** | HTML/CSS/JS 动效视频引擎（`@hyperframes/*` 依赖），视频/动效项目的底层 |
| **Model Gateway** | 模型网关：把「模型发现」和「生成执行」分离，统一任务队列 |
| **Pilot** | 云端托管的 Agent 运行时（OpenDesign 云端每轮对话背后的执行者） |
| **Prism** | 云端游戏发布/目录系统（Prism 卡片、publication 版本管理） |
| **Shelf** | 云端项目存储（云端 Remix 游戏时的后端文件仓） |
| **Super Agent**（代码层） | [gateway/super-agent.ts](../gateway/super-agent.ts)：Studio 内置 Agent 会话的运行时实现 |
| **od-harness** | 仓库验证工具（`npm run verify`，配置在 `.harness/`） |
| **open-design-ui (ODUI)** | 独立维护的共享 UI 组件库仓库（`nexu-io/open-design-ui`），Studio 控件的上游 |
| **daily workflow** | QA 每日接收分支流程：`npm run daily:start / daily:pr / daily:migrate` |
| **DSH** | DeepSeek Harness（`integrations/dsh/`），DeepSeek 客户端的深度集成 |
| **Skill** | 给 Agent 的指导文档（SKILL.md + 参考手册 + 脚本），装进 Agent 后指导它按项目规范干活 |

### 4.6 Skill 体系（两层结构）

| 层 | 内容 |
| --- | --- |
| **skills/（产品分发，7 个）** | `opengame`（游戏入口路由）· `openmotion`（安装引导）· 四大能力域：`openmotion-game`（游戏全链路 + 18 本参考手册）、`openmotion-video`（视频 5 条路线）、`openmotion-design`（HTML/PPT/WebGL）、`openmotion-media`（多模态素材）· `opendesign`（统一入口） |
| **skills-v2/（新一代，8 个域）** | `game` · `video` · `media` · `poster` · `ppt` · `brand` · `prototype` · `publish`，写法更工程化（意图分类 → 快慢路径 → 并行生成） |
| **library/（可选长尾）** | 100+ 垂类配方 Skill（节日促销三件套、设计风格库、增长拆解…），不自动注册，按需用 `openmotion_get_skill` 读取 |
| **.agents/skills/（本仓库开发用）** | 贡献者 Skill：`add-byok-provider`（接媒体供应商）、`odui-apply/check`（UI 组件规范）、`web-perf-review`（性能审查）、`studio-local-dev`（本地开发）、`opengame-template-cover`（模板封面）等 |

---

## 5. 命名规律备忘

1. **前缀即身份**：`openmotion_*` = 本地运行时公开名；`opendesign_*` = 统一 Kernel v2（未来方向）；`opengame` = 入口 Skill 与仓库品牌名。
2. **`_game_` 中缀** = 游戏域专用；`_design_` / `_media_` / `_video` 同理按域区分。
3. **`studio="game"` 参数** = Kernel v2 里用参数代替前缀区分域（`opendesign_project_write` + `studio:"game"` 等价于 legacy 的 `openmotion_game_create`）。
4. **旧名永远兼容**：`motion_*` / `motion://` 等更早的名字在兼容边界仍被接受，改名不改 Schema 和数据格式（重命名只影响"叫什么"，不影响"存什么"）。
5. **文件名 = 职责**：`gateway/` 下按 `super-agent-*`、`game-*`、`web-publish*`、`brand-*` 等前缀聚类；`shared/` 里 `*-tools.ts` 是 MCP 契约、`*-contract.ts` 是领域契约。

---

## 6. 常见陷阱（新手 FAQ）

| 症状/误区 | 原因与解法 |
| --- | --- |
| Agent 说找不到我的游戏 | Studio 和 MCP 的 `APP_DATA_DIR` 不一致 → 改成同一个绝对路径 |
| 想直接改模板被拒绝 | 模板是只读的 → 先点 **Remix** 生成自己的副本 |
| 分享链接还是旧版本 | 云端发布的是静态快照 → 修改后需要重新 publish |
| "play 正常但截图/预告片失败" | 无头捕获需要 Chrome/Chromium → 检查本机浏览器依赖；预告片另需 FFmpeg |
| MCP 里没有游戏工具 | 配置的路径没指向本仓库的 `mcp.ts` → 检查绝对路径并刷新发现 |
| 以为 `ready` = 质量过关 | `ready` 只是状态标记，自动化检查 ≠ 人类验收（手感、好玩程度仍需人来判断） |
| 想一次下载所有模板资产 | 不需要且被禁止 → 首次玩/Remix 某个模板时才按需下载该模板 |
| commit 被拒 | 仓库规定 commit/PR/Issue 内容全英文（本地化文件和文案除外） |
| 写了新 UI 样式被 check 拦截 | 必须走共享设计系统（tokens/组件），禁止页面级裸样式 |

---

## 7. 推荐学习路径（深读索引）

按顺序读，每读完一篇可以回来在本目录写一篇消化笔记：

| 顺序 | 文档 | 你会学到 |
| --- | --- | --- |
| ① | [README.md](../README.md) | 产品全貌、25 个精选模板、12 个游戏工具表、发布矩阵 |
| ② | [docs/opengame-architecture.md](../docs/opengame-architecture.md) | 分层架构、创作循环、项目即交接物、验证交付表（**最重要的一篇**） |
| ③ | [docs/opengame-setup.md](../docs/opengame-setup.md) | 从零安装、连接本地 Agent、MCP 配置、故障排查表 |
| ④ | [docs/skills.md](../docs/skills.md) | Skill 路由架构（1 轻入口 + 4 能力域）、MCP 资源契约 |
| ⑤ | [docs/mcp-phase1-tools.md](../docs/mcp-phase1-tools.md) | 39 个工具的完整契约、HTTP 鉴权、云托管工具表 |
| ⑥ | [skills/opengame/SKILL.md](../skills/opengame/SKILL.md) | 入口 Skill 如何路由用户意图到工作流 |
| ⑦ | [skills/openmotion-game/SKILL.md](../skills/openmotion-game/SKILL.md) + references/ | 游戏工程全链路 + 18 本专项手册（3C、玩法、美术、音频、质量门） |
| ⑧ | [AGENTS.md](../AGENTS.md) | 仓库协作规则（开发必读，69KB，可先读前 200 行） |
| ⑨ | [CONTRIBUTING.md](../CONTRIBUTING.md) | 贡献入口：library/ 各类条目怎么提交 |
| ⑩ | [docs/product/architecture.md](../docs/product/architecture.md) | 全产品架构（OpenMotion 视频域 + 云端边界，708 行） |
| ⑪ | [docs/local-studio-dev.md](../docs/local-studio-dev.md) | 本地开发三种模式（前端 / 全栈后端 / staging 代理） |
| ⑫ | 前端深入：[docs/routing.md](../docs/routing.md) · [docs/i18n.md](../docs/i18n.md) · [docs/design-system.md](../docs/design-system.md) · [docs/layout-contract.md](../docs/layout-contract.md) | Studio 四大架构契约 |
| ⑬ | 其他按需：[docs/model-gateway.md](../docs/model-gateway.md)（模型网关）· [docs/assets.md](../docs/assets.md)（素材）· [docs/template-catalog.md](../docs/template-catalog.md)（模板目录）· [docs/daily-development.md](../docs/daily-development.md)（日常开发）· [docs/repository-migration.md](../docs/repository-migration.md)（迁移史） | 专题 |

---

## 8. 知识吸收记录（待填充区）

> 以后每次深入研究一个主题，在本目录新建 `NN-主题.md` 笔记，并登记到这里。

| 日期 | 笔记 | 主题 | 关键收获 |
| --- | --- | --- | --- |
| — | — | — | — |

<!-- 建议笔记命名：01-MCP协议实战.md、02-游戏验证流水线.md、03-Studio前端架构.md … -->
