# agent-os-branding Specification

## Purpose
让管理端用户在登录前后看到由 Auth3 管理应用统一维护的品牌，确保品牌服务异常时仍可正常使用控制台，同时保持海盒工具台的配置独立。

## Requirements

### Requirement: 公开读取管理应用品牌
服务端 SHALL 向匿名和已登录用户提供同一管理应用的只读品牌，凭证仅留在服务端。

#### Scenario: 正常读取
- **WHEN** 浏览器不指定应用和租户请求品牌
- **THEN** 成功响应的 data 仅包含 logoUrl、tabTitle、faviconUrl 三个字符串

#### Scenario: 品牌更新
- **WHEN** Auth3 更新品牌且当前实例距上次成功读取已满五分钟
- **THEN** 首次刷新重新获取品牌，并发请求共享该次读取

#### Scenario: 上游异常
- **WHEN** 取票失败、上游超时、响应无效或应用编码不匹配
- **THEN** 返回 503，失败不缓存，后续请求可重新读取

### Requirement: 公开接口限流
品牌读取 SHALL 按 IP 限流，覆盖匿名访问和缓存命中。

#### Scenario: 超过额度
- **WHEN** 同一实例同一 IP 在 60 秒窗口内发起第 61 次请求
- **THEN** 返回 429 和 Retry-After，窗口结束后恢复额度

### Requirement: 管理端品牌展示
管理端 SHALL 在启动时异步应用品牌，切换路由和折叠侧栏时保持一致。

#### Scenario: 三项配置有效
- **WHEN** 品牌加载完成并切换侧栏状态
- **THEN** 展开名称和浏览器标题均为 tabTitle，展开与折叠均显示 logoUrl，标签页图标使用 faviconUrl

#### Scenario: 加载缓慢或失败
- **WHEN** 品牌请求尚未完成或失败
- **THEN** 登录及主界面可用，默认显示海盒智能体操作系统、浏览器标题 Agent OS、本地 /logo.png 和入口默认图标，已有会话不受影响

#### Scenario: 部分字段不可用
- **WHEN** 标题空白、图片地址为空或 Logo 加载失败
- **THEN** 受影响项独立回退到各自默认值，其他有效字段继续展示，失败的 Logo 地址不循环重试

### Requirement: 系统设置边界
管理端 SHALL 停止本地品牌读写，保留历史数据和海盒工具台原有功能。

#### Scenario: 打开系统设置
- **WHEN** 管理员访问 /system-settings
- **THEN** 不再显示智能体操作系统基础信息、名称、副标题、品牌主题色、支持邮箱、品牌素材、保存按钮和当前运行配置

#### Scenario: 旧接口退役
- **WHEN** 调用原 agent-os-brand-config GET 或 PUT
- **THEN** 旧路由不再提供服务，历史记录不被修改或删除

#### Scenario: 保存海盒工具台
- **WHEN** 管理员修改工具台名称、上传预览素材并保存或更新 App-key
- **THEN** 原有功能继续生效，管理端品牌和用户明暗主题保持独立
