<!-- dsh-design-wiki -->

[文档目录](https://github.com/gmij/dsh-vscode/wiki/DSH-Documents) · [本设计](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-Run-38188700247) · [版本记录](https://github.com/gmij/dsh-vscode/wiki/Issue-1-Overview-History)

来源：[Issue #1](https://github.com/gmij/dsh-vscode/issues/1) · [DSH run 38188700247](https://github.com/gmij/dsh-vscode/actions/runs/38188700247)

# 文档交付与验收


## MOD-01 · 原生 DSH 协议与运行时桥接

## 文档交付

- docs/design/protocol-evidence.md：精确 DSH 版本、官方来源、ACP 与其他原生接口能力对照、真实实测记录及未验证项。
- docs/design/runtime.md：内部契约、生命周期、原生映射、授权及恢复规则。
- docs/runbooks/runtime-diagnostics.md：安装和认证前提、启动/断线/恢复错误诊断、固定重试规则及脱敏导出。

验收：
- 每项声称支持的能力均可追溯到同一 DSH 版本的官方来源与真实运行证据；不能用其他 Agent 文档证明 DSH 能力。
- 读者按文档能区分 submitted、completed 与 outcome_unknown，并复现真实恢复或理解明确阻断原因。
- 文档没有虚构原生方法、启动参数、价格、部署 URL 或凭据示例；协议缺口均标为待确认。

## MOD-02 · 项目会话工作台与验收交付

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