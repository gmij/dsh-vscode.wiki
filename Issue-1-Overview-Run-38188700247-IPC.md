<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

# IPC / ACP 消息契约

## IPC-01 · SessionBridge.inspectRuntime (ipc)

处理模块 MOD-01 / TASK-02

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["inspectRuntime"]} |
| payload | object | 是 | 否 | {} |

```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "action": "inspectRuntime",
  "payload": {}
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["inspectRuntime"]} |
| result | object | 是 | 否 | {} |
| result.packageName | string | 是 | 否 | {"enum": ["@deepseek-ai/dsh"]} |
| result.packageVersion | string | 是 | 否 | {"minLength": 1, "maxLength": 128, "description": "实际安装的精确版本；尚未取得时为 unknown 并阻断门禁。"} |
| result.integrity | string | 是 | 否 | {"minLength": 1, "maxLength": 512} |
| result.sources | array | 是 | 否 | {} |
| result.sources[] | object | 是 | 否 | {} |
| result.sources[].location | string | 是 | 否 | {"minLength": 1, "maxLength": 2000} |
| result.sources[].version | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.sources[].excerpt | string | 是 | 否 | {"minLength": 1, "maxLength": 4000} |
| result.testEnvironment | object | 是 | 否 | {} |
| result.testEnvironment.os | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.testEnvironment.vscodeVersion | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.testEnvironment.nodeVersion | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.transport | string | 是 | 否 | {"minLength": 1, "maxLength": 128, "description": "证据确认的原生传输名称；未核验时为 unknown，不从本通道的 ipc 推断 DSH 支持 ACP。"} |
| result.protocolVersion | string,null | 是 | 是 | {"minLength": 1, "maxLength": 128} |
| result.protocolProfile | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.hostChoice | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.capabilities | array | 是 | 否 | {} |
| result.capabilities[] | object | 是 | 否 | {} |
| result.capabilities[].name | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.capabilities[].status | string | 是 | 否 | {"enum": ["verified", "unsupported", "unknown"]} |
| result.capabilities[].sourceLocations | array | 是 | 否 | {} |
| result.capabilities[].sourceLocations[] | string | 是 | 否 | {"minLength": 1, "maxLength": 2000} |
| result.capabilities[].testRecord | string,null | 是 | 是 | {"minLength": 1, "maxLength": 2000} |
| result.capabilities[].limitations | array | 是 | 否 | {} |
| result.capabilities[].limitations[] | string | 是 | 否 | {"minLength": 1, "maxLength": 1000} |
| result.nativeMappings | array | 是 | 否 | {} |
| result.nativeMappings[] | object | 是 | 否 | {} |
| result.nativeMappings[].internalOperation | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.nativeMappings[].nativeEntry | string | 是 | 否 | {"minLength": 0, "maxLength": 1000, "description": "仅填写同版本证据确认的原生入口；blocked 证据允许空字符串，禁止用于运行。"} |
| result.nativeMappings[].requestFields | array | 是 | 否 | {} |
| result.nativeMappings[].requestFields[] | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| result.nativeMappings[].responseFields | array | 是 | 否 | {} |
| result.nativeMappings[].responseFields[] | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| result.nativeMappings[].eventIdentity | string,null | 是 | 是 | {"minLength": 1, "maxLength": 256} |
| result.nativeMappings[].evidenceLocation | string | 是 | 否 | {"minLength": 1, "maxLength": 2000} |
| result.gateStatus | string | 是 | 否 | {"enum": ["passed", "blocked"]} |

```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "action": "inspectRuntime",
  "result": {
    "packageName": "@deepseek-ai/dsh",
    "packageVersion": "unknown",
    "integrity": "unknown",
    "sources": [
      {
        "location": "Issue #1 提供的仓库快照",
        "version": "扩展 0.1.0，非 DSH 版本",
        "excerpt": "快照没有提供 DSH 包版本、原生客户端文档或 ACP 实测记录。"
      }
    ],
    "testEnvironment": {
      "os": "unknown",
      "vscodeVersion": "unknown",
      "nodeVersion": "unknown"
    },
    "transport": "unknown",
    "protocolVersion": null,
    "protocolProfile": "unverified",
    "hostChoice": "unverified",
    "capabilities": [
      {
        "name": "nativeSessionRestore",
        "status": "unknown",
        "sourceLocations": [
          "Issue #1 提供的仓库快照"
        ],
        "testRecord": null,
        "limitations": [
          "必须补齐指定 DSH 版本的官方来源与真实恢复实测。"
        ]
      }
    ],
    "nativeMappings": [
      {
        "internalOperation": "resumeSession",
        "nativeEntry": "",
        "requestFields": [
          "providerSessionId"
        ],
        "responseFields": [
          "providerSessionId"
        ],
        "eventIdentity": null,
        "evidenceLocation": "Issue #1：内部需求字段，不是已核验的原生字段映射"
      }
    ],
    "gateStatus": "blocked"
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["inspectRuntime"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "11111111-1111-4111-8111-111111111111",
  "action": "inspectRuntime",
  "error": {
    "code": "RUNTIME_NOT_FOUND",
    "message": "未找到用户选择的 DSH 安装，请先配置实际安装位置。",
    "requestId": null,
    "recoverable": true
  }
}
```

## IPC-02 · ProjectSession.createBoundSession (ipc)

处理模块 MOD-02 / TASK-03

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["createSession"]} |
| payload | object | 是 | 否 | {} |

```json
{
  "id": "22222222-2222-4222-8222-222222222222",
  "action": "createSession",
  "payload": {}
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["createSession"]} |
| result | object | 是 | 否 | {} |
| result.schemaVersion | integer | 是 | 否 | {"enum": [1]} |
| result.projectId | string | 是 | 否 | {"minLength": 64, "maxLength": 64, "description": "小写 SHA-256 十六进制；按概要算法校验。"} |
| result.workspaceId | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot | object | 是 | 否 | {} |
| result.contextSnapshot.schemaVersion | integer | 是 | 否 | {"enum": [1]} |
| result.contextSnapshot.projectId | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot.workspaceId | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot.rootUri | string | 是 | 否 | {"format": "uri", "minLength": 1, "maxLength": 4096, "description": "仅规范化本机 file URI，由 Extension Host 生成。"} |
| result.contextSnapshot.repository | string | 是 | 否 | {"minLength": 3, "maxLength": 256, "description": "owner/repo，通过既有 origin 核验。"} |
| result.contextSnapshot.branch | string,null | 是 | 是 | {"minLength": 1, "maxLength": 1024} |
| result.contextSnapshot.headCommit | string,null | 是 | 是 | {"minLength": 40, "maxLength": 64, "description": "本地 Git 对象 ID；无提交时 null。"} |
| result.contextSnapshot.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot.verifiedAt | string | 是 | 否 | {"format": "date-time"} |
| result.localSessionId | string | 是 | 否 | {"format": "uuid"} |
| result.providerSessionId | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| result.runtimeVersion | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.protocolProfile | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.lastSequence | integer | 是 | 否 | {"minimum": 0} |
| result.status | string | 是 | 否 | {"enum": ["ready", "busy", "disconnected", "blocked"]} |
| result.updatedAt | string | 是 | 否 | {"format": "date-time"} |

```json
{
  "id": "22222222-2222-4222-8222-222222222222",
  "action": "createSession",
  "result": {
    "schemaVersion": 1,
    "projectId": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "workspaceId": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
    "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
    "contextSnapshot": {
      "schemaVersion": 1,
      "projectId": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "workspaceId": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
      "rootUri": "file:///mock/project-a",
      "repository": "gmij/dsh-actions-connectivity",
      "branch": "main",
      "headCommit": "dddddddddddddddddddddddddddddddddddddddd",
      "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
      "verifiedAt": "2026-10-11T10:00:00Z"
    },
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "providerSessionId": "mock-native-session-01",
    "runtimeVersion": "mock-version-not-verified",
    "protocolProfile": "mock-profile-not-verified",
    "lastSequence": 0,
    "status": "ready",
    "updatedAt": "2026-10-11T10:00:00Z"
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["createSession"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "22222222-2222-4222-8222-222222222222",
  "action": "createSession",
  "error": {
    "code": "PROTOCOL_UNVERIFIED",
    "message": "原生协议及恢复能力尚未核验，不能创建运行会话。",
    "requestId": null,
    "recoverable": false
  }
}
```

## IPC-03 · ProjectSession.restoreBoundSession (ipc)

处理模块 MOD-02 / TASK-03

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["restoreSession"]} |
| payload | object | 是 | 否 | {} |
| payload.localSessionId | string | 是 | 否 | {"format": "uuid"} |

```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "action": "restoreSession",
  "payload": {
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  }
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["restoreSession"]} |
| result | object | 是 | 否 | {} |
| result.schemaVersion | integer | 是 | 否 | {"enum": [1]} |
| result.projectId | string | 是 | 否 | {"minLength": 64, "maxLength": 64, "description": "小写 SHA-256 十六进制。"} |
| result.workspaceId | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot | object | 是 | 否 | {} |
| result.contextSnapshot.schemaVersion | integer | 是 | 否 | {"enum": [1]} |
| result.contextSnapshot.projectId | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot.workspaceId | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot.rootUri | string | 是 | 否 | {"format": "uri", "minLength": 1, "maxLength": 4096, "description": "仅 Extension Host 规范化的本机 file URI。"} |
| result.contextSnapshot.repository | string | 是 | 否 | {"minLength": 3, "maxLength": 256, "description": "经 origin 核验的 owner/repo。"} |
| result.contextSnapshot.branch | string,null | 是 | 是 | {"minLength": 1, "maxLength": 1024} |
| result.contextSnapshot.headCommit | string,null | 是 | 是 | {"minLength": 40, "maxLength": 64} |
| result.contextSnapshot.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| result.contextSnapshot.verifiedAt | string | 是 | 否 | {"format": "date-time"} |
| result.localSessionId | string | 是 | 否 | {"format": "uuid"} |
| result.providerSessionId | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| result.runtimeVersion | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.protocolProfile | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.lastSequence | integer | 是 | 否 | {"minimum": 0} |
| result.status | string | 是 | 否 | {"enum": ["ready", "busy", "disconnected", "blocked"]} |
| result.updatedAt | string | 是 | 否 | {"format": "date-time"} |

```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "action": "restoreSession",
  "result": {
    "schemaVersion": 1,
    "projectId": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "workspaceId": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
    "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
    "contextSnapshot": {
      "schemaVersion": 1,
      "projectId": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
      "workspaceId": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
      "rootUri": "file:///mock/project-a",
      "repository": "gmij/dsh-actions-connectivity",
      "branch": "main",
      "headCommit": "dddddddddddddddddddddddddddddddddddddddd",
      "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
      "verifiedAt": "2026-10-11T10:05:00Z"
    },
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "providerSessionId": "mock-native-session-01",
    "runtimeVersion": "mock-version-not-verified",
    "protocolProfile": "mock-profile-not-verified",
    "lastSequence": 5,
    "status": "ready",
    "updatedAt": "2026-10-11T10:05:00Z"
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["restoreSession"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "33333333-3333-4333-8333-333333333333",
  "action": "restoreSession",
  "error": {
    "code": "CONTEXT_MISMATCH",
    "message": "当前分支或 HEAD 已变化，旧会话不能恢复到当前上下文。请明确新建会话。",
    "requestId": null,
    "recoverable": false
  }
}
```

## IPC-04 · ProjectSession.sendBoundTurn (ipc)

处理模块 MOD-02 / TASK-03

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["sendTurn"]} |
| payload | object | 是 | 否 | {} |
| payload.requestId | string | 是 | 否 | {"format": "uuid"} |
| payload.localSessionId | string | 是 | 否 | {"format": "uuid"} |
| payload.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64, "description": "当前绑定的小写 SHA-256 十六进制；服务端重新计算并比对。"} |
| payload.text | string | 是 | 否 | {"minLength": 1, "maxLength": 16000, "description": "必须至少包含一个非空白字符；不自动重发。"} |

```json
{
  "id": "44444444-4444-4444-8444-444444444444",
  "action": "sendTurn",
  "payload": {
    "requestId": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
    "text": "请读取当前项目内已选定的只读测试夹具，并告诉我其中的标记。"
  }
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["sendTurn"]} |
| result | object | 是 | 否 | {} |
| result.requestId | string | 是 | 否 | {"format": "uuid"} |
| result.state | string | 是 | 否 | {"enum": ["submitted"]} |

```json
{
  "id": "44444444-4444-4444-8444-444444444444",
  "action": "sendTurn",
  "result": {
    "requestId": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "state": "submitted"
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["sendTurn"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "44444444-4444-4444-8444-444444444444",
  "action": "sendTurn",
  "error": {
    "code": "OUTCOME_UNKNOWN",
    "message": "请求提交后连接中断，是否执行尚未确定。请先核对原生状态，不要重复发送。",
    "requestId": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "recoverable": false
  }
}
```

## IPC-05 · SessionBridge.resolveToolApproval (ipc)

处理模块 MOD-01 / TASK-02

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["approveTool"]} |
| payload | object | 是 | 否 | {} |
| payload.localSessionId | string | 是 | 否 | {"format": "uuid"} |
| payload.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |
| payload.toolCallId | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| payload.decision | string | 是 | 否 | {"enum": ["allow", "deny"]} |

```json
{
  "id": "55555555-5555-4555-8555-555555555555",
  "action": "approveTool",
  "payload": {
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc",
    "toolCallId": "mock-tool-call-01",
    "decision": "allow"
  }
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["approveTool"]} |
| result | object | 是 | 否 | {} |
| result.toolCallId | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| result.accepted | boolean | 是 | 否 | {} |

```json
{
  "id": "55555555-5555-4555-8555-555555555555",
  "action": "approveTool",
  "result": {
    "toolCallId": "mock-tool-call-01",
    "accepted": true
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["approveTool"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "55555555-5555-4555-8555-555555555555",
  "action": "approveTool",
  "error": {
    "code": "TOOL_DENIED",
    "message": "此操作不符合当前项目根内只读策略，未执行工具。",
    "requestId": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
    "recoverable": false
  }
}
```

## IPC-06 · SessionBridge.reconnect (ipc)

处理模块 MOD-01 / TASK-02

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["reconnect"]} |
| payload | object | 是 | 否 | {} |
| payload.localSessionId | string | 是 | 否 | {"format": "uuid"} |

```json
{
  "id": "66666666-6666-4666-8666-666666666666",
  "action": "reconnect",
  "payload": {
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
  }
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["reconnect"]} |
| result | object | 是 | 否 | {} |
| result.providerSessionId | string | 是 | 否 | {"minLength": 1, "maxLength": 256} |
| result.runtimeVersion | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.protocolProfile | string | 是 | 否 | {"minLength": 1, "maxLength": 128} |
| result.contextHash | string | 是 | 否 | {"minLength": 64, "maxLength": 64} |

```json
{
  "id": "66666666-6666-4666-8666-666666666666",
  "action": "reconnect",
  "result": {
    "providerSessionId": "mock-native-session-01",
    "runtimeVersion": "mock-version-not-verified",
    "protocolProfile": "mock-profile-not-verified",
    "contextHash": "cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc"
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["reconnect"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "66666666-6666-4666-8666-666666666666",
  "action": "reconnect",
  "error": {
    "code": "DISCONNECTED",
    "message": "本次重连未成功，请检查运行时。未重新发送任何消息或工具请求。",
    "requestId": null,
    "recoverable": true
  }
}
```

## IPC-07 · ChatController.exportDiagnostics (ipc)

处理模块 MOD-02 / TASK-04

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["exportDiagnostics"]} |
| payload | object | 是 | 否 | {} |
| payload.localSessionId | string | 是 | 否 | {"format": "uuid"} |
| payload.previewConfirmed | boolean | 是 | 否 | {"enum": [true]} |

```json
{
  "id": "77777777-7777-4777-8777-777777777777",
  "action": "exportDiagnostics",
  "payload": {
    "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
    "previewConfirmed": true
  }
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["exportDiagnostics"]} |
| result | object | 是 | 否 | {} |
| result.saved | boolean | 是 | 否 | {} |

```json
{
  "id": "77777777-7777-4777-8777-777777777777",
  "action": "exportDiagnostics",
  "result": {
    "saved": true
  }
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| id | string | 是 | 否 | {"format": "uuid"} |
| action | string | 是 | 否 | {"enum": ["exportDiagnostics"]} |
| error | object | 是 | 否 | {} |
| error.code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| error.message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| error.requestId | string,null | 是 | 是 | {"format": "uuid"} |
| error.recoverable | boolean | 是 | 否 | {} |

```json
{
  "id": "77777777-7777-4777-8777-777777777777",
  "action": "exportDiagnostics",
  "error": {
    "code": "INTERNAL",
    "message": "诊断文件未能完成保存，请检查目标位置。没有导出凭据或聊天正文。",
    "requestId": null,
    "recoverable": true
  }
}
```

## IPC-08 · SessionBridge.observe (ipc)

处理模块 MOD-01 / TASK-02

### request

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| localSessionId | string | 是 | 否 | {"format": "uuid"} |

```json
{
  "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa"
}
```

### response

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| localSessionId | string | 是 | 否 | {"format": "uuid"} |
| sequence | integer | 是 | 否 | {"minimum": 1} |
| requestId | string,null | 是 | 是 | {"format": "uuid"} |
| kind | string | 是 | 否 | {"enum": ["text", "tool_pending", "tool_running", "tool_finished", "turn_finished", "connection", "error"]} |
| text | string,null | 是 | 是 | {"minLength": 0, "maxLength": 16000, "description": "文本增量或脱敏状态说明；长输出分块，不自动公开敏感工具内容。"} |
| toolCallId | string,null | 是 | 是 | {"minLength": 1, "maxLength": 256} |
| toolName | string,null | 是 | 是 | {"minLength": 1, "maxLength": 256} |
| outcome | string,null | 是 | 是 | {"enum": ["pending", "running", "succeeded", "failed", "denied", null]} |
| errorCode | string,null | 是 | 是 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL", null]} |
| timestamp | string | 是 | 否 | {"format": "date-time"} |

```json
{
  "localSessionId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "sequence": 1,
  "requestId": "eeeeeeee-eeee-4eee-8eee-eeeeeeeeeeee",
  "kind": "tool_pending",
  "text": "模拟演示：申请读取项目内测试夹具；不代表真实工具调用。",
  "toolCallId": "mock-tool-call-01",
  "toolName": "mock-read-fixture",
  "outcome": "pending",
  "errorCode": null,
  "timestamp": "2026-10-11T10:01:00Z"
}
```

### error

| 字段 | 类型 | 必填 | 可空 | 约束与说明 |
|---|---|---|---|---|
| code | string | 是 | 否 | {"enum": ["RUNTIME_NOT_FOUND", "PROTOCOL_UNVERIFIED", "AUTH_REQUIRED", "RESTORE_UNSUPPORTED", "CONTEXT_MISMATCH", "TOOL_DENIED", "BUSY", "DISCONNECTED", "TIMEOUT", "OUTCOME_UNKNOWN", "INTERNAL"]} |
| message | string | 是 | 否 | {"minLength": 1, "maxLength": 500} |
| requestId | string,null | 是 | 是 | {"format": "uuid"} |
| recoverable | boolean | 是 | 否 | {} |

```json
{
  "code": "DISCONNECTED",
  "message": "事件连接已断开，保留已确认内容；未重新执行任何消息或工具。",
  "requestId": null,
  "recoverable": true
}
```