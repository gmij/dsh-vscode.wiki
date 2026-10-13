<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

[打开本轮交互原型](http://gmij.win/dsh-vscode/previews/issue-1/runs/38188700247/)

![桌面界面](http://gmij.win/dsh-vscode/previews/issue-1/runs/38188700247/desktop.png)

[查看手机界面图](http://gmij.win/dsh-vscode/previews/issue-1/runs/38188700247/mobile.png)

# MOD-02 · 项目会话工作台与验收交付

职责：保留现有项目绑定能力，生成显式项目上下文，维护会话索引与请求台账，提供聊天、工具授权、恢复及错误交互，并拥有端到端验证与交付文档。

边界：不解析或自行实现 DSH 原生协议，不持有原生会话事实内容，不将聊天自动公开到 GitHub；远程执行仍由已有人工确认入口或原生 Assign to Agent 路由承担。

里程碑：MS-01

上游模块：MOD-01

## 模块整体设计

## 模块整体方案
ProjectContextService 在现有 project.js 的 origin 核验基础上读取本地 realpath、工作区身份、当前 branch 与 HEAD；保持 verifyBinding 的返回行为不变，新增独立上下文方法，避免把远端 defaultBranch 当作当前分支。多根工作区始终使用明确选定且已绑定的目录。

SessionRegistry 将本地会话索引存入扩展私有 globalStorageUri 的版本化文件，不提交仓库；索引按 workspaceId/projectId 分区，写入使用临时文件加原子替换及扩展内串行锁。同一项目在第二窗口已有活动所有者时拒绝接管；跨进程采用独占创建的租约文件，过期接管必须先确认旧进程已退出并核对原生会话，不能仅按时间认定安全。保存完整上下文快照与 contextHash，恢复或发送前重算；不匹配时阻断。

TurnLedger 保存 requestId、localSessionId、contextHash、pending/submitted/completed/outcome_unknown 状态和时间戳，不保存消息正文。运行中消息显示来自真实事件，恢复后正文来自经验证的原生历史能力；本地索引不能替代原生恢复。DSH 若没有恢复历史的客户端能力，详细设计必须明确原生客户端如何展示历史并保持同一会话，不能用模拟历史填空。

任务分配预留：TASK-03 为项目与会话存储 backend；TASK-04 为单页工作台 frontend；TASK-05 为 desktop integration；TASK-06 为 documentation。TASK-03 依赖 TASK-01 的能力约束，TASK-04 接入 TASK-02 与 TASK-03，TASK-05 验证真实全链路，TASK-06 汇总实现和验证证据。均只属于 MS-01。

## 前端与界面设计

用户必须在桌面 VS Code 中实际完成聊天、授权、恢复与错误操作，本模块拥有唯一聊天工作台页面及同轮交互原型。
拟定唯一页面 UI-01，逻辑路由 vscode-view:dshWorkspace.chat，由 Open Chat 命令进入。宿主按协议证据决定，不先强制新建 Webview。布局为最大约 880px 的居中紧凑工作台：顶部项目选择与目录/仓库/当前分支摘要、运行时版本及连接状态；中部按轮次显示聊天和可折叠工具卡片；底部多行输入、发送按钮；状态栏提供检查运行时、新会话、恢复/重连与诊断入口。不存在供应商选择和书目区，那是示例业务，不适用于本 Issue。

首屏有真实项目控件、连接状态区及明确的原型标识；业务运行界面不放模拟成功消息。启动检查显示 loading；无绑定或会话显示 empty 并给出具体入口；协议未验证、凭据缺失、断线与上下文漂移显示 error 和可执行下一步；真实 turn 完成显示 success。工具 pending 展示名称、根内相对目标和允许/拒绝按钮，执行中禁用重复授权，完成显示 succeeded/failed/denied。

发送绑定 sendTurn；运行时检查绑定 inspectRuntime；新会话绑定 createSession；恢复绑定 restoreSession；重连绑定 reconnect；工具授权绑定 approveTool；诊断预览确认后绑定 exportDiagnostics。输入 1..16000 字符，空白拒绝；忙碌、未信任、未核验或上下文冲突时禁止发送。单轮等待不隐藏输入正文，失败后保留草稿但不自动重发。

390px 窄窗口采用单列、断行的项目摘要与工具卡片，不横向溢出；键盘能访问所有动作，输入与按钮有标签，连接变化通过 aria-live 温和播报，不强制朗读完整流式消息。原型引用为“本轮 delivery.prototype_html，发布后由可信流水线回填 Pages 链接与截图”；原型只能演示本地 mock 状态，不连接真实后端。原生已有界面若不能满足这些必要操作，应在协议评估后记录缺口再决定最小呈现补充。

### UI-01 · DSH 项目会话工作台

路由：vscode-view:dshWorkspace.chat

布局与组件：
## 入口与宿主
从拟定的 `DSH Workspace: Open Chat` 命令进入。优先复用 TASK-01 核验通过的官方客户端界面；仅在证据确认必要后使用最小 Webview。本页面是操作契约，不代表已选定自定义 Webview 或已实现聊天。

## 紧凑布局
工作台居中，最大宽度约 880px，四周保留适量留白。
1. 顶部项目区：明确选择已绑定项目，显示所选目录、GitHub 仓库、当前本地分支、HEAD 简写与工作区信任状态。分离头显示“分离 HEAD”；无提交显示“尚无提交”。目录可折叠，长路径断行，不把远端默认分支当作当前分支。没有绑定时显示 Setup Project 入口。
2. 运行时与会话区：显示实际 DSH 版本、经核验的 protocolProfile、连接状态及当前会话标识；提供“检查运行时”“新建会话”“恢复会话”“重连”和“诊断”入口。版本或能力未知时明确显示“未验证”，不显示已连接。恢复候选只来自当前项目分区。
3. 聊天区：按轮次展示用户消息与真实 DSH 输出。工具事件嵌入可折叠卡片，显示工具名称、根内相对目标、真实 toolCallId 和 pending/running/succeeded/failed/denied 状态。待授权卡片提供“允许本次只读操作”和“拒绝”按钮；敏感参数和输出默认不展开。
4. 输入区：带标签的多行输入、字符计数与发送按钮，附近显示忙碌、上下文冲突或未知提交结果的解释。保留未发送草稿，不提供自动重发入口。
5. 诊断预览：对话框展示脱敏导出内容及确认按钮；用户确认后由桌面保存对话框选择文件，不静默导出。

## 数据流与权限
项目选择由 Extension Host 验证并生成 ProjectContextV1，页面不能传入任意 cwd。消息与工具状态来自 SessionEventV1，按 localSessionId+sequence 去重呈现；真实恢复后的内容来自已核验的原生历史能力，不从模拟消息或本地索引拼接。切换项目先解除旧视图订阅并清空其消息呈现，再加载目标项目索引，不跨项目展示正文。

## 响应式与可访问性
390px 窄窗口使用单列布局，按钮组换行，工具详情和长标识断行，无横向溢出。所有输入和按钮具有可读标签，键盘可访问授权及恢复入口，状态变化使用 aria-live 温和播报，不朗读整段流式内容。错误区关联具体操作，并将焦点引导到解释或下一步；颜色不是状态的唯一识别方式。

## 原型边界
同轮单文件原型只演示本地 mock 的正常对话、加载、空会话、异常、手动重连、工具授权及恢复状态。首屏使用项目控件、连接状态区和模拟聊天/工具卡片，不使用供应商或书目示例。原型醒目标明“模拟交互，不连接真实 DSH”，不计入 MS-01 功能验收。

原型依据：本轮 delivery.prototype_html，发布后由可信流水线回填 Pages 链接与截图

#### 操作与数据流

- 选择已绑定项目：核对目录、仓库和当前本地分支；未绑定时调用既有 Setup Project 命令，不改变其验证与存储语义。
- 点击检查运行时：通过 inspectRuntime 获取实际版本、协议证据和能力门禁结果；缺少材料时查看具体阻断项。
- 点击新建会话：通过 createSession 由 Extension Host 获取可信上下文并创建真实原生会话；成功后显示绑定和 ready 状态。
- 选择当前项目的恢复候选并点击恢复：通过 restoreSession 提交 localSessionId；只有原生恢复成功才继续使用该会话。
- 输入非空白的 1..16000 字符并点击发送：生成 requestId UUID，从当前绑定读取 localSessionId、contextHash，调用 sendTurn；submitted 仅表示提交确认，等待真实 turn_finished 才显示完成。
- 展开真实工具卡片：核对工具名称、目标和状态；待授权时通过 approveTool 允许或拒绝本次操作，携带 localSessionId、contextHash、toolCallId 和 decision。
- 断线后点击重连：通过 reconnect 核对当前上下文与原生会话状态，不重发消息或工具；未知提交结果保持阻断。
- 上下文漂移时查看旧会话阻断原因，并明确点击新建会话；不静默复用旧会话。
- 点击诊断：先预览脱敏内容，再通过 exportDiagnostics 提交 localSessionId 和 previewConfirmed=true，选择保存位置；取消预览或保存不产生导出。

#### 界面状态

- loading
- empty
- error
- success
- loading：检查、启动或恢复过程中展示阶段说明并禁用重复操作；turn 在途时禁用发送，不清空草稿，不把部分输出标为完成。
- empty：无项目时提供 Setup Project；有项目但无会话时提供检查运行时和新建会话；已连接但无消息时显示输入引导，不填充模拟历史。
- error：显示结构化错误码与脱敏说明。AUTH_REQUIRED 引导原生认证；PROTOCOL_UNVERIFIED 阻断启动；CONTEXT_MISMATCH 阻断旧会话发送；DISCONNECTED 提供重连；OUTCOME_UNKNOWN 提示先核对状态且禁止重发。
- success：分别展示检查通过、会话 ready 和真实 turn 完成；发送回执 state=submitted 不触发完成提示，工具成功不等同于整轮完成。
- tool_pending/tool_running/tool_finished：授权只针对真实原生待处理调用；授权提交后禁用重复按钮，真实事件决定 succeeded、failed 或 denied。
- blocked：未受信任、origin 不符、协议未验证、租约冲突或上下文漂移时禁止启动、发送及授权，并显示明确下一步。

#### API/任务契约映射

- 内部 IPC inspectRuntime → MOD-01.inspectRuntime；响应 ProtocolEvidenceV1 绑定运行时版本、protocolProfile、能力与门禁状态。非 HTTP，不引用或虚构 API-ID。
- 内部 IPC createSession，payload={} → MOD-02.createBoundSession；Extension Host 生成 ProjectContextV1。响应 SessionBindingV1 绑定当前会话和连接状态。
- 内部 IPC restoreSession，payload.localSessionId=恢复候选.localSessionId → MOD-02.restoreBoundSession；响应 SessionBindingV1 更新当前绑定，原生恢复失败不替换为新会话。
- 内部 IPC sendTurn，payload=TurnRequestV1 → MOD-02.sendBoundTurn；requestId 来自本次发送 UUID，localSessionId/contextHash 来自当前绑定，text 来自输入框。响应 requestId/state 更新提交状态，不表示完成。
- 内部事件 SessionEventV1 ← MOD-01.observe；text 更新聊天区，toolCallId/toolName/outcome 更新工具卡片，connection/error 更新状态区，turn_finished 结束当前轮次。
- 内部 IPC approveTool，payload={localSessionId,contextHash,toolCallId,decision} → MOD-01.resolveToolApproval；字段来自当前绑定、真实待授权事件及用户选择。响应 accepted 表示授权处理回执，工具结果仍由事件确定。
- 内部 IPC reconnect，payload.localSessionId=当前绑定.localSessionId → MOD-01.reconnect；Extension Host 重算 ProjectContextV1。响应 NativeSessionRefV1 经控制器核对后更新连接状态，不重放 turn。
- 内部 IPC exportDiagnostics，payload={localSessionId,previewConfirmed} → MOD-02.chatController 诊断导出处理；仅预览确认后提交。具体导出返回 DTO 在后续详细设计中明确，不假定现有原生接口支持导出。

#### 界面验收

- 真实桌面入口可完成项目确认、运行时检查、新建会话、两轮发送、一次真实只读工具授权及重启后恢复；具体运行证据由 TASK-05 提供，浏览器原型不算功能通过。
- 页内每个动作均绑定已声明的内部 IPC 或既有命令，无 HTTP 请求和伪造 API-ID；创建会话的目录及权限不能由页面绕过 Extension Host 注入。
- 两轮及恢复后继续对话显示相同真实 providerSessionId；恢复失败明确反馈，不靠重新发送历史或显示本地模拟消息冒充恢复。
- 工具卡片来自真实工具事件，拒绝、重复授权、越界读取和工具失败均有可见结果，不根据模型文本推断工具调用。
- 加载、空、错误、成功均可观察；submitted、部分输出、turn_finished 与 outcome_unknown 不混淆，断线不自动重发。
- 切换项目或 branch/HEAD 漂移阻断旧会话发送；不显示其他项目的消息，未受信任及租约冲突时不可启动或授权。
- 诊断必须先预览并确认，不导出凭据、私有消息正文、工具输出或绝对路径；既有 workflow 人工确认和 Discussion 只读边界保持不变。
- 桌面与 390px 窄窗口无横向溢出，所有核心操作可由键盘完成，状态有文本说明和适当播报。
- 同轮原型可点击演示正常、加载、空、异常和手动重连，但明确标注模拟，不声称已实现、已部署或已业务验收。

## 后端设计

本模块在 Extension Host 内负责可信项目上下文、私有会话索引、请求台账和 IPC 校验，不能把权限与路径验证放在界面中。

拟定文件为 src/projectContext.js、sessionRegistry.js、turnLedger.js、chatController.js，并以最小改动接入 src/extension.js。保留 project.v1 及所有现有命令，新增命令不能改变已有 connectivity 目标仓库或跳过确认。

存储路径为 globalStorageUri 下 sessions/v1/<workspaceId>/<projectId>/，内容仅索引、上下文快照、脱敏元数据和请求状态；不存认证信息或消息正文。唯一约束为 localSessionId、同一索引分区内 providerSessionId，以及 localSessionId+requestId；状态写入采用串行锁和原子替换。损坏文件隔离备份并阻断恢复，不能偷偷重置。

租约文件使用独占创建，内容包含随机 ownerId、进程标识和创建时间；默认不按时间抢占。检测到冲突时提示关闭其他窗口；用户确认接管后仍需证明旧持有者退出及重新核对原生状态。跨窗口同一会话并发发送不得绕过单在途门禁。

上下文每次发送前重算，所有工具批准再次校验 contextHash。自动存储写入重试为 0，失败阻断上游发送；提交后更新失败保留台账与 outcome_unknown，下一次启动核对而非重放。导出必须预览确认，文件由用户选定，日志脱敏后才能写出。

## 前后端与跨模块契约

- [IPC-02 · ProjectSession.createBoundSession](Issue-1-Overview-Run-38188700247-IPC)

- [IPC-03 · ProjectSession.restoreBoundSession](Issue-1-Overview-Run-38188700247-IPC)

- [IPC-04 · ProjectSession.sendBoundTurn](Issue-1-Overview-Run-38188700247-IPC)

- [IPC-07 · ChatController.exportDiagnostics](Issue-1-Overview-Run-38188700247-IPC)

[完整接口目录](Issue-1-Overview-Run-38188700247-APIs) · [页面参数映射](Issue-1-Overview-Run-38188700247-Bindings)

### 内部程序接口

## 内部程序接口与 UI IPC，非 HTTP
`getCurrentContext() -> ProjectContextV1`：来源是现有 project.v1 绑定与本地 Git；没有绑定、未受信任、origin 不符时失败。`listBindings(context) -> SessionBindingV1[]` 只返回该 workspace/project 的索引，允许空数组。

`createBoundSession(context) -> SessionBindingV1` 调用 MOD-01.openSession，再生成 localSessionId(UUID) 并原子保存索引。保存失败不得允许发送，保留诊断并关闭本扩展新建的连接；不擅自删除原生会话。

`restoreBoundSession(localSessionId:string(UUID)) -> SessionBindingV1` 从本项目索引读取，重算 context，调用 MOD-01.resumeSession；失败保留原索引与错误，不改成新会话 ID。

`sendBoundTurn(request:TurnRequestV1) -> {requestId:string(UUID), state:'submitted'}`：重算上下文、获取单在途所有权、先落 pending 台账再调用 MOD-01.submitTurn；按真实回执更新 submitted，完成事件更新 completed，无确定结果更新 outcome_unknown。

工作台 IPC 请求包统一为 `{id:string(UUID), action:'inspectRuntime'|'createSession'|'restoreSession'|'sendTurn'|'approveTool'|'reconnect'|'exportDiagnostics', payload:object}`，所有字段必填且拒绝额外字段。每个 action 使用独立 DTO：inspectRuntime 与 createSession 为空对象；restoreSession/reconnect 包含 localSessionId；sendTurn 使用 TurnRequestV1；approveTool 包含 localSessionId、contextHash、toolCallId、decision；exportDiagnostics 包含 localSessionId 和 previewConfirmed:boolean。创建会话的上下文只能由 Extension Host 生成，不能由界面传入任意 cwd。

IPC 成功响应含 id、action 和该内部方法的准确返回 DTO；失败含 id、action 与 RuntimeErrorV1，使用两个独立验证器而非模糊任意对象。事件订阅传递 SessionEventV1。Webview 场景执行严格消息验证、来源检查和 CSP；若复用原生客户端则实现同样的逻辑绑定，不能要求其提供未核验的 API。后续页面与绑定记录引用以上 action，不新增虚构 HTTP 接口。

## 文档交付

- docs/design/project-session.md：项目标识算法、会话索引、状态台账、存储/租约与恢复边界。
- docs/design/ui.md：UI-01 布局、动作与 IPC 绑定、校验、权限、状态、响应式和可访问性。
- docs/design/documentation.md：全局及模块文档清单、来源 Issue、版本导航和验收责任。
- docs/runbooks/m0-chat.md：真实 DSH 安装前提、VSIX 安装、项目绑定、两轮对话、工具授权、恢复、发布及回滚。
- docs/tests/m0-chat.md：真实环境、夹具、操作步骤、异常场景、脱敏日志与截图证据清单。
- docs/design/overview.md：本概要基线、MS-01 与模块导航；后续 Wiki 关联 Issue #1 和实际可信产物链接。

验收：
- 按文档可以在真实桌面 VS Code 和锁定 DSH 版本上复现 MS-01，不依赖静态 mock。
- 说明默认分支与当前本地分支的差别、跨项目阻断及未知提交状态，不将历史回显称为原生恢复。
- 文档清单覆盖操作、接口、配置、测试、发布与回滚，且与模块/任务 ID 和 IPC 一致。
- 截图与日志仅使用实际运行证据；没有真实链接时保留待流水线回填说明，不声称已发布或已业务验收。

## 模块内任务

- TASK-03：实现可信项目上下文、会话索引与提交台账；backend；MS-01
- TASK-04：接入单页聊天工作台与受控桌面操作；frontend；MS-01
- TASK-05：验证真实桌面闭环、异常与旧功能回归；integration；MS-01
- TASK-06：完成模块文档、操作验收与发布回滚指南；documentation；MS-01

# 任务输入输出与执行契约

## TASK-03 · 实现可信项目上下文、会话索引与提交台账

保留现有项目绑定，建立项目隔离和持久化约束，为发送与恢复提供确定的本地前置条件。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| baseline | DesignImplementationBaselineV1 | TASK-01.baseline | True | projectStorageKey 为既有 project.v1 键；不得修改既有 verifyBinding 返回语义和 connectivity 人工确认行为。 |
| protocolEvidence | ProtocolEvidenceV1 | TASK-01.protocolEvidence | True | gateStatus=passed；明确原生会话标识、恢复及状态核对限制，存储设计不能声称具有证据未支持的上游去重能力。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| projectSessionServices | ProjectSessionArtifactV1 | TASK-04、TASK-05、TASK-06 | 固定对象字段为 files:string[]、dtoContractPath:string、storageSchemaVersion:integer、storageLayout:string、regressionRecordPaths:string[]。storageSchemaVersion=1；files 指向 projectContext.js、sessionRegistry.js、turnLedger.js；dtoContractPath 完整定义 ProjectContextV1、SessionBindingV1、TurnRequestV1 及台账字段 requestId/localSessionId/contextHash/state/createdAt/updatedAt，其中 state 为 pending\|submitted\|completed\|outcome_unknown。存储不含凭据与消息正文。 |

### 处理步骤

1. 新增 src/projectContext.js，复用 origin 验证但独立读取本地 branch 和 HEAD；未受信任、无绑定或 origin 不符时阻断。
2. 对选定目录执行 realpath 规范化；按概要固定算法派生 workspaceId、projectId、contextHash。分离头 branch=null，无提交 headCommit=null；不得用 defaultBranch 替代。
3. 新增 sessionRegistry.js，以 globalStorageUri/sessions/v1/<workspaceId>/<projectId>/ 分区保存 SessionBindingV1；使用临时文件加原子替换和扩展内串行锁。
4. 对 localSessionId、分区内 providerSessionId 及 localSessionId+requestId 执行唯一性校验；listBindings 只返回当前分区。
5. 使用独占创建租约文件维护单窗口所有权，租约含 ownerId、进程标识和创建时间；不按时间自动抢占，接管须确认旧所有者退出并核对原生状态。
6. 新增 turnLedger.js；发送前重算上下文并落盘 pending，真实提交回执后转 submitted，完成事件转 completed，提交后不确定状态转 outcome_unknown。
7. createBoundSession、restoreBoundSession 和 sendBoundTurn 的运行时依赖作为显式注入的内部接口定义，不冒充 TASK-02 的产物；真实组合接线由 TASK-04 完成。
8. 目录、仓库、branch 或 HEAD 变化即阻断旧会话发送；保留旧索引，新会话需明确操作；原 project.v1 键保持不变。

### 验收条件

1. ProjectContextV1 与 SessionBindingV1 全字段及可空规则一致，当前分支来自本地 Git。
2. 每次恢复和发送重算指纹；跨目录、仓库、分支及 HEAD 漂移均不能静默复用旧会话。
3. 既有 project.test.js、项目绑定和命令语义保持兼容；私有存储没有消息正文或认证信息。

### 测试场景

1. 指纹测试：路径别名规范化、工作区根排序、Windows 盘符、分离头和无提交仓库。
2. 隔离测试：项目 A/B 会话索引互不可见；branch 或 HEAD 变化拒绝旧会话。
3. 持久化测试：原子替换前崩溃、提交后更新失败及损坏文件均不引发自动重放。
4. 并发测试：两个进程争用租约只有一个获得所有权，未知旧所有者状态禁止接管。
5. 回归：运行原有 project 测试并验证 project.v1 不被覆盖。

### 异常、重试与幂等

- 场景：上下文漂移、未受信任或跨项目恢复；行为：阻断启动、恢复、发送和授权；不返回其他项目的正文或绑定，提示重新绑定或明确新建会话。；重试：自动重试 0 次；用户修复或新建后重新计算上下文。；幂等：相同规范化工作区、根目录、仓库及 Git 状态产生相同指纹；符号链接别名不产生第二项目。
- 场景：索引或台账部分写入、文件损坏；行为：原子替换前失败保留旧文件；损坏文件隔离备份并阻断恢复。pending 写入失败不得提交原生请求，不能静默重置存储。；重试：存储自动重试 0 次。；幂等：唯一键校验和串行写入防止重复记录；隔离文件保留诊断，不覆盖原生会话。
- 场景：提交后状态更新失败或 Extension Host 崩溃；行为：保留未完成台账，重启后作为待核对请求处理；无原生确定状态时转 outcome_unknown 并阻断重发。；重试：自动请求重放 0 次；人工核对不重新执行工具。；幂等：相同 localSessionId+requestId 不能再次进入提交路径；不承诺上游未执行。
- 场景：两个窗口并发获取同一项目会话；行为：独占租约失败的窗口只展示冲突提示，不发送；旧进程存活或状态不明时拒绝接管。；重试：租约自动重试和自动抢占均为 0 次。；幂等：租约 ownerId 校验后才允许释放；重复关闭不会释放其他窗口的租约。

设计决策：DEC-02

## TASK-04 · 接入单页聊天工作台与受控桌面操作

在经核验的宿主中贯通项目、真实 DSH、消息、工具授权及恢复交互；原型只用于界面评审。

依赖：TASK-02、TASK-03

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| runtimeBridge | NativeRuntimeArtifactV1 | TASK-02.runtimeBridge | True | 具备完整内部方法契约、真实运行时验证记录及固定 profile；接口返回和事件必须遵循模块 DTO。 |
| projectSessionServices | ProjectSessionArtifactV1 | TASK-03.projectSessionServices | True | storageSchemaVersion=1，具备可信上下文、索引、台账及所有权门禁；不能从页面传入任意 cwd。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| chatWorkbench | ChatWorkbenchArtifactV1 | TASK-05、TASK-06 | 固定对象字段为 files:string[]、pageId:string、route:string、entryCommand:string、bindingContractPath:string、uiDocumentPath:string、prototypePath:string、verificationRecordPaths:string[]。pageId=UI-01，route=vscode-view:dshWorkspace.chat；entryCommand 为实际注册的 Open Chat 命令标识。bindingContractPath 逐动作定义 IPC 请求、结果及事件映射；prototypePath 指向本地模拟原型，不计为真实功能证据。 |

### 处理步骤

1. 在 src/chatController.js 组合 TASK-02 和 TASK-03 的服务；最小改动 src/extension.js 注册 Open Chat 入口，保留全部既有命令。
2. 按已核验宿主实现 UI-01；若选择官方客户端则使用其已证实接入接口，只有证据认定必要时才增加最小 Webview，不重新进行悬空选型。
3. 实现项目选择、目录/仓库/当前分支摘要、运行时状态、消息区、工具卡片和输入区；布局居中紧凑，窄窗口单列断行。
4. 逐动作绑定 inspectRuntime、createSession、restoreSession、sendTurn、approveTool、reconnect、exportDiagnostics。IPC 包含 id、action、独立 payload DTO；Extension Host 校验来源、必填项、额外字段和权限。
5. 发送时生成 requestId UUID，从当前绑定取得 localSessionId/contextHash；文本 1..16000 字符且非空白。忙碌或门禁不通过时禁止发送，断线保留草稿但不自动重发。
6. 工具按钮只响应真实 tool_pending 事件，携带当前 localSessionId/contextHash/toolCallId；pending、running、succeeded、failed、denied 状态来自真实事件。
7. 订阅 SessionEventV1，按 sequence 更新视图并保持 loading、empty、error、success 状态；未知提交结果展示专门提示，不伪造完成。
8. 诊断先预览脱敏内容，再由用户确认保存；原型使用本地 mock、无网络和凭据，并在 docs/design/ui.md 记录逐操作字段映射及可访问性。

### 验收条件

1. UI-01 的全部操作绑定实际内部接口，不设计或调用虚构 HTTP API。
2. 两轮消息、真实工具事件、错误、断线和恢复均有可见入口；上下文漂移时发送被禁止。
3. 390px 宽度无横向溢出，键盘可访问所有动作，状态具有适当播报；Webview 场景具备严格 CSP 和消息验证。
4. 原型明确标注模拟，不作为源码实现、原生恢复或业务验收的证明。

### 测试场景

1. 组件测试：空输入、超长输入、busy、未信任、未验证协议和上下文冲突均不能提交。
2. 绑定测试：各 action 的请求必填字段、响应字段和事件目标逐项匹配内部契约。
3. 交互测试：授权允许/拒绝、重复点击、部分输出断线和重开状态核对。
4. 可访问性与响应式：桌面及 390px 操作、Tab 顺序、控件标签和状态播报。

### 异常、重试与幂等

- 场景：非法 IPC、过期上下文或重复发送；行为：Extension Host 拒绝请求并显示结构化错误；保留草稿，不信任界面自行生成的目录与权限。；重试：自动发送及授权重试 0 次。；幂等：重复操作沿用同一次请求 ID 并被台账阻断；新的消息才生成新 UUID。
- 场景：部分流式内容后断线或工具失败；行为：保留已确认内容和独立工具结果，标出断线或未知结果；提供受控重连，不把部分文本当作 turn_finished。；重试：界面不另加自动重连；仅使用运行时最多一次的既定策略。；幂等：按 localSessionId+sequence 去重呈现；不通过重新发送消息修复显示。
- 场景：界面关闭、Extension Host 重启或并发授权；行为：释放订阅，不清除会话索引和台账；重开后先核对绑定及原生状态。授权处理中禁用按钮，服务端继续执行一次性校验。；重试：界面恢复不重放 turn 或工具；用户点击恢复仅执行一次调用。；幂等：同一 toolCallId 授权只能消费一次，重复 UI 事件不能触发第二次执行。

设计决策：直接实现，无额外设计模式

## TASK-05 · 验证真实桌面闭环、异常与旧功能回归

以锁定的真实 DSH 和桌面 VS Code 验证 MS-01，提供与原型区分的截图、脱敏日志和发布门禁结论。

依赖：TASK-01、TASK-02、TASK-03、TASK-04

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| protocolEvidence | ProtocolEvidenceV1 | TASK-01.protocolEvidence | True | gateStatus=passed，环境版本与实际安装一致；测试不使用模拟适配器。 |
| runtimeBridge | NativeRuntimeArtifactV1 | TASK-02.runtimeBridge | True | 可加载实际桥接，记录锁定运行时版本和 profile，具备故障注入与原生状态核对入口。 |
| projectSessionServices | ProjectSessionArtifactV1 | TASK-03.projectSessionServices | True | 可检查索引、台账和租约；测试使用独立私有存储，不读取用户业务会话。 |
| chatWorkbench | ChatWorkbenchArtifactV1 | TASK-04.chatWorkbench | True | UI-01 可在 Extension Development Host 操作，连接真实桥接而非 prototypePath。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| integrationEvidence | M0IntegrationEvidenceV1 | TASK-06 与 MS-01 发布门禁 | 固定对象字段为 milestoneId:string、runtimeVersion:string、protocolProfile:string、environment:VerificationEnvironmentV1、cases:IntegrationCaseResultV1[]、logPaths:string[]、screenshotPaths:string[]、gateStatus:passed\|failed\|blocked、openIssues:string[]。IntegrationCaseResultV1 含 caseId、preconditions:string[]、steps:string[]、expected:string[]、actual:string[]、status:passed\|failed\|blocked、evidencePaths:string[]。真实失败或缺证据不得标记 passed；产物路径不是发布 URL，也不代表负责人已验收。 |

### 处理步骤

1. 按 docs/tests/m0-chat.md 准备受信任的多根工作区、两个独立项目和公开夹具 DSH_M0_CONTEXT_47；实际目录、版本、分支及环境写入测试记录。
2. 运行既有 npm test 与 npm run check，再在 Extension Development Host 验证原有绑定、只读查询和命令行为；这些检查不能替代交互验收。
3. 执行 MS-01 正常用例：绑定 A、启动真实 DSH、授权读取夹具、第二轮引用内容、关闭整个 VS Code、重开恢复、第三轮验证；检查同一 providerSessionId。
4. 执行断线与崩溃用例：提交前故障、提交后回执前断线、状态更新失败、重新启动；检查自动重连上限与不存在自动消息/工具重放。
5. 执行隔离与安全用例：A/B 切换、分支和 HEAD 漂移、根外读取、拒绝授权、重复授权及两窗口租约争用。
6. 对现有 workflow 入口取消人工确认，验证没有远程执行；聊天与工具操作不得触发 Actions 或 Discussion 写入。
7. 保存实际聊天、工具详情、恢复状态及错误截图；日志默认脱敏，只有公开测试夹具可在明确授权后导出内容。
8. 逐项形成集成门禁结果；失败时记录复现步骤、影响与建议讨论主题，不自动宣布业务验收通过。

### 验收条件

1. MS-01 三组集成场景均有明确环境、步骤、预期、实际结果和真实证据。
2. 证明两轮连续对话、真实工具事件、相同原生会话恢复及显式项目绑定，不依赖历史回显。
3. 断线、提交崩溃、并发、越界授权及旧功能回归全部通过才输出 passed。
4. 报告区分测试门禁通过、设计完成和负责人业务验收，不伪造 Wiki、Pages 或运行链接。

### 测试场景

1. 正常端到端：第一轮读取公开夹具，第二轮引用，重启恢复后第三轮继续。
2. 异常端到端：提交后断线、原生状态不可核对，未知请求不得重发。
3. 安全端到端：项目隔离、上下文漂移、根外拒绝及一次性授权。
4. 并发与持久化：双窗口租约、原子写入故障和台账更新失败。
5. 回归：既有项目测试、命令、绑定存储键及 workflow 人工取消。

### 异常、重试与幂等

- 场景：真实环境、原生能力或凭据前提缺失；行为：测试标为 blocked，说明缺失前提；不以浏览器原型或 mock 替换真实桌面用例。；重试：自动执行重试 0 次；前提修复后人工启动一轮完整测试。；幂等：每轮使用独立测试记录编号和会话索引，保留上一轮结果，不覆盖失败证据。
- 场景：部分测试通过或截图日志缺失；行为：保留分项结果，整体不标 passed；补证据需复现相关用例，不能补写推测的实际结果。；重试：自动重跑 0 次；人工重跑记录为新测试尝试。；幂等：以 caseId 和测试尝试编号组织证据，重复汇总不改变原始结论。
- 场景：测试中断、未知在途请求或并发测试；行为：停止后续发送，先核对原生执行状态和租约；无法确定时隔离该测试会话，不重新执行已授权工具。；重试：消息和工具重试 0 次；同一测试存储只允许一个执行者。；幂等：原 requestId 和台账保留；新测试会话不冒充旧请求的安全重试。

设计决策：DEC-02

## TASK-06 · 完成模块文档、操作验收与发布回滚指南

汇总一致的模块优先文档和实际证据，形成可复现操作及发布回滚提案；不自行发布或批准。

依赖：TASK-01、TASK-02、TASK-03、TASK-04、TASK-05

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| baseline | DesignImplementationBaselineV1 | TASK-01.baseline | True | 来源为 Issue #1 和实际快照；已确认范围与待确认项分开，未提供 Discussion 正文不得引述。 |
| protocolEvidence | ProtocolEvidenceV1 | TASK-01.protocolEvidence | True | 保留精确版本、来源、宿主选择、能力限制及门禁状态；不得将 unknown 改写为支持。 |
| runtimeBridge | NativeRuntimeArtifactV1 | TASK-02.runtimeBridge | True | 运行时文档的方法、DTO 和重试规则与实际契约一致。 |
| projectSessionServices | ProjectSessionArtifactV1 | TASK-03.projectSessionServices | True | 索引格式、指纹算法、迁移规则和台账状态可追溯，不包含凭据或消息正文。 |
| chatWorkbench | ChatWorkbenchArtifactV1 | TASK-04.chatWorkbench | True | UI-01、入口、逐操作 IPC 和原型说明一致；原型与真实截图分别标识。 |
| integrationEvidence | M0IntegrationEvidenceV1 | TASK-05.integrationEvidence | True | 验收章节如实保留分项及整体门禁结果；发布建议必须要求 passed，失败时只能给出阻断说明。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| documentationPackage | M0DocumentationPackageV1 | MS-01 评审、可信文档发布器与来源 Issue #1 的完成结果 | 固定对象字段为 sourceIssueNumber:integer、milestoneId:string、documentPaths:string[]、versionIndexPath:string、evidencePaths:string[]、releaseChecklistPath:string、rollbackChecklistPath:string、pendingConfirmations:string[]、status:draft\|review_ready\|blocked。覆盖 overview、protocol-evidence、runtime、project-session、ui、documentation、运行指南及测试指南；只列真实存在的产物位置，链接由可信流水线实际发布后回填。review_ready 不代表批准、部署或业务验收。 |

### 处理步骤

1. 以 docs/design/overview.md 为导航，模块文档先说明完整职责和内部契约，再归入各自任务；核对 MOD-01/MOD-02、UI-01、MS-01 与 TASK-01 至 TASK-06。
2. 完成 docs/design/ui.md 和 docs/design/documentation.md；前者逐动作记录 IPC 字段映射、权限和全部状态，后者给出模块使用、接口、配置、测试、操作与交付清单。
3. 整理 protocol-evidence.md、runtime.md 和 project-session.md；准确说明原生版本、宿主、当前分支与默认分支区别、权限边界、存储及 outcome_unknown。
4. 编写 docs/runbooks/m0-chat.md 与 runtime-diagnostics.md，按真实核验结果填写安装认证前提、VSIX 使用、两轮对话、工具授权、恢复和诊断步骤，不使用猜测命令。
5. 在发布检查单列出前端宿主产物、Extension Host 桥接、兼容 DSH 版本、环境配置、私有状态备份和公开夹具；无数据库迁移，不改写原生会话文件。
6. 在回滚检查单说明停止接收新请求、核对在途状态、回退扩展 VSIX、保留新索引与台账、恢复既有命令；原生格式不兼容时保留运行时及副本并人工处理，禁止自动破坏性降级。
7. 依据真实集成结果编写验收章节和证据索引；Wiki 提供目录、侧栏、最新及历史版本导航，来源为 Issue #1，Pages 和截图引用由可信发布流程回填。
8. 形成待负责人确认事项及可复制讨论建议；明确本轮概要完成不等于详细设计获准、功能开发完成或业务验收通过。

### 验收条件

1. 文档清单覆盖两个模块、六个任务、唯一页面和单个里程碑，所有输入输出及依赖一致。
2. 操作者能按指南在真实桌面环境复现正常闭环、异常、回归及回滚验证，不依赖浏览器 mock。
3. 发布与回滚说明包含前后端产物、环境、私有数据影响、不可逆风险和验证步骤。
4. 来源、事实、提案、确认状态及待确认项明确，未声称已开发、已发帖、已部署或已关闭 Issue。

### 测试场景

1. 文档审查：所有方法与 DTO 对照内部契约，固定重试上限和状态语义一致。
2. 操作走查：由独立操作者依指南执行两轮、工具、恢复及关键异常。
3. 回滚演练审查：验证既有 project.v1 可用、新索引保留、未知请求不重放和原生数据不降级删除。
4. 证据审查：全部路径指向实际产物，版本匹配，公开内容无凭据、私有聊天或未经授权的工具输出。

### 异常、重试与幂等

- 场景：接口、页面或任务文档不一致；行为：标为 blocked，定位冲突的生产者产物；修订后重新核对，不在文档中另造接口或 HTTP API。；重试：自动内容修补重试 0 次；人工确认正确契约后重新生成文档版本。；幂等：同一产物版本生成同一引用索引；修订保留历史版本，不重复创建任务记录。
- 场景：部分证据失败或发布链接尚未产生；行为：保留真实失败和待回填说明；不生成假链接、不将截图原型当作功能证据，也不建议越过发布门禁。；重试：发布不由本任务自动触发，自动发布重试 0 次。；幂等：证据按真实测试尝试和产物路径引用；可信发布器回填链接不改变原始验收结果。
- 场景：文档生成中断或重复发布请求；行为：只提交完整校验后的文档包，保留上一个完整版本；重复请求不被视为新的业务批准。；重试：自动生成重试 0 次；人工重做使用新的版本标识。；幂等：以来源 Issue、里程碑和文档版本标识去重；发布、审批和关闭 Issue 均保留独立人工或可信流程边界。

设计决策：直接实现，无额外设计模式


# 设计决策与模式选择

## DEC-02 · 显式上下文指纹与提交状态台账

### 解决的问题

多根工作区、分支变化、进程崩溃及重复点击可能造成跨项目复用会话、未知请求重发和工具重复执行。

### 为什么采用

将目录、仓库、分支与 HEAD 组成可校验上下文，结合单在途门禁和提交前持久化台账，使恢复与发送都有确定的本地前置条件；对上游未知结果保持诚实而非声称恰好一次。

### 替代方案及取舍

更简单的方案是仅在 workspaceState 保存最后一个 sessionId，但不能证明项目归属、处理分支漂移或识别提交后崩溃。

### 代价与适用边界

增加私有存储、原子写入、租约和状态核对维护成本；严格上下文变化策略会要求用户新建会话。只保障本地约束，真实恢复、事件补齐及上游去重仍取决于核验后的原生能力。

### 具体落点

MOD-02 的 ProjectContextService、SessionRegistry、TurnLedger、sendBoundTurn 与 restoreBoundSession；MOD-01 的 submitTurn/resumeSession 协作；TASK-05 通过崩溃、并发和项目隔离测试验证。

关联任务：TASK-02、TASK-03、TASK-05
