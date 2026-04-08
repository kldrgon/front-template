---
name: branch-workflow
description: Runs a full multi-step delivery workflow for this Vue 3 + Vite + TypeScript frontend project, from branch goal and commit plan to implementation, verification, readiness check, and PR handoff. Use when a task should be executed as a long-running branch or worktree flow instead of a one-shot change.
---

# Branch Workflow

## Use When

- 任务会持续多个 commit
- 需要先确认方案，再连续开发
- 需要按页面、组件、接口联调、状态、样式分步提交
- 需要在分支内反复做自检
- 需要在分支完成后再进入 PR 阶段

## Core Rules

- 先确认分支目标，再开始长流程。
- 没有用户确认过的方案，不进入连续编码。
- 没有 commit plan，不开始多步开发。
- 一个 commit 只做一件事，不混入无关改动。
- 每个 commit 提交前都要 quick review。
- 分支完成前要做 readiness check。
- 正式 review 默认在 PR 阶段，不和 quick review 混写。

## Stop Conditions

遇到下面情况先停下：

- 分支目标不清
- 当前工作载体未确认
- commit plan 未确认
- 某个 commit 范围过大
- 当前改动已经偏离计划
- 验证结果未达标

## Workflow

### 1. Confirm Goal

先确认：

- 一句话分支目标
- 本次范围
- 明确不做什么

### 2. Choose Working Carrier

先决定使用：

- 普通 `branch`
- `git worktree`

适合并行开发、隔离目录或减少来回切分支时，优先考虑 `git worktree`。

分支命名规范如果项目里还没定，就保留占位并先问用户。

### 3. Prepare Commit Plan

进入实现前先写并确认 commit plan。

前端任务推荐按下面边界拆：

- 页面骨架
- 组件实现
- 状态或数据流
- 接口接入
- 样式和交互修正
- 测试或验证补充

如果某一步仍然过大，再补子计划。

### 4. Execute One Step

执行当前计划项时：

- 只做当前范围
- 不提前实现后续步骤
- 不顺手夹带无关重构
- 需要时读取相关 Vue / Router / Pinia / Element Plus skill

### 5. Quick Review Current Step

提交前至少检查：

- 是否仍然符合当前 commit 目标
- 是否混入无关文件
- 页面和交互是否符合预期
- 是否需要类型检查
- 是否需要构建验证
- 若项目已有测试，是否需要补测试

### 6. Validate Current Step

当前项目默认优先做这些检查：

- `bun run type-check`
- `bun run build`

若某次改动只影响局部页面，也至少说明手工验证结果。

### 7. Commit Current Step

只有 quick review 和必要验证通过后才提交。

不要积压多个计划项后一起提。

### 8. Loop

对下一个计划项重复：

- 读计划
- 实现
- quick review
- 验证
- 提交

### 9. Branch Readiness Check

进入 PR 前检查：

- commit plan 是否完成
- 是否还有未提交改动
- 类型检查是否通过
- 构建是否通过
- 页面主流程是否已验证
- 是否残留临时代码、占位实现或调试输出
- 是否还有需要用户说明的风险点

### 10. PR Handoff

分支 ready 后再进入 PR 阶段。

需要交代清楚：

- 本分支完成了什么
- 还没做什么
- 做了哪些验证
- 还有哪些风险或待确认项

## Mandatory Re-read Points

下面这些时机必须回读本 skill：

- 第一次进入长流程时
- 每次准备开始新的 commit 前
- quick review 前
- readiness check 前
- 用户临时改目标或边界时

下面这些时机必须回读 `commit-plan-reference.md`：

- 第一次写 commit plan 时
- 修改 commit plan 时
- 发现某个 commit 过大时
- 准备开始下一项时

下面这些时机必须回读 `restart-placeholders-reference.md`：

- 任务中断后恢复时
- 需要判断当前做到哪一步时
- 需要判断下一步动作时

## Required Behavior

- 如果缺目标，先问。
- 如果缺计划，先补计划。
- 如果验证不通过，先修正，不直接继续下一个 commit。
- 如果当前项目没有自动化测试，不假装已有测试，要明确写手工验证。
- 如果任务变成长流程，主动使用本 skill。

## Additional Resources

- commit 计划表见 [commit-plan-reference.md](./commit-plan-reference.md)
- 重启占位符见 [restart-placeholders-reference.md](./restart-placeholders-reference.md)
