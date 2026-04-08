# Commit Plan Reference

## Goal

`commit plan` 用来把一个前端分支拆成可连续执行、可快速检查、可独立提交的最小单元。

## Core Rules

- 一个 commit 只做一件事
- 一个 commit 应能一句话说清目标
- 一个 commit 应能独立 quick review
- 功能、测试、文档尽量不要无边界混在一起
- 如果当前项目没有测试，也要显式写验证方式

## Recommended Fields

主表建议至少包含：

| 字段 | 说明 |
|---|---|
| `id` | 当前计划项编号 |
| `type` | `feat` / `fix` / `refactor` / `test` / `docs` |
| `goal` | 本次提交只做什么 |
| `scope` | 涉及哪些目录或文件类型 |
| `exclude` | 明确不该混入什么 |
| `implementation` | 主要实现点 |
| `validation` | 本次如何验证 |
| `quick-review` | 提交前检查点 |
| `status` | `pending` / `doing` / `quick-reviewing` / `committed` |

## Template

```markdown
| id | type | goal | scope | exclude | implementation | validation | quick-review | status |
|---|---|---|---|---|---|---|---|---|
| C1 | feat | [只做一件事] | [目录/文件范围] | [禁止混入项] | [主要实现点] | [type-check/build/手工验证] | [提交前检查点] | pending |
```

## Frontend Split Hints

前端项目优先按这些边界拆：

1. 页面骨架和路由接入
2. 组件实现
3. 状态管理或 composable
4. API 接入和数据映射
5. 样式与交互修正
6. 测试或验证补充

如果某一项同时碰了多个边界，通常应该继续拆。

## Quick Review Checklist

每个 commit 至少检查：

- 是否偏离 `goal`
- 是否超出 `scope`
- 是否混入 `exclude`
- 页面是否能正常渲染
- 关键交互是否可用
- 是否需要 `bun run type-check`
- 是否需要 `bun run build`
- 是否还可以继续拆小

## Example

```markdown
| id | type | goal | scope | exclude | implementation | validation | quick-review | status |
|---|---|---|---|---|---|---|---|---|
| C1 | feat | 搭建词条详情页基础骨架 | `src/views/` `src/router/` | API 接入、样式细修 | 新增页面结构与路由入口 | 手工打开页面检查路由跳转 | 检查是否只含页面骨架改动 | pending |
| C2 | feat | 接入详情接口并完成数据展示 | `src/api/` `src/views/` `src/composables/` | 全局样式调整 | 补接口请求、状态和展示逻辑 | `bun run type-check` + 手工验证成功/空态 | 检查是否混入样式大改 | pending |
| C3 | fix | 修正详情页交互和样式问题 | `src/views/` `src/components/` | 路由和 API 结构改动 | 修正按钮状态、loading 和局部样式 | `bun run build` + 手工交互验证 | 检查是否只含交互和样式修正 | pending |
```

## Common Mistakes

- 把整个分支写成一个 commit
- `goal` 过大，无法一句话说清
- `scope` 不写，导致不断越界
- 有验证要求但 `validation` 留空
- commit 已完成但 `status` 不更新
