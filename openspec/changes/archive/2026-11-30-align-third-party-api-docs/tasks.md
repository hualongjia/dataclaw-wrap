# Tasks

## 1. 接入前置条件

- [x] 1.1 在 README 修订独立 OAuth Client 的接入说明。对照 `auth-validation.middleware.ts` 和 `auth-validation.service.ts` 核对后端请求头、令牌内省、同租户应用解析和资源授权，确认示例仅使用占位凭据。
- [x] 1.2 将 Agent 选择 2 项、会话 10 项、产物 3 项及任务 11 项链接到对应主题。逐项比对两个外部用户路由判定函数的 HTTP 方法、数字 ID 和路径；列出上传、反馈、技能、MCP、知识空间与数据源目录的适用边界。

## 2. 从选择 Agent 到读完首轮回复

- [x] 2.1 在 conversations.md 添加可依次调用的上游请求及响应摘录。从 agents-and-models.md 的可用 Web Agent 和模型绑定取得运行参数，再建会话并发送首条消息。用合成响应逐步代入下一请求，检查 JSON、字符串 ID、请求头与字段名，并核对 P3Demo 的 agent-os.client.ts 和 ai-runtime-resolver.service.ts。
- [x] 2.2 补充普通回答和工具审批两条 SSE 示例。逐帧核对上游 `message-meta`、`text-delta`、`tool-approval-request`、`finish`、`error`、`abort` 及 `[DONE]`；沿示例追踪助手消息和每项审批的 ID，确认能构造该会话的完整 `decisions`。对照 P3Demo 的 sse-stream.ts 检查转发事件与上游事件的标注。

## 3. 校准真实联调与自动化验证记录

- [x] 3.1 整理 agents-and-models.md、conversations.md、scheduled-tasks.md 的冲突段落。逐场景核对 2026-11-27 实测记录，覆盖平台托管模型对话、工具审批、任务 11 项操作、删源联动和本人跨应用读取拒绝；保留其他用户、其他租户及真实多轮或子 Agent 用量的 `accepted-not-tested` 标记及适用范围。
- [x] 3.2 核对 plan-mode.md、conversation-artifacts.md 与归档验证记录。对计划问题离开重开、真实 Linux 环境下产物生成及重开下载、覆盖或移动后的读取分别说明当前证据。检查每项真实验收声明均能定位到对应的执行记录。
- [x] 3.3 同步 README 状态摘要。逐条打开五个主题链接，确认首页和正文对同一场景的状态一致，示例与真实联调记录可区分，读者从首页能够找到首轮调用、审批提交和产物下载的对应说明。
