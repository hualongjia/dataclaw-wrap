## Why

SDT6 和 p3demo 采用当前用户令牌认证。Agent OS 的可选调用签名需要接入方额外管理密钥，现决定停止发送。

## What Changes

- **BREAKING** 停止读取 MCP 签名目标和发送调用签名头，移除专用签名代码、配置与测试。
- 保留用户令牌透传、动态绑定、轮次策略、原生审批、参数摘要校验和消息关联。

## Capabilities

### Modified Capabilities

- agent-skill-mcp-authorization：明确 HTTP 工具调用的认证和授权边界。

## Impact

涉及 Agent OS Service 和 Turbo 开发配置。强制验签的接收方须先迁移。无数据库迁移，不改实际环境或其他系统。
