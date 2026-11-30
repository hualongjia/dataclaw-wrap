# Proposal

## Why

P3Demo 已通过独立 OAuth Client 完成首轮对话，接入首页仍要求部署方另行确认 Client 信任方式。下一家接入方还要阅读 P3Demo 源码才能拼出首轮请求、消费流式回复，并判断哪些场景已有真实登录记录。

## What Changes

- 在 README 说明同一 Auth3 Issuer 的用户访问令牌、租户内应用 App-Key、精确方法和路径，以及应用和资源授权如何配合。索引链接到覆盖一期 26 个操作的主题，标明 P3Demo 的额外封装适用范围。
- 在会话主题串起 Agent 列表与详情、模型绑定、创建个人会话、发送首条消息和读取 SSE。用同一组示例 ID 演示如何从上游事件取出审批所需标识，区分上游协议与 P3Demo 的页面事件。
- 按场景整理 README 和各主题中的验证结论。保留真实身份、自动化回归及已接受未实测项的证据边界，清理同一页内互相冲突的旧结论。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

无。此次交付是现有接口的接入说明，采用 `skip_specs: true`。

## Impact

实施范围为 `dataclaw/docs/third-party-api/` 中的 README 和五个已有主题。以 Agent OS 的认证规则、控制器和流事件实现核对契约，以 P3Demo 客户端核对转发差异，以既有联调记录核对验收范围。验收采用静态核对和示例检查。
