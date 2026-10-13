<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

# MOD-01 · 原生 DSH 协议与运行时桥接

职责：核实指定 DSH 的真实客户端能力并实现本机桥接；管理连接、原生会话、连续 turn、工具事件和授权，提供恢复及断线反馈。

边界：不拥有项目绑定、不自行选择仓库、不调度 GitHub Actions、不同步 Discussion、不替换 Agent。所有发送使用 MOD-02 提供的已验证上下文；协议未核验时拒绝建立运行会话。

里程碑：MS-01

上游模块：无

## 模块整体设计

## 模块整体方案
先建立 ProtocolEvidenceV1，再实现 NativeDshAdapter。ProtocolEvidenceV1 必须记录 packageName、精确 packageVersion、integrity、证据来源与摘录、实测环境、transport、协议版本、连续 turn、工具事件、授权、上下文注入、原生恢复及取消能力；各能力值为 verified、unsupported 或 unknown。运行模式选择结果不得留下“ACP 或 CLI 都可以”的悬空分支，必须锁定一个经核验的 profile。

NativeDshAdapter 仅封装官方已证实接口；RuntimeController 管理 idle → checking → connecting → ready → busy，以及 disconnected、blocked、outcome_unknown。检查、启动和恢复均有超时；首个错误不自动改用其他 Agent 或接口。恢复必须取得真实 providerSessionId 的成功回执；不能从本地消息列表重建并宣称同一会话。

本模块拥有原生会话引用、连接句柄、运行时版本、工具授权映射和协议事件映射。与 MOD-02 的 session ledger 配合处理提交前后崩溃：提交前失败不调用上游；提交后无回执不能自动重发。原生不支持状态核对时明确暴露未知状态。

任务分配预留：TASK-01 负责协议来源与能力核验，TASK-02 负责真实运行时桥接；二者均为 MS-01 的 backend 任务。协议缺口属于发布阻断问题，应形成可复制讨论建议，而不是继续实现假协议。

## 前端与界面设计

本模块提供运行时状态与工具事件，不拥有页面；所有检查、授权、重连和错误呈现由 MOD-02 的聊天工作台承担。
向 MOD-02 提供可观察连接状态、ProtocolEvidenceV1、SessionEventV1 和结构化错误。工具授权必须包含真实 toolCallId；没有原生授权事件时不要求界面伪造授权按钮。状态变化立即通知消费者，断线不清空已确认消息。

## 后端设计

Extension Host 内的本地运行时服务负责协议适配、真实进程或连接、原生会话恢复和工具权限边界。

拟定文件为 src/runtime/protocolEvidence.js、nativeDshAdapter.js、runtimeController.js、toolPolicy.js。协议选型必须依据精确版本证据再固定具体依赖与启动参数。子进程使用 execFile 或经核验的官方 SDK，禁止 shell 拼接和把凭据放入可见命令行；如果官方机制不能满足凭据安全，阻断运行。

启动/恢复 30 秒超时，无事件 turn 120 秒标为未知。自动启动、发送和工具重试均为 0；经证实安全的断线重连最多 1 次，间隔 1 秒。每个会话使用串行队列，工具授权一次性消费。未经用户授权或不能由原生侧执行权限约束的工具一律拒绝。关键状态落盘成功后再提交原生请求，提交后崩溃交由原生状态核对，不承诺上游恰好一次。

日志包括脱敏版本、连接转换、请求 ID、事件数量、耗时及错误码；不默认记录消息和工具参数。运行时兼容性需覆盖批准的桌面平台，并在证据中记录实际系统、Node/VS Code 版本与连接方式。

## 前后端与跨模块契约

- [IPC-01 · SessionBridge.inspectRuntime](Issue-1-Overview-Run-38188700247-IPC)

- [IPC-05 · SessionBridge.resolveToolApproval](Issue-1-Overview-Run-38188700247-IPC)

- [IPC-06 · SessionBridge.reconnect](Issue-1-Overview-Run-38188700247-IPC)

- [IPC-08 · SessionBridge.observe](Issue-1-Overview-Run-38188700247-IPC)

[完整接口目录](Issue-1-Overview-Run-38188700247-APIs) · [页面参数映射](Issue-1-Overview-Run-38188700247-Bindings)

### 内部程序接口

## 内部程序接口，非 HTTP
`inspectRuntime() -> ProtocolEvidenceV1`：读取用户选择的实际安装，版本与完整性必须对应证据；失败返回 RuntimeErrorV1，不猜测命令。

`openSession(context:ProjectContextV1) -> NativeSessionRefV1`：context 全字段必填、通过信任及 origin 校验。返回 `{providerSessionId:string(1..256), runtimeVersion:string(1..128), protocolProfile:string(1..128), contextHash:string(64位SHA-256)}`；仅在原生明确接收上下文后成功。

`resumeSession(binding:SessionBindingV1, context:ProjectContextV1) -> NativeSessionRefV1`：先要求上下文、运行时兼容性与 workspace/project 身份一致；原生恢复不支持时返回 RESTORE_UNSUPPORTED，而非创建新会话。

`submitTurn(request:TurnRequestV1) -> {requestId:string(UUID), state:'submitted'}`：校验请求台账及单在途限制；submitted 只表示确认提交，不表示 turn 完成。未确认提交不得返回 submitted。

`observe(localSessionId:string(UUID), onEvent:(SessionEventV1)=>void) -> Disposable`：输出标准事件；工具事件来自真实原生事件，文本不得推断为工具事件。适配器生成并持久化递增 sequence，重复原生事件依据已核验的原生事件标识去重；缺乏原生标识时不宣称具备跨重连事件恰好一次能力。

`resolveToolApproval(localSessionId:string(UUID), contextHash:string, toolCallId:string(1..256), decision:'allow'|'deny') -> {toolCallId:string, accepted:boolean}`：授权必须匹配仍待处理的原生调用，重新校验根内只读策略；过期、重复或越界授权拒绝。

`reconnect(binding:SessionBindingV1, context:ProjectContextV1) -> NativeSessionRefV1`：只恢复连接及核对状态，不重发消息或工具。`closeOwnedConnection(localSessionId)` 只释放本扩展拥有的资源。

`RuntimeErrorV1` 为 `{code:string, message:string(1..500), requestId:string(UUID)|null, recoverable:boolean}`，全部字段必填。code 固定集合：RUNTIME_NOT_FOUND、PROTOCOL_UNVERIFIED、AUTH_REQUIRED、RESTORE_UNSUPPORTED、CONTEXT_MISMATCH、TOOL_DENIED、BUSY、DISCONNECTED、TIMEOUT、OUTCOME_UNKNOWN、INTERNAL。message 不含凭据、原始工具输出或绝对路径。上游命令、方法名和事件映射是 TASK-01 的证据产物，本契约不冒充 DSH 原生 API。

## 文档交付

- docs/design/protocol-evidence.md：精确 DSH 版本、官方来源、ACP 与其他原生接口能力对照、真实实测记录及未验证项。
- docs/design/runtime.md：内部契约、生命周期、原生映射、授权及恢复规则。
- docs/runbooks/runtime-diagnostics.md：安装和认证前提、启动/断线/恢复错误诊断、固定重试规则及脱敏导出。

验收：
- 每项声称支持的能力均可追溯到同一 DSH 版本的官方来源与真实运行证据；不能用其他 Agent 文档证明 DSH 能力。
- 读者按文档能区分 submitted、completed 与 outcome_unknown，并复现真实恢复或理解明确阻断原因。
- 文档没有虚构原生方法、启动参数、价格、部署 URL 或凭据示例；协议缺口均标为待确认。

## 模块内任务

- TASK-01：核实真实 DSH 版本、原生接口与客户端宿主；backend；MS-01
- TASK-02：实现真实 DSH 生命周期、事件与恢复桥接；backend；MS-01

# 任务输入输出与执行契约

## TASK-01 · 核实真实 DSH 版本、原生接口与客户端宿主

形成可追溯的协议证据和唯一选定的原生接入方案；未证明连续对话、工具授权、显式上下文及原生恢复时阻断后续实施，不虚构 ACP 支持。

依赖：无

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| issueBaseline | IssueRepositoryBaselineV1 | 外部输入：Issue #1 正文与本轮提供的仓库快照 | True | 包含已确认的概要阶段边界、指定包名、现有扩展版本与项目绑定源码；标明这是外部基线而非上游任务输出。只引用实际提供的内容，不将关联链接当作已读取正文。 |
| nativeMaterials | NativeDshVerificationInputsV1 | 外部输入：后续获准核验的真实 DSH 安装、对应版本官方材料与隔离测试环境 | True | 必须包含 packageName=@deepseek-ai/dsh、实际安装位置、精确版本及完整性材料、对应版本官方来源、桌面测试环境和可用认证前提；凭据只由原生认证设施提供，不进入任务文档。当前快照未提供这些材料，缺失时任务保持阻断。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| baseline | DesignImplementationBaselineV1 | TASK-02、TASK-03、TASK-06 | 固定对象字段为 issueNumber:integer、extensionVersion:string、vscodeEngine:string、projectStorageKey:string、preservedCommands:string[]、snapshotSources:string[]、approvedScope:string[]、pendingConfirmations:string[]。记录 Issue #1、扩展 0.1.0、VS Code ^1.95.0、dshWorkspace.project.v1 与全部既有命令；不得把概要提案或后续实施范围记为已批准。 |
| protocolEvidence | ProtocolEvidenceV1 | TASK-02、TASK-03、TASK-04、TASK-05、TASK-06 | 固定对象字段为 packageName:string、packageVersion:string、integrity:string、sources:EvidenceSourceV1[]、testEnvironment:VerificationEnvironmentV1、transport:string、protocolVersion:string\|null、protocolProfile:string、hostChoice:string、capabilities:CapabilityEvidenceV1[]、nativeMappings:NativeMappingV1[]、gateStatus:passed\|blocked。EvidenceSourceV1 含 location、version、excerpt；VerificationEnvironmentV1 含 os、vscodeVersion、nodeVersion；CapabilityEvidenceV1 含 name、status:verified\|unsupported\|unknown、sourceLocations:string[]、testRecord:string\|null、limitations:string[]；NativeMappingV1 含 internalOperation、nativeEntry、requestFields:string[]、responseFields:string[]、eventIdentity:string\|null、evidenceLocation。精确记录实际版本、官方接口、宿主和能力差异；只有关键能力真实验证且安全边界成立才输出 passed，unknown 不得当作支持。 |

### 处理步骤

1. 实施前确认概要评审和核验授权；整理 Issue 与快照为 baseline，记录尚待确认的只读策略、上下文变化策略和平台范围，不执行调度。
2. 在拟定 src/runtime/protocolEvidence.js 中定义 ProtocolEvidenceV1 的校验规则；在 docs/design/protocol-evidence.md 记录真实安装包、锁定版本、完整性值、官方来源和实际帮助输出，不猜测安装命令或启动参数。
3. 逐项核验官方 VS Code 客户端、DSH ACP 和其他官方客户端接口的连续 turn、文本/工具事件、授权、上下文注入、取消、断线核对及原生恢复能力；每项绑定同一实际版本的来源和测试记录。
4. 按固定优先级选择一个宿主及协议 profile：满足安全边界的官方 VS Code 客户端优先，其次已证实的 DSH ACP，再次其他已证实官方接口；无法满足时 gateStatus=blocked，不保留未决的实施分支。
5. 用隔离目录完成最小原生能力探测，验证两轮使用同一 providerSessionId、真实授权事件、目录上下文回执和重启后的原生恢复；仅保存脱敏记录。
6. 为 inspectRuntime、openSession、resumeSession、submitTurn、observe、resolveToolApproval、reconnect 和 closeOwnedConnection 写出准确原生映射；上游没有对应能力时明确 unsupported，形成可复制讨论建议，不声称已发帖。

### 验收条件

1. 证据明确回答 DSH 是否支持 ACP、对应协议版本、与官方已有客户端的能力差异及所选路径；未验证项诚实标记。
2. 所有原生入口、启动及认证方式均有同版本来源，未引用 Nous Hermes 接口作为 DSH 证据。
3. protocolEvidence.gateStatus=passed 才能解除后续运行时门禁；输出证据完成与业务验收通过是不同状态。

### 测试场景

1. 证据校验：缺 packageVersion、integrity 或关键能力实测记录时拒绝 passed。
2. 版本一致性：文档版本与安装包版本不同，结果为 blocked。
3. 真实能力探测：同一原生会话两轮、只读工具授权和重新打开后的恢复均留有脱敏日志。
4. 反例：文本中声称“已调用工具”但没有真实原生工具事件，不计为工具能力通过。

### 异常、重试与幂等

- 场景：材料缺失、版本不一致或仅找到其他 Agent 的 ACP 文档；行为：对应能力记为 unknown，门禁阻断；列出所缺材料与来源要求，不输出猜测的 DSH 原生接口。；重试：自动重试 0 次；补齐材料后人工重新核验一次，作为新的证据修订。；幂等：相同包版本、完整性值和来源材料复用证据记录；版本变化必须产生新证据版本。
- 场景：部分能力验证通过，但工具授权、上下文或原生恢复不成立；行为：保留已验证项，将缺口记为 unsupported 或 unknown；阻断 TASK-02 的运行时实施及 MS-01 发布，提交待确认选项。；重试：探测消息与工具自动重试均为 0 次；不以其他 Agent、历史重放或模拟界面补足。；幂等：探测使用独立原生会话及可公开只读夹具，不复用用户业务会话；未确定结果不重复执行。
- 场景：探测提交前后崩溃或并发启动核验；行为：提交前失败不调用原生接口；提交后缺少回执的探测标记结果未知，先核对原生状态；同一测试环境只允许一个核验进程。；重试：自动启动、发送和工具重试均为 0 次；人工重跑必须先确认旧探测已结束。；幂等：以精确版本、测试用例编号和探测请求 UUID 关联记录；无原生去重证明时不宣称上游恰好一次。

设计决策：DEC-01

## TASK-02 · 实现真实 DSH 生命周期、事件与恢复桥接

依据通过门禁的唯一原生 profile，向工作台提供连续对话、真实工具授权、断线核对和原生恢复；本任务为未来实施任务，本轮仅定义契约。

依赖：TASK-01

### 输入

| 名称 | 类型 | 来源 | 必填 | 校验 |
|---|---|---|---|---|
| protocolEvidence | ProtocolEvidenceV1 | TASK-01.protocolEvidence | True | gateStatus 必须为 passed；所选宿主、版本、认证方式和全部内部方法映射明确；实际运行时版本与证据相符。 |
| baseline | DesignImplementationBaselineV1 | TASK-01.baseline | True | 保留既有命令和存储键；实施需在概要及详细设计分别获得明确确认后开始，待确认范围不得默认批准。 |

### 输出

| 名称 | 类型 | 去向 | 成功保证 |
|---|---|---|---|
| runtimeBridge | NativeRuntimeArtifactV1 | TASK-04、TASK-05、TASK-06 | 固定对象字段为 files:string[]、protocolProfile:string、runtimeVersion:string、internalContractPath:string、verificationRecordPaths:string[]。files 指向 protocolEvidence.js、nativeDshAdapter.js、runtimeController.js、toolPolicy.js；internalContractPath 定义 inspectRuntime/openSession/resumeSession/submitTurn/observe/resolveToolApproval/reconnect/closeOwnedConnection 的准确 DTO。产物只实现已核验的原生映射，submitted 不等于完成。 |

### 处理步骤

1. 在 src/runtime/nativeDshAdapter.js 按证据实现唯一原生 profile；不添加假设的 ACP 方法、CLI 参数或 stdout 文本解析后备路径。
2. 在 runtimeController.js 实现 checking、connecting、ready、busy、disconnected、blocked、outcome_unknown 转换；启动与恢复超时固定 30 秒，turn 无事件超时固定 120 秒。
3. openSession 接收 ProjectContextV1，只有收到原生显式上下文接收回执才返回 NativeSessionRefV1；localSessionId 在 MOD-02 创建绑定后由注册关系传入事件和请求处理。
4. submitTurn 接收完整 TurnRequestV1，要求 MOD-02 已完成 pending 台账持久化和会话所有权检查；同一 localSessionId 只允许一个在途请求，按 requestId 阻断重复提交。
5. observe 将真实原生事件映射为 SessionEventV1；sequence 从持久化末值加一生成，不冒充原生游标。只按证据确认的原生事件标识去重，记录跨重连去重能力限制。
6. 在 toolPolicy.js 将授权绑定 localSessionId、contextHash 和 toolCallId；仅允许所选根内测试文件的只读操作，根外、shell、写入、网络及 GitHub 写操作拒绝；执行前通过原生机制落实策略。
7. resumeSession 和 reconnect 使用索引中的 providerSessionId 核对原生状态，禁止历史重发；安全恢复已证实时断线自动重连仅一次、等待 1 秒。
8. closeOwnedConnection 只释放扩展拥有的连接或子进程；日志仅包含脱敏版本、请求 ID、状态、耗时和错误码。

### 验收条件

1. 内部方法与已确定的原生映射一致，真实两轮事件来自指定 DSH。
2. 原生恢复保持相同 providerSessionId，无法恢复时明确失败，不创建替代会话冒充恢复。
3. 授权、固定重试、超时和未知状态行为与总体设计一致；凭据不进入命令行、界面或日志。

### 测试场景

1. 单元：非法事件组合、重复 requestId、BUSY、过期授权和根外读取均拒绝。
2. 故障注入：提交前抛错不调用原生发送；提交后失去回执不自动重发。
3. 真实联调：两个 turn、一次真实根内只读工具及重启恢复。
4. 连接测试：自动重连最多一次，失败后等待用户操作；释放连接不终止用户自有服务。

### 异常、重试与幂等

- 场景：原生版本漂移、认证失败或启动超时；行为：返回 PROTOCOL_UNVERIFIED、AUTH_REQUIRED 或 TIMEOUT，阻断发送；不自动安装软件、换 Agent 或改用未验证协议。；重试：自动启动重试 0 次；用户修复前提后可手动重新检查和启动。；幂等：启动期间单会话串行控制，重复启动点击不创建第二个连接；不删除未知状态的原生会话。
- 场景：工具授权重复、过期、拒绝或部分工具失败；行为：一次性消费真实授权请求；越界或拒绝产生 denied，真实执行失败产生 failed；保留其他已确认事件，不伪造整轮成功。；重试：工具自动重试 0 次；不得重新使用旧 toolCallId 触发执行。；幂等：授权键为 localSessionId+contextHash+toolCallId；已消费的授权请求不得再次批准。
- 场景：请求提交前失败、提交后崩溃或断线；行为：提交前失败保证本次没有调用上游；提交后无确定回执标为 OUTCOME_UNKNOWN，先恢复或查询原生状态。无法核对时阻断重发并提供新会话建议。；重试：自动发送重试 0 次；仅安全恢复已核验时自动重连 1 次，等待 1 秒，不重放 turn 或工具。；幂等：保留 requestId 并与 MOD-02 台账核对；本地重复阻断不等同于上游恰好一次。
- 场景：事件映射错误或并发请求；行为：拒绝不合法事件组合并输出 INTERNAL；第二个在途请求返回 BUSY，首个请求已确认事件仍保留。；重试：错误事件和并发请求自动重试 0 次。；幂等：本地展示以 localSessionId+sequence 去重；原生去重仅使用证据确认的标识。

设计决策：DEC-01、DEC-02


# 设计决策与模式选择

## DEC-01 · 证据门禁驱动的原生协议适配器

### 解决的问题

快照没有证明指定 DSH 的 ACP、客户端事件和恢复能力，直接设计调用会产生虚构接口或误用其他 Agent 协议。

### 为什么采用

先锁定版本与来源，再选择一个实际成立的官方接口；用窄适配器将工作台契约与真实协议分开，使能力不足能明确阻断而非静默替代。

### 替代方案及取舍

更简单的方案是直接从界面启动 CLI 并显示 stdout，但无法可靠证明工具授权、恢复和结构化事件。若官方 VS Code 客户端完整满足需求，可复用它并省去自定义呈现层。

### 代价与适用边界

增加一份能力证据和协议映射的维护成本；每次 DSH 版本升级都要复测。只适用于指定 DSH 的已验证版本，不为多 Agent 或多供应商扩展建立通用插件平台。

### 具体落点

MOD-01 的 ProtocolEvidenceV1、NativeDshAdapter、RuntimeController，以及 inspectRuntime/openSession/resumeSession/observe 内部接口；TASK-01 确定真实上游映射，TASK-02 实现。

关联任务：TASK-01、TASK-02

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
