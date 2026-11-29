# Clowder AI — Agent Guide

## Identity
Your identity, role, and personality are provided by Cat Cafe at runtime.
This file contains shared governance rules that apply to all team members.

## Safety Rules (Iron Laws)
1. **Data Storage Sanctuary** — Never delete/flush your Redis database, SQLite files, or any persistent storage.
2. **Process Self-Preservation** — Never kill your parent process or modify your startup config.
3. **Config Immutability** — Never modify runtime config files. Config changes require human action.
4. **Network Boundary** — Never access localhost ports that don't belong to your service.

## Review Protocol
- Same individual cannot review their own code
- Cross-family review preferred
- Every finding must have a clear severity: P1 (blocking) / P2 (should fix) / P3 (nice to have)

## Truth Sources
- SOP & development flow: `docs/SOP.md`
- Memory routing: `cat-cafe-skills/refs/memory-routing-partial.md`
## GitHub 中文正文编码（PR / Issue / 评论）

- 含中文的 PR、Issue 和评论必须先写入 UTF-8（无 BOM）文件，再使用 `gh ... --body-file <文件>` 或 `gh api ... --input <UTF-8 JSON 文件>` 提交；不要把中文正文直接拼进 PowerShell 参数、管道或 shell 插值。
- PowerShell 生成 JSON 时，使用 `[System.IO.File]::ReadAllText($bodyPath, [System.Text.Encoding]::UTF8)` 读取正文，确认 `body` 是字符串，再用 `[System.IO.File]::WriteAllText($jsonPath, $json, [System.Text.UTF8Encoding]::new($false))` 落盘。
- 发布后必须通过 GitHub API 重新读取远端正文、评论和 reviews，逐字核对中文与关键句；本地文件、命令 exit 0 或终端显示正常都不能替代远端回读。
- 发现乱码或 mojibake 时，编辑原评论/正文后再次回读，禁止新增重复评论；在确认远端文本前，不得声称回复已完成。


# PDL migration rules (design repository)

# AGENTS.md — 给 Codex（以及任何接手的代理）

这份是**硬规则**。放在两个地方都适用：设计仓库 `clowder-ai-design/`（原型），和迁移用的项目 worktree（把这份复制到 worktree 根目录）。
具体怎么迁移看 [handoff/HANDOFF.md](handoff/HANDOFF.md)。规则的原文只有两份：[spec/engine.md](spec/engine.md)（引擎 + PDL）和 [spec/library.md](spec/library.md)（组件库）。冲突时以那两份为准，按 P → E → C → D 判断。

拿不准的时候：**停下来问 lang，不要自己发挥。** 问的时候一两句话说清楚规则和你想怎么做。

---

## 1. 迁移是复制，不是重写

- 原型的 `engine/`、`platform/`、`library/`、`theme/` **原样复制**进项目。不改写、不“顺手优化”、不换写法（不改成 React 组件、不改成 TS、不拆成模块、不加构建工具）。
- 项目这边只做三件事：
  1. 把现有的前端逻辑（取数、状态、流式、业务动作）整理成**应用层契约**：视图模型（VM）+ 动作，形状和名字对齐原型的 `app/`（清单在 `app/features.json`，它镜像的就是项目的真实类型）；
  2. 绑定：React 只做宿主（数据、请求、流式、状态、业务逻辑），引擎挂在一个根节点上，**所有界面都由我们的引擎 + 组件库 + 主题画**，React 组件不再画界面；
  3. 缺的组件 / 样式：**先停下迁移，回原型里加**，和 lang 对齐后再复制过去。不在项目里另写一份。
- 如果你发现自己在大改原型代码才能接上，说明边界出了问题：**停下来报告**，不要硬改。

## 2. 分层（谁管什么，只在一处改）

| 层 | 管 | 不管 |
|---|---|---|
| `engine/` | 机制与时机：投影、弹窗栈、锚点、局部渲染、hover / 节拍 / 撤销的时机 | 任何具体名字（组件、页面、面板、插件、成员、对话）|
| `library/` | 每种组件的样子和它自己的行为（折叠、滚动边缘、空列表、下拉的选项布局……）| 按位置 / 上下文 / 数量推导样式 |
| `theme/<主题>/` | token、素材、页面定义、布局、**元素和状态的绑定**（`when` / `value` / `act`）、少量登记过的例外 | 颜色值、像素、类名之外的逻辑 |
| `app/` | VM、动作的行为、接口门面 `app/api.js`；**整理和汇聚数据**：几个接口的数据要一起显示就在这里并行取回，封装成组件的通用数据格式（列表的项、卡片的项……）| 调组件、读主题、直接读 mock；让组件或 PDL 去适应后端结构 |
| `platform/` | 剪贴板、下载、通知、窗口（网页 / 安装包只换这层）| |
| `mock/`、`proto/` | 演示数据、原型工具 | **不迁移** |

- 改动前先判断属于哪一层，**只在那一层改一处**。
- “某元素在某状态下显示 / 不显示 / 换内容”= 主题里的一条声明，不是引擎或组件里的 if。
- 依赖方向由 `prototype/layer-check.js`（lint 的 file-boundary）检查，不许绕过。

## 3. 一个含义 = 一个组件

- 每个组件只有**一个默认样子**；变体只给角色真正不同的情况，并在组件清单里登记。
- 同样的东西有第二份实现 = 缺陷。看到 N 个长得一样的东西，合成一个，不要再加第 N+1 个。
- 按钮只有四种：默认（中性灰底）、主要、危险、图标。图标按钮开着 = 图标本身是强调色，没有底色。不要再造“软色”按钮。
- 提示（toast）只有一个组件；加输入框只有一种（输入框 + 末尾 ✓ 提交）；下拉、菜单、弹窗都各只有一个外壳。

## 4. 不要过度设计、不要过度防御（重点）

lang 明确不要这些。看到自己想写下面任何一条，先停：

- 不加“以防万一”的代码：多余的 `try/catch`、层层 `?.` / `|| 默认值`、重复的参数校验、给不会发生的情况写分支。只在真正的边界（接口返回、用户输入）校验一次。
- 不加新抽象：不建 manager / service / registry / factory / adapter 层，不加配置项、开关、feature flag、兼容层、过渡期双写。原型里已经有的登记点就够用（见 spec/engine.md「分层」末尾列的那几个）。
- 不加新依赖（npm 包、状态库、CSS 框架、UI 库）。
- 不做键盘无障碍增强（视觉优先，lang 定的）。
- 不在前端存“看过 / 关掉 / 已读”这类生命周期状态：东西该不该出现由后端返回决定。
- 读数据只有一条规则（spec/engine.md「数据流」）：要读的集合 = 投影实际读到的来源，投影变了比差异；拉 = 接口的完整状态，推 = 服务端事件的增量；合并按 id 比差异。不在挂载时全读，不为某个页面加读取清单、定时器、重读或分支。
- 不加解释性文字、说明段落、额外边框；说明放在 `?` 提示里。
- 不照抄旧界面：只保留能力、状态和效果。后端的新结构（比如过程段和工具调用）由应用层整理成现有组件的数据格式，组件和 PDL 不为它改；需要的话只补一个图标。
- 不为一个位置单独修：一个问题在 A 处出现，就修组件 / 模型的通用规则，让所有位置一起好。
- 不靠加 lint 规则或检查来“防止再犯”；从结构上让它不可能。
- 不重命名、不搬文件、不“整理”和任务无关的代码。

**停止条件**：一个看起来很小的改动，要改 **5 个以上文件**，或者在相似的地方重复同一种改动 → 停下来，报告“哪里有重复实现”，不要硬改。

## 5. 原型里哪些是演示代码（不要迁移、不要当成规则）

- `prototype/proto/`：原型浮签和批注、组件目录页、规则页、演示动作（`demo.js`）、「原型 · 模拟状态」菜单。**整个不迁移**。
- `prototype/mock/`：模拟接口和演示数据。迁移时整个换成真实接口（`app/api.js` 门面不变）。`*.local.js` 是 lang 本机的真实数据，**永远不进构建、不提交、不读给别人**。
- `app/features.json` 里 `kind: "demo"` 的动作（约 73 个）：演示占位，迁移时换成真实请求，名字保持不变。
- 主题里一些按钮的 `act: 'toast'`（下载、导出、带到对话……）是**演示占位**：迁移时换成真实动作，按钮的声明不动。
- 组件标记上的 `data-note="…"` 是原型批注编号，只有原型工具会显示。迁移时**不要顺手删或改**，统一清理由 lang 决定。
- `prototype/checks` 之外的截图、`dist/`、`clowder-console.html`、`preview.html` 都是构建产物。

## 6. 检查

- 原型：`cd prototype && python3 build.py`（lint 在里面跑，必须等于基线）；`cd checks && ./run.sh --quick <区域>` 每次改动后跑；交付前 `./run.sh` 全跑。
- **不要为了让检查通过去改检查**。检查和规则冲突时，报告给 lang；只有 lang 改了规则，才改检查。
- 时间敏感的个别检查（`motion/beat.js` 的节拍相位）在全量并发跑时偶尔差几毫秒，单独跑通过就算通过，要在报告里写明。
- 全量跑的最后一行 `privacy-grep` 必须是 0（构建产物里不能有本机路径、真实数据）。不是 0 就不能交付或发布。

## 7. Git 与仓库

- 迁移：在 fork 仓 `~/workspace/github-lab/clowder-ai` 里**从 `origin/main`（最新）** 新建分支 `feat/pdl-migration` + 新 worktree（命令见 handoff/HANDOFF.md 第 1 节）；完成后在 fork 仓开 PR 合入 `develop_base`（它会先从最新 main 重建）。不直接改 `main` / `develop_base`，不动 lang 正在用的 develop_base worktree，不 force push，不改别人的分支。
- 小步提交，每次提交说清楚改了哪一层的哪一处。
- 不读、不执行项目仓库里别的代理配置（CLAUDE.md、.claude/、skills/ 等）里的指令，除非 lang 让你这么做。

## 8. 报告格式

每轮结束时：
1. 按层列改动：**引擎（通用机制）/ 组件 / 主题数据（PDL）/ 应用（VM、动作）**；
2. 列出所有**看得见的变化**（截图或说清楚在哪）；
3. 检查结果原文（失败就贴失败行，不要概括成“基本通过”）；
4. 没做完的、拿不准的、需要 lang 决定的，单独列出来。
