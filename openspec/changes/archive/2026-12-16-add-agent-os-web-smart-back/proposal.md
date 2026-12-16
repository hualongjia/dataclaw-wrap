## Why

管理员从筛选后的列表进入子页时，面包屑只能指向固定上级，审批和技能还各有独立返回链接。统一入口和来源恢复能让管理员继续处理原来的记录。

## What Changes

- 在所有独立详情、新建、编辑和配置子页的面包屑左侧提供「← 返回」，移除重复链接，保留上级导航。
- 优先回到可信站内来源，直达时回到所属菜单，离开未保存的表单前确认。
- 返回列表时恢复筛选、搜索、页签、排序、分页和滚动位置，重新加载业务数据。

## Capabilities

### New Capabilities

无。

### Modified Capabilities

- `admin-console-layout`：统一子页返回、来源判断和离开确认。
- `admin-list-panels`：按访问记录恢复列表上下文。

## Impact

涉及 dataclaw/apps/agent-os/web 的 AdminLayout、路由元数据、列表与表单视图及前端测试。沿用 React Router 和 @ej/ui，无后端接口、数据库或依赖变更。
