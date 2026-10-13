<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

# 概要设计

## 目标与交付状态
为 Issue #1 拟定一个桌面 VS Code 最小纵向 MVP：绑定当前项目，启动或连接真实 `@deepseek-ai/dsh`，完成至少两轮连续对话，展示一次真实只读工具调用，关闭并重新打开 VS Code 后恢复同一原生会话，并明确反馈错误与断线。

本轮仅交付概要设计提案，不表示已开发、联调、批准或发布。概要评审通过后才能进入详细设计；功能验收必须依据真实 DSH、桌面操作和脱敏证据，不能用原型、CI 成功或聊天记录回显替代。

## 已读取事实与证据边界
- Issue 指定运行时为 `@deepseek-ai/dsh`，禁止以 Nous Hermes 替代，并要求优先核实、复用原生协议和已有实现。
- 已读取仓库快照中的 `package.json`、`src/extension.js`、`src/project.js`、测试及四份说明文档。扩展版本为 `0.1.0`，VS Code 引擎约束为 `^1.95.0`；这些不是 DSH 版本。
- 当前源码实现项目绑定、远端只读查询、打开 Discussions 和经人工确认触发执行仓库的 connectivity workflow，没有持续聊天实现。`verifyBinding` 返回的是远端默认分支，不是本地当前分支。
- 快照未提供 `@deepseek-ai/dsh` 的锁定版本、包清单、原生客户端文档、ACP 能力声明或会话恢复实测。因此，当前不能确认 DSH 是否支持 ACP、如何启动 ACP 服务、是否支持事件流及原生恢复，不能引用其他 Agent 的 ACP 文档补齐这些事实。
- 上游审计文件记录的执行仓库提交 `10831645447f1aecd8b3689ad6e73fa2916e5f5e` 是路由基线，不是 DSH 包版本。Issue 将上游路由列为已验收复用输入，而本仓库 README 仍记录目标仓库原生调度待联调；两者不能混为同一验收结论。本轮未读取链接正文。

## 版本路径
仅规划 MS-01。第一项实施输入必须形成带来源、精确版本和能力实测的协议证据包；能力不足时阻断里程碑，而不是用模拟实现补足。Discussion 写入、跨仓库任务调度、Developer/Test Agent 编排、AHP/微信与多端同步留在后续路线图。

## MVP 里程碑

- MS-01 · 真实 DSH 项目内持续聊天与原生恢复：用户在一个明确绑定的项目内完成两轮真实聊天、看到只读工具执行，并在重启 VS Code 后恢复同一原生会话；错误和上下文冲突不会被静默掩盖。

## 模块导航

| 模块 | 职责与边界 | 涉及里程碑 | 上游模块 |
|---|---|---|---|
| [MOD-01 · 原生 DSH 协议与运行时桥接](Issue-1-Overview-Run-38188700247-MOD-01) | 核实指定 DSH 的真实客户端能力并实现本机桥接；管理连接、原生会话、连续 turn、工具事件和授权，提供恢复及断线反馈。；不拥有项目绑定、不自行选择仓库、不调度 GitHub Actions、不同步 Discussion、不替换 Agent。所有发送使用 MOD-02 提供的已验证上下文；协议未核验时拒绝建立运行会话。 | MS-01 | 无 |
| [MOD-02 · 项目会话工作台与验收交付](Issue-1-Overview-Run-38188700247-MOD-02) | 保留现有项目绑定能力，生成显式项目上下文，维护会话索引与请求台账，提供聊天、工具授权、恢复及错误交互，并拥有端到端验证与交付文档。；不解析或自行实现 DSH 原生协议，不持有原生会话事实内容，不将聊天自动公开到 GitHub；远程执行仍由已有人工确认入口或原生 Assign to Agent 路由承担。 | MS-01 | MOD-01 |


## 跨模块总体设计

## 一、用户闭环与范围
目标用户是在桌面 VS Code 中绑定 GitHub 项目的开发者或需求负责人。入口拟为命令 `DSH Workspace: Open Chat`，操作路径为：确认项目与信任状态 → 检查真实 DSH 运行时 → 启动或连接会话 → 发送第一轮消息 → 显式授权一次只读工具调用并查看事件 → 发送第二轮消息 → 关闭并重开 VS Code → 恢复原会话继续对话。

MS-01 必须是真实可交互增量。原型仅解释布局、加载、错误和授权状态，不能承担功能验收。MVP 只允许本机、单活动会话、单轮在途请求、一个明确选定的 Git 工作目录；多根工作区要求用户选择目标绑定，不按活动编辑器隐式切换项目。

不做远程聊天服务器、自动工厂调度、Discussion 写入、自动创建 Issue、PR 或仓库修改。保留已有 Setup Project、Check Project、Open Discussions、Run Existing Agent Workflow、执行仓库关联与查看命令的语义及人工确认边界。

## 二、先核实原生接口，再选择宿主
目前原生接口结论是“未证实”，不是“没有”。拟定核验清单：安装包的 `package.json` 与锁文件、精确版本与完整性值、该版本官方 README/客户端文档、该版本实际帮助输出，以及真实客户端交互的脱敏日志。每条能力记录来源位置、版本、声明、实测结果及限制；没有实际材料的单元保持 unknown。

能力对照至少覆盖：已有 VS Code 客户端、ACP 初始化及协议版本、其他官方客户端接口、连续会话、文本与工具事件、工具授权、项目目录/上下文注入、断线后的状态查询或重连、原生会话恢复、取消与凭据注入。通用 ACP 中存在某能力不代表 DSH 实现该能力。

选择顺序固定为：优先采用可满足项目绑定与授权边界的 DSH 官方 VS Code 客户端；否则采用经实测支持的 DSH ACP；否则采用经实测支持的其他 DSH 官方客户端接口。若已有界面无法满足契约，才使用最小 Webview 呈现层。不得假设存在 CLI 参数、SDK 方法或 ACP 方法。具体上游命令和消息格式必须由 TASK-01 的证据包确定，详细设计不得绕过此门禁。

若上述路径均不能证明真实工具事件和原生恢复，暂停 MS-01，向负责人提交能力缺口及选择，不切换 Agent、不解析非结构化 stdout 冒充稳定客户端协议，也不以历史消息重新发送冒充原生恢复。

## 三、模块与部署关系
- MOD-01：本地 DSH 运行时桥接。拥有进程或连接生命周期、原生会话标识、协议映射、工具事件及授权状态。
- MOD-02：项目会话工作台。拥有项目上下文快照、项目到会话的索引、界面状态、脱敏证据入口及回归验收。

两模块属于同一 VS Code 扩展，不拆微服务。界面运行在 VS Code 的原生客户端界面或经评估需要的本地 Webview；后端逻辑运行在 Extension Host，与本机 DSH 进程或已核验的本地原生连接通信。本轮不设计 HTTP 服务，也不伪造 HTTP API。页面与后端通过下述内部 IPC 契约对接；原生协议映射由证据门禁决定。

发布单位为一个扩展 VSIX 与其兼容的固定 DSH 版本。DSH 安装方式、平台支持和凭据传入方式须在证据包中核实，安装不在扩展激活时偷偷执行。

## 四、共享模型与所有权
`ProjectContextV1` 由 MOD-02 生成：`schemaVersion:1`；`projectId:string(64位小写SHA-256十六进制)`；`workspaceId:string(同格式)`；`rootUri:string(规范化本机file URI)`；`repository:string(owner/repo)`；`branch:string|null`；`headCommit:string|null`；`contextHash:string(64位SHA-256)`；`verifiedAt:string(UTC ISO-8601)`。所有字段必须存在。分离头时 branch 为 null；无提交仓库 headCommit 为 null。repository 必须通过现有 origin 核验；当前分支来自本地 Git，不沿用 defaultBranch。

workspaceId 对规范化排序后的工作区根 URI 集合计算 SHA-256；projectId 对 workspaceId、选定根 URI 与小写仓库名的规范 JSON 计算 SHA-256。contextHash 对 rootUri、repository、branch、headCommit 的规范 JSON 计算 SHA-256。路径通过 realpath 规范化，Windows 盘符规范化，符号链接别名不生成第二个项目。目录迁移创建新绑定，不自动迁移旧会话。

`SessionBindingV1` 由 MOD-02 保存：`schemaVersion:1`、`projectId`、`workspaceId`、`contextHash`、`contextSnapshot:ProjectContextV1`、`localSessionId:string(UUID)`、`providerSessionId:string(1..256)`、`runtimeVersion:string(1..128)`、`protocolProfile:string(1..128)`、`lastSequence:integer(>=0)`、`status:ready|busy|disconnected|blocked`、`updatedAt:string(UTC ISO-8601)`。providerSessionId 只能来自 MOD-01 的真实原生会话；MOD-01 拥有原生会话内容，工作台索引不是恢复事实来源。

`TurnRequestV1` 包含 `requestId:string(UUID)`、`localSessionId:string(UUID)`、`contextHash:string(64位SHA-256)`、`text:string(1..16000)`；全部必填。请求 ID 在点击发送时生成，断线核对同一发送尝试时保留；新的消息使用新 ID。

`SessionEventV1` 为内部统一事件：`localSessionId`、`sequence:integer(>=1)`、`requestId:string|null`、`kind:text|tool_pending|tool_running|tool_finished|turn_finished|connection|error`、`text:string|null`、`toolCallId:string|null`、`toolName:string|null`、`outcome:pending|running|succeeded|failed|denied|null`、`errorCode:string|null`、`timestamp:string(UTC ISO-8601)`。所有字段出现；工具类事件要求 toolCallId/toolName 非空，错误事件要求 errorCode 非空。详细设计补齐各事件的组合验证规则，不把敏感工具参数默认展示或写日志。

## 五、共享安全、可靠性与协调
- Workspace Trust 未开启或项目 origin 核验失败时禁止启动、发送与工具授权。先核验既有绑定，再使用该绑定，不覆盖 `dshWorkspace.project.v1`。
- 上下文在创建会话、恢复会话及每次发送前重新计算；目录、仓库、分支或 HEAD 改变即阻断旧会话发送，要求创建新会话，不静默跨项目或跨分支复用。给 DSH 的上下文必须使用证据确认的原生机制显式传入并记录脱敏回执；仅在 UI 显示项目名不算继承。
- MVP 仅授权真实读取所选根目录内一个测试文件的工具操作。根外读取、写文件、shell、网络及 GitHub 写操作默认拒绝；原生运行时若无法执行该约束则阻断发布。授权绑定 localSessionId、contextHash、toolCallId 与原生授权请求，不能凭模型文本生成授权。
- DSH 凭据留在原生认证设施；若该版本支持安全注入，才由 VS Code SecretStorage 使用。GitHub 认证继续复用本机 gh；不将 token/API key 放入 workspaceState、聊天上下文、仓库、Webview 或日志。
- 同一会话只允许一个在途 turn。请求提交前先持久化本地请求台账；提交后崩溃标为 outcome_unknown。未知结果不自动重发，先查询或恢复原生状态；原生无可核对机制时只允许用户创建新会话。并发重放按 requestId 阻断，不能声称本地去重能保证上游恰好一次。
- 自动发送重试为 0 次，工具执行重试为 0 次，自动启动重试为 0 次。断线后自动重连最多 1 次、等待 1 秒，并且只在核实原生恢复安全后启用；失败后由用户点击重连。每次手动重连也是一个尝试，不自动重放 turn 或工具。
- 暂定启动/恢复超时 30 秒，发送无事件超时 120 秒；超时标记状态未知并提供诊断，不假定请求已终止。取消只在核验真实取消能力后开放。事件去重以 localSessionId+sequence 为本地展示键，sequence 是桥接器持久化的顺序编号，不冒充原生游标。
- 日志默认仅记录版本、状态、随机本地会话 ID、请求 ID、耗时与错误码。诊断导出需用户预览；删除凭据、消息正文、工具输出和绝对路径。真实工具验收记录使用公开测试夹具，可单独授权导出。

## 六、前后端与文档导航
MOD-02 提供一个聊天工作台页面及完整状态设计；MOD-01 不单独创建页面。后续页面与原型阶段保持本轮的模块、里程碑和任务 ID。全局产物拟为 `docs/design/overview.md`、`docs/design/ui.md`、`docs/design/documentation.md`、`docs/design/protocol-evidence.md`、`docs/design/runtime.md`、`docs/design/project-session.md`、`docs/runbooks/m0-chat.md` 和 `docs/tests/m0-chat.md`。Wiki 目录按范围/里程碑、模块、接口、验收、历史版本导航；来源记录 Issue #1，不伪造来源 Discussion 或发布链接。

## 七、评审与后续详细设计输入
必须由负责人确认的提案：本机单活动会话、分支或 HEAD 改变即新建会话、只读工具权限、原生持久化可用性及诊断保留策略。建议复用一个 Discussion，主题为“DSH 原生客户端能力与 M0 安全边界”，正文区分已知事实、协议证据、候选宿主、恢复缺口和待确认项；当前未发帖。

详细设计前的门禁是：概要获得明确评审确认，协议证据补齐精确 DSH 版本及实际能力，宿主方案确认，原生恢复及授权机制成立。发布前还需满足 MS-01 的完整桌面验收。可信发布流水线的产物链接应由实际运行回填；本设计不声称已获得 Wiki、Pages、截图或日志链接。

## 阅读导航

- [MVP 里程碑、集成验收与发布](Issue-1-Overview-Run-38188700247-Milestones)
- [界面与交互](Issue-1-Overview-Run-38188700247-UI)
- [文档交付](Issue-1-Overview-Run-38188700247-Documentation)
- [按模块的任务索引](Issue-1-Overview-Run-38188700247-Tasks)
- [设计决策](Issue-1-Overview-Run-38188700247-Decisions)


[逐接口契约](Issue-1-Overview-Run-38188700247-APIs) · [页面请求与响应映射](Issue-1-Overview-Run-38188700247-Bindings)
