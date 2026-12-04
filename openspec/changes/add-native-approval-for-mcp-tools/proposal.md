# Agent OS 外部 MCP 工具的原生审批

## Why

管理员可以把 MCP 服务绑定给 Agent，但当前会话运行时只为平台绑定工具构造审批规则。接入方希望让用户在调用指定外部工具前核对目标与参数，并直接在会话中批准或拒绝。

## What Changes

- 在 Agent 的 MCP 绑定上按远程工具配置原生确认，使用现有会话审批与续流接口。
- 在真正调用 MCP 前暂停主 Agent 或子 Agent。决定绑定到当次调用，恢复时重新核验授权。
- SDT6 作为首个验收项目。平台能力可供其他项目使用，接入方无需在业务环境变量中逐个填写 MCP 服务 ID。

## Capabilities

### Modified Capabilities

- `agent-skill-mcp-authorization` 增加外部 MCP 工具的逐次调用确认与恢复规则。

## Impact

涉及 Agent OS 的 MCP 绑定配置、管理界面、工具发现与会话运行时。仅约束经过 Agent OS 的调用；直接使用 MCP SDK 的客户端遵循目标服务自身的访问规则。
