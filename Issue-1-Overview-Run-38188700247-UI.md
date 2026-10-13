<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

[打开本轮交互原型](http://gmij.win/dsh-vscode/previews/issue-1/runs/38188700247/)

![桌面界面](http://gmij.win/dsh-vscode/previews/issue-1/runs/38188700247/desktop.png)

[查看手机界面图](http://gmij.win/dsh-vscode/previews/issue-1/runs/38188700247/mobile.png)

# 界面与交互设计


## MOD-01 · 原生 DSH 协议与运行时桥接

## 前端与界面设计

本模块提供运行时状态与工具事件，不拥有页面；所有检查、授权、重连和错误呈现由 MOD-02 的聊天工作台承担。
向 MOD-02 提供可观察连接状态、ProtocolEvidenceV1、SessionEventV1 和结构化错误。工具授权必须包含真实 toolCallId；没有原生授权事件时不要求界面伪造授权按钮。状态变化立即通知消费者，断线不清空已确认消息。

## MOD-02 · 项目会话工作台与验收交付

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

[逐接口契约](Issue-1-Overview-Run-38188700247-APIs) · [页面请求与响应映射](Issue-1-Overview-Run-38188700247-Bindings)
