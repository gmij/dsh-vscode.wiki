<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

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
