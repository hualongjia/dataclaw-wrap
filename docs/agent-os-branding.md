# Agent OS 品牌接入

2026-12-15 按 Service 的 dotenv-expand 规则核对 DEV 部署配置与 Auth3 登记，管理机器凭证一致。实际取票及 GET /api/v3/app/profile 均返回 200，applicationCode 为 dataclaw-admin-dev，三个展示字段均为字符串。Logo 和 favicon 来源均为 http://auth3-service.dev.jinxin.cloud。该记录验证上游绑定，未验证线上 Pod 挂载。localhost 使用 dataclaw-admin-localhost。

管理端通过 GET /api/v1/app/branding 匿名读取展示字段。每实例缓存成功结果五分钟，失败返回 503。连接 IP 每分钟限 60 次，代理共享额度时需核对实际入口。

DEV 管理入口 http://agent-os.dev.jinxin.cloud/ 返回 200，响应头 img-src 允许当前媒体协议。以该入口为 Referer 匿名获取 Logo 和 favicon 均返回 200 image/png，无需放宽 CSP。HTTPS 环境须使用 HTTPS 图片并复核最终来源。

发布时先提供新接口，刷新管理端静态资源，确认导航、标签页和工具台保存正常，旧客户端退出后再部署移除旧接口的版本。回滚先恢复旧 Service 再恢复旧 Web。无需清理历史配置。发布后按实例验证第 61 次请求返回 429、故障回退及品牌修改五分钟后刷新生效，测试后还原。

本地 Nest 控制器连接实际 DEV Auth3，匿名请求第 1 和 60 次返回 200，data 仅含三个约定字段。第 61 次返回 429，Retry-After 为 60 秒。旧路由 GET、PUT 在控制器测试中均返回 404，模拟历史记录无读写，新租户不再创建该设置。

2026-12-15 DEV 入口 http://agent-os-service.dev.jinxin.cloud/api/v1/app/branding 仍返回 404。实际登录展示、入口限流、故障回退及测试品牌变更与恢复待发布后验证。
