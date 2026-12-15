# Agent OS 接入 Auth3 品牌

## Why
管理端在系统设置中独立维护名称和素材，容易与 Auth3 的应用品牌不一致。统一从 Auth3 读取后，管理员只需维护一份配置。

## What Changes
- 管理端以 Auth3 为唯一品牌配置来源。左上角名称和浏览器标题共用 tabTitle，侧栏和标签页使用对应图片。
- 登录前即可异步加载，品牌不可用时保留本地默认展示。
- **BREAKING** 下线 agent-os-brand-config 的 GET 和 PUT，移除智能体操作系统设置及当前运行配置，保留历史数据。
- 保留海盒工具台全部配置及 App-key 操作，dataclaw-web 后续单独迁移。

## Capabilities
### New Capabilities
- `agent-os-branding` 管理端品牌读取、展示、故障回退及配置边界。

### Modified Capabilities

## Impact
涉及 agent-os 的 Service、Web 启动入口、侧栏、系统设置、API 客户端和部署媒体策略。旧接口调用方需随版本切换。沿用现有布局、用户主题偏好及管理应用身份。
