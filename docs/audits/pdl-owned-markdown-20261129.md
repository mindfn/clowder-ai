# Owned Markdown 增量迁移核实

项目基线 `45694512d8cad054946fd9e798c14c7adabbb1f8`；原型来源 `21d2d0b78448b9f8bae831a77add7344b662630c`（v2 修复 `7ded538`、补回折叠说明 `673f457`、取值器契约注释）。这是 fork 增量，不重做初次迁移。

engine 13、library 54、platform 2、打包 themes 69，共138个文件从原型复制，逐文件字节及 SHA-256 核对；未在项目重写组件。不复制 app/mock/proto 演示实现。应用移除 chatMarkdown/msgMd 提前解析，将 Markdown 原文交给正文组件；引用、回复、刻度摘要注明格式。

## 测试契约更新

这三项项目单元测试经 Opus 明确授权更新。原型基线 checks/references 与 stick-end 未改。

| 项目 runtime.test 测试 | 原断言 | 新断言及保留意图 |
| --- | --- | --- |
| retains settled message projections | 变化后的 VM.html 包含正文 | 原始 md 正确且正文组件最终 DOM 有新内容；未变消息投影和节点保持原引用 |
| renders message Markdown | 操作 chatMarkdown/msgMd 缓存并计数 | 20次投影及未变化推送不解析；追加只解析变化尾部，正文和已完成段落节点不换，未变消息节点不换 |
| coalesces chat | Changed reply 的消息节点必须替换 | 外壳相同且正文 DOM 含 Changed reply；一次合并绘制及同步动作的断言保留 |

第三项原先显示 TypeError/name，是 Chai 打印 DOM 断言差异时的二次错误；临时诊断栈指向 inspectClass，实际断言是节点应被替换，非应用读取名字失败。

## Getter 来源核实

AST 遍历项目 pdl-app 与原型 app 的对象取值器及 Object.defineProperty/defineProperties，共24项。4项返回的视图值依赖可变外部来源，已改为每份 VM 第一次读取时计算并保留结果（包括 undefined）；后续新 VM 取当前数据。不提前读取关闭表单，不新增登记表或框架。

原生伙伴 preferences 曾让旧 VM 随 catalog 回执/表单变化读到新值，导致新引擎看不出变化，力度选项未绘制。新增检查验证旧值固定、新 VM 更新，并验证目录来源在第一次读取前未被登记、读取后才登记；原生伙伴原有测试不改。

| 层 | 文件:行 / getter | 结论与来源 |
| --- | --- | --- |
| prototype | `cafe.js:409` / `'inbox'` | 安全：Getter belongs to tracked S state, whose values are serialized by stateSnap; not an untracked returned view object. |
| prototype | `workspace.js:40` / `'panel'` | 安全：Getter belongs to tracked S state, whose values are serialized by stateSnap; not an untracked returned view object. |
| prototype | `workspace.js:84` / `min` | 安全：Live RESIZERS control configuration for drag limits, not view data retained by vmSame. |
| prototype | `workspace.js:96` / `min` | 安全：Live RESIZERS control configuration for drag limits, not view data retained by vmSame. |
| project | `chat.js:706` / `tasksOpen` | 已修：Each returned VM caches its first lazy result in a local held object; undefined is cached too. |
| project | `chat.js:717` / `worksCount` | 已修：Each returned VM caches its first lazy result in a local held object; undefined is cached too. |
| project | `chat.js:725` / `running` | 已修：Each returned VM caches its first lazy result in a local held object; undefined is cached too. |
| project | `members.js:1682` / `preferences` | 已修：Each native partner VM computes preferences once on demand; subsequent VM computes from current form/catalog. |
| project | `planning-data.js:215` / `phases` | 安全：phases closes over the immutable board owner receipt captured at boardModels() creation, not the current global owner. |
| project | `project.js:11` / `input` | 安全：projectChatData input facade used by the host projection function, not returned as a VM result. Projection produces view values before vmSame tracking. |
| project | `project.js:15` / `threads` | 安全：projectChatData input facade used by the host projection function, not returned as a VM result. Projection produces view values before vmSame tracking. |
| project | `project.js:18` / `projectPins` | 安全：projectChatData input facade used by the host projection function, not returned as a VM result. Projection produces view values before vmSame tracking. |
| project | `project.js:21` / `projectNames` | 安全：projectChatData input facade used by the host projection function, not returned as a VM result. Projection produces view values before vmSame tracking. |
| project | `project.js:25` / `cloudRecoveries` | 安全：projectChatData input facade used by the host projection function, not returned as a VM result. Projection produces view values before vmSame tracking. |
| project | `project.js:193` / `'panel'` | 安全：Getter belongs to tracked S state, whose values are serialized by stateSnap; not an untracked returned view object. |
| project | `project.js:266` / `min` | 安全：Live RESIZERS control configuration for drag limits, not view data retained by vmSame. |
| project | `workbench-data.js:229` / `fileDraftDirty` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:233` / `worktrees` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:236` / `tasks` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:257` / `files` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:277` / `filePage` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:336` / `git` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:441` / `exec` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |
| project | `workbench-data.js:444` / `cafeWsRecall` | 安全：Intermediate model facade; project.js bindings read the named property before returning its result to VM tracking. The facade itself is not returned. |

planning-data phases 的安全前提是 boardModels 捕获的 owner receipt 不被后续原地修改；其闭包不读取当前全局 owner。workbench 模型门面先按名称取字段，返回的是字段值，门面本身不进入 VM 缓存。S 的计算属性由 stateSnap 捕获，拖动配置 getter 不属于视图返回值。

## 检查及尚未满足的合入条件

初次项目 PDL 全测：87文件，890 PASS / 6 FAIL / 2 unhandled。同一 worktree 在45694512d8上的8项对照：7 PASS / 1 FAIL / 2 unhandled；失败为 composer-publish 的 Unexpected token export，两个继承异常是 members.js 的 map、accounts.js 的 providers。完整日志保留于本 worktree 忽略的测试缓存目录。没有修改这项继承检查。

新 v2 包检查与正文相关原型检查合计48/0/0，privacy0，lint等于原型基线。项目取值器及原生伙伴、合并推送、正文、v2 专项7项通过。全量项目最终结果待修复后再次核实。

更广的应用写入初次扫描有1948个语法候选（含动作登记、事件处理、局部累加和UI状态，并非1948个缺陷），仍需逐条完成来源分类，当前不宣称静态清零。

迁移PR合入仍需：原型最终合入；项目应用静态写入清单无待定；迁移后的feature实例上修改检测干净；lang在3013明确体验确认。3013尚未启动，测试目前只用合成数据和模拟接口，未连接运行实例数据。运行实例代码和进程未由这轮迁移修改。
