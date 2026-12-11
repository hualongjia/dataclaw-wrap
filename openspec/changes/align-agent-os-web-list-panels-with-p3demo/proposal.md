# 管理端公共列表面板

## Why

定时任务已按 p3demo 的 examples 页校准，但其他管理列表仍混用分离的搜索卡片、偏浅的正文和手写分页。将这套展示方式推广到同一管理端，用户跨页面时可以在相同位置找到筛选、刷新和翻页入口。

## What Changes

- 从定时任务提取公共面板，统一明暗主题下的文字、背景、边框、间距和阴影。
- 标准列表在同一面板呈现筛选、操作、数据和分页。沿用各页的查询条件、权限、业务字段和默认每页条数。
- 多表页按数据集组织面板。概览、沙盒实例和权限树按自身用途采用公共外观，并保留已有交互。
- 依次迁移已使用组件分页的列表、手写分页列表、多表与嵌入表格。各批次以定时任务作为视觉对照。

## Capabilities

### New Capabilities

- `admin-list-panels` 规定 Agent OS 管理列表的外观、查询操作、分页反馈，以及多表和特殊表格中的适用范围。

### Modified Capabilities

## Impact

OpenSpec 文档位于外层 `dataclaw-wrap`。实施使用已有 Git worktree `dataclaw-agent-os-react`，分支 `feat/agent-os-web-react`，目标目录为 `apps/agent-os/web`。复用现有 `@ej/ui` 和服务端接口。p3demo examples 是只读视觉参考。
