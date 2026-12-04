# Proposal

## Why

p3demo 的一次能力介绍在浏览器中表现为承载全文的单条 `text-delta`，随即结束。Agent OS 在输出链里暂存整个文本块，使得模型已经生成的普通正文要等到块尾才可见。

## What Changes

- 让客户端在模型继续生成时即可读取已通过校验的独立语句，并保持文本顺序。
- 对跨片段的外部操作声明核对工具证据，对敏感数据按输出策略脱敏；需要整块判断时允许等待。
- 以暂停上游的测试直接验证首段到达时间，同时核对流结束后的会话记录。

## Capabilities

### New Capabilities

### Modified Capabilities

- `agent-conversation-runtime`：规定普通回复增量可见的条件，以及操作声明、工具前言与输出脱敏的发布边界。

## Impact

调整 dataclaw 内 Agent OS Service 的 DeepAgents 对话输出链及其测试。p3demo、DataClaw Web 等客户端继续消费现有 SSE 事件，无需协议、数据库或客户端升级。
