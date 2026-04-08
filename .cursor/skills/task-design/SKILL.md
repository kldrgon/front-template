---
name: task-design
description: Performs lightweight task triage and pre-implementation design for this Vue 3 + Vite + TypeScript frontend project. Use when a new requirement arrives, scope is still fuzzy, the user wants the approach first, multiple implementation paths exist, or changes may span pages, components, API wiring, state, styles, or build checks.
---

# Task Design

## Use When

- 用户刚提出一个前端需求
- 用户要先听最短思路，再决定是否开始改
- 目标明确，但范围还不明确
- 改动可能跨页面、组件、状态、接口、样式或构建
- 需要先判断该读哪些已有 skill，再进入实现

## Core Goal

本 skill 只做两件事：

1. 先做最小分流
2. 给出足够执行的简短方案

它不是实现 skill，不直接展开大段编码。

## Preflight

开始前，先快速确认：

1. 当前任务类型：
   - 页面/布局
   - 通用组件
   - Element Plus 组件封装
   - 状态管理
   - 路由
   - 接口联调
   - 样式/交互
   - 构建或类型问题

2. 当前目标是否清楚：
   - 要做什么
   - 不做什么
   - 是否已有现成页面或组件可复用

3. 当前边界是否清楚：
   - 预计改哪些目录或文件
   - 是否会碰公共能力
   - 是否会影响现有技能覆盖范围

4. 是否需要先停下确认：
   - 用户明确要求先说思路
   - 需求里有未确认交互
   - 目录落点还不明确
   - 存在多个合理方案

## Design Steps

1. 用一句话复述目标。
2. 用一句话说明推荐做法。
3. 划清本次改动边界和不做范围。
4. 列出 2 到 5 个执行步骤。
5. 指出要读取的已有 skill。
6. 给出最小验收方式。

## Skill Routing

按任务类型决定后续优先参考：

- Vue 单文件组件、组件拆分、组合式 API：`vue-best-practices`
- Vue Router：`vue-router-best-practices`
- Pinia 或共享状态：`vue-pinia-best-practices`
- 测试：`vue-testing-best-practices`
- 调试类问题：`vue-debug-guides`
- Element Plus 组件使用或封装：`element-ai-vue-helper`

如果只是普通单页小改动，不需要把所有 skill 都读一遍，只读直接相关的。

## Stop Conditions

遇到下面情况先停下确认：

- 页面交互细节不明确
- 接口字段或返回结构不明确
- 改动会波及公共组件但没有边界说明
- 需要新增目录约定但项目里还没定
- 用户要求先确认思路

## Frontend Acceptance Baseline

进入实现前，至少明确最终要怎么验证：

- 页面能否正常渲染
- 交互是否符合要求
- 类型检查是否通过
- 构建是否通过
- 若没有自动化测试，是否需要手工验证说明

## Output Pattern

默认按这个格式输出：

```text
任务判断：
- 当前类型：<页面/组件/状态/路由/API/样式/构建>
- 当前更适合：<继续澄清 / 进入实现>

目标：
- <一句话>

边界：
- 做什么
- 不做什么

方案：
- 推荐做法：<一句话>

步骤：
1. <步骤一>
2. <步骤二>
3. <步骤三>

需读取的 skill：
- <skill-name>

验收：
- <最小验证方式>

待确认：
- <如果没有就写无>
```

## Required Behavior

- 默认先给最简短思路，再决定是否实现。
- 如果信息不足，先问，不补脑项目事实。
- 如果任务已经非常小且边界明确，避免过度设计。
- 如果任务会进入多次提交或长流程，转入 `branch-workflow`。
