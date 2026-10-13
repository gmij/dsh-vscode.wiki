<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

# 页面操作与后端接口映射


## IPC-01 · SessionBridge.inspectRuntime (ipc)

### UI-01 · 点击检查运行时
请求映射：[{"target": "id", "source": "InspectAction.generatedUuid"}, {"target": "action", "source": "InspectAction.constantInspectRuntime"}, {"target": "payload", "source": "InspectAction.emptyObject"}]
响应映射：[{"source": "id", "target": "PendingActions.inspectRuntime.responseId"}, {"source": "result.packageVersion", "target": "RuntimePanel.version"}, {"source": "result.protocolProfile", "target": "RuntimePanel.protocolProfile"}, {"source": "result.hostChoice", "target": "RuntimePanel.hostChoice"}, {"source": "result.capabilities", "target": "RuntimePanel.capabilities"}, {"source": "result.gateStatus", "target": "state.runtimeGate"}]
显示检查中，禁用重复检查；未通过门禁前禁止新建和恢复。
展示实际证据；result.gateStatus=blocked 是检查完成但业务阻断，不显示运行时已就绪。
显示 error.code 与脱敏 message；不自动安装或换协议，自动重试 0 次。

## IPC-02 · ProjectSession.createBoundSession (ipc)

### UI-01 · 点击新建会话
请求映射：[{"target": "id", "source": "CreateAction.generatedUuid"}, {"target": "action", "source": "CreateAction.constantCreateSession"}, {"target": "payload", "source": "CreateAction.emptyObject"}]
响应映射：[{"source": "result", "target": "state.currentBinding"}, {"source": "result.contextSnapshot", "target": "ProjectSummary.context"}, {"source": "result.providerSessionId", "target": "SessionPanel.providerSessionId"}, {"source": "result.status", "target": "ConnectionBadge.status"}, {"source": "result.lastSequence", "target": "state.lastSequence"}]
显示创建中，禁用重复创建和发送；目录、仓库与权限不由页面传入。
保存当前绑定并开始 IPC-08 事件观察；只有真实业务结果才进入 ready，mock 样例仅用于原型。
保留旧索引并显示阻断原因；自动启动重试 0 次，创建未知结果不自动重新创建。

## IPC-03 · ProjectSession.restoreBoundSession (ipc)

### UI-01 · 选择当前项目会话并点击恢复
请求映射：[{"target": "id", "source": "RestoreAction.generatedUuid"}, {"target": "action", "source": "RestoreAction.constantRestoreSession"}, {"target": "payload.localSessionId", "source": "RestoreSelect.selectedBinding.localSessionId"}]
响应映射：[{"source": "result", "target": "state.currentBinding"}, {"source": "result.providerSessionId", "target": "SessionPanel.providerSessionId"}, {"source": "result.status", "target": "ConnectionBadge.status"}, {"source": "result.lastSequence", "target": "state.lastSequence"}, {"source": "result.contextSnapshot", "target": "ProjectSummary.context"}]
显示原生恢复中，禁用重复恢复和发送；恢复超时固定 30 秒。
核对相同原生会话标识后更新绑定并订阅 IPC-08；只有 ready 且没有未知请求才允许发送。
显示错误并保留索引，不替换 providerSessionId；自动恢复重试 0 次，不发送历史消息。

## IPC-04 · ProjectSession.sendBoundTurn (ipc)

### UI-01 · 点击发送
请求映射：[{"target": "id", "source": "SendAction.generatedEnvelopeUuid"}, {"target": "action", "source": "SendAction.constantSendTurn"}, {"target": "payload.requestId", "source": "SendAction.generatedTurnUuid"}, {"target": "payload.localSessionId", "source": "state.currentBinding.localSessionId"}, {"target": "payload.contextHash", "source": "state.currentBinding.contextHash"}, {"target": "payload.text", "source": "MessageInput.value"}]
响应映射：[{"source": "result.requestId", "target": "state.inFlight.requestId"}, {"source": "result.state", "target": "TurnStatus.submissionState"}]
禁用发送和重复提交，保留草稿与已确认输出；无事件 120 秒后标记待核对，不视为已取消。
显示已提交，继续等待真实事件；同一 requestId 不再次调用上游，本地去重不承诺上游恰好一次。
展示 error 并保留草稿；提交前失败不调用上游，提交后未知结果禁止重发。自动发送重试 0 次。

## IPC-05 · SessionBridge.resolveToolApproval (ipc)

### UI-01 · 点击允许本次只读操作或拒绝
请求映射：[{"target": "id", "source": "ApprovalAction.generatedUuid"}, {"target": "action", "source": "ApprovalAction.constantApproveTool"}, {"target": "payload.localSessionId", "source": "state.currentBinding.localSessionId"}, {"target": "payload.contextHash", "source": "state.currentBinding.contextHash"}, {"target": "payload.toolCallId", "source": "ToolCard.pendingEvent.toolCallId"}, {"target": "payload.decision", "source": "ApprovalAction.selectedDecision"}]
响应映射：[{"source": "result.toolCallId", "target": "ToolCard.approvalReceipt.toolCallId"}, {"source": "result.accepted", "target": "ToolCard.approvalReceipt.accepted"}]
禁用该工具卡片的两个授权按钮，保留待处理状态，不提前显示执行成功。
记录授权处理回执，等待 IPC-08 更新真实工具状态；授权唯一键为 localSessionId、contextHash、toolCallId。
显示拒绝、过期或未知结果；授权和工具自动重试均为 0 次，不重新消费旧 toolCallId。

## IPC-06 · SessionBridge.reconnect (ipc)

### UI-01 · 断线后点击重连
请求映射：[{"target": "id", "source": "ReconnectAction.generatedUuid"}, {"target": "action", "source": "ReconnectAction.constantReconnect"}, {"target": "payload.localSessionId", "source": "state.currentBinding.localSessionId"}]
响应映射：[{"source": "result.providerSessionId", "target": "ReconnectPanel.confirmedProviderSessionId"}, {"source": "result.runtimeVersion", "target": "RuntimePanel.version"}, {"source": "result.protocolProfile", "target": "RuntimePanel.protocolProfile"}, {"source": "result.contextHash", "target": "ReconnectPanel.confirmedContextHash"}]
禁用重复重连，保持发送阻断；一次手动操作只发起一次尝试。
核对相同会话与上下文后显示连接已恢复；是否允许发送仍由台账核对结果决定，绝不重放 turn 或工具。
保留 disconnected 或 outcome_unknown；界面不叠加自动重试。仅核验安全恢复后运行时允许自动重连一次、等待 1 秒。

## IPC-07 · ChatController.exportDiagnostics (ipc)

### UI-01 · 预览脱敏诊断并确认保存
请求映射：[{"target": "id", "source": "ExportAction.generatedUuid"}, {"target": "action", "source": "ExportAction.constantExportDiagnostics"}, {"target": "payload.localSessionId", "source": "state.currentBinding.localSessionId"}, {"target": "payload.previewConfirmed", "source": "DiagnosticsPreview.confirmed"}]
响应映射：[{"source": "result.saved", "target": "DiagnosticsPanel.saved"}]
只有预览确认后提交，禁用重复保存；保存对话框由 Extension Host 打开。
saved=true 提示已保存；saved=false 提示已取消。默认诊断排除凭据、消息正文、工具输出和绝对路径。
展示脱敏保存错误，自动文件写入重试 0 次；同一 envelope.id 不重复打开保存对话框，崩溃后不自动再次导出。

## IPC-08 · SessionBridge.observe (ipc)

### UI-01 · 新建或恢复成功后观察当前会话事件
请求映射：[{"target": "localSessionId", "source": "state.currentBinding.localSessionId"}]
响应映射：[{"source": "localSessionId", "target": "EventRouter.localSessionId"}, {"source": "sequence", "target": "EventRouter.sequence"}, {"source": "requestId", "target": "EventRouter.requestId"}, {"source": "kind", "target": "EventRouter.kind"}, {"source": "text", "target": "EventRouter.textIncrementOrStatus"}, {"source": "toolCallId", "target": "ToolCard.event.toolCallId"}, {"source": "toolName", "target": "ToolCard.event.toolName"}, {"source": "outcome", "target": "ToolCard.event.outcome"}, {"source": "errorCode", "target": "StatusPanel.eventErrorCode"}, {"source": "timestamp", "target": "EventTimeline.timestamp"}]
显示等待真实事件；过滤非当前会话消息，按 localSessionId+sequence 去重。没有消息时显示 empty，不注入模拟历史。
按 kind 分派文本、工具、连接和错误呈现；匹配当前请求的 turn_finished 才结束等待。切换项目先释放订阅并清空旧项目呈现；原生恢复后的历史展示必须使用证据确认的原生能力。
保留已确认内容并显示断线或错误；不自动重放消息或工具，不声明跨重连事件恰好一次。