# Proposal

## Why

Agent OS 管理端现在用 Vue 实现。迁移到 React 后，可以直接复用 p3demo 已采用的 React 版 EJ 组件，让维护者在两个项目里使用相同的组件和样式约定。

## What Changes

- 将 `apps/agent-os/web` 的入口、路由、视图、响应式状态及组件测试迁移到 React 19。保留现有地址、菜单分组、授权语义、业务操作和请求契约。
- 切换管理端 React 入口时同步切换该应用的 TypeScript JSX 配置，并在浏览器中验证生产构建的组件挂载和交互。
- 由管理端显式引用 `vendor/ej-ui` 与 `vendor/ej-ai`。表格、弹窗、表单、导航和 AI 内容展示参考 p3demo；菜单名称、品牌配置及操作反馈使用 Agent OS 的业务内容。
- 在独立 worktree 中分批迁移，以模型中心供应商编辑为首条验收流程。全部入口验证通过后切换正式构建。

## Capabilities

### New Capabilities

无。此次交付为既有管理端的框架迁移。

### Modified Capabilities

无。已有权限、资源归属、任务及其他业务规格继续作为回归依据。

## Impact

实施位于内层仓库的 `feat/agent-os-web-react` 分支。变更涉及管理端、两个已准备好的 Git 子模块和 pnpm 锁文件；共享构建配置只在应用接入确有需要时调整。其他 Vue 应用继续使用 `external/ej-ai`。服务端、数据库、顶层 ej-tooling 与 leaf-core 接入均在范围之外。
