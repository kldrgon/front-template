# Restart Placeholders Reference

## Goal

这组占位符用于长流程任务中断后的快速恢复。

## Required Placeholders

```text
[BRANCH_GOAL]
[BRANCH_NAME]
[WORKING_CARRIER]
[BRANCH_SCOPE]
[COMMIT_PLAN_PATH]
[CURRENT_COMMIT_ID]
[CURRENT_COMMIT_GOAL]
[CURRENT_COMMIT_STATUS]
[LAST_COMPLETED_COMMIT]
[LAST_VALIDATION]
[BRANCH_READINESS_STATUS]
[PR_REVIEW_STATUS]
[NEXT_ACTION]
[BLOCKERS]
[PENDING_USER_CONFIRMATIONS]
```

## Meaning

| 占位符 | 说明 |
|---|---|
| `[BRANCH_GOAL]` | 本次分支一句话目标 |
| `[BRANCH_NAME]` | 当前分支名 |
| `[WORKING_CARRIER]` | `branch` 或 `worktree` |
| `[BRANCH_SCOPE]` | 本次范围和不做项 |
| `[COMMIT_PLAN_PATH]` | 当前 commit plan 的位置 |
| `[CURRENT_COMMIT_ID]` | 当前执行到的计划项 |
| `[CURRENT_COMMIT_GOAL]` | 当前计划项目标 |
| `[CURRENT_COMMIT_STATUS]` | `planning` / `doing` / `quick-reviewing` / `committed` / `blocked` |
| `[LAST_COMPLETED_COMMIT]` | 上一个已完成的计划项 |
| `[LAST_VALIDATION]` | 最近一次验证结果 |
| `[BRANCH_READINESS_STATUS]` | `not-ready` / `checking` / `ready` |
| `[PR_REVIEW_STATUS]` | `not-opened` / `waiting-review` / `changes-requested` / `approved` / `not-applicable` |
| `[NEXT_ACTION]` | 现在最直接的下一步 |
| `[BLOCKERS]` | 当前阻塞点 |
| `[PENDING_USER_CONFIRMATIONS]` | 仍需用户确认的事项 |

## Recommended Block

```text
[BRANCH_GOAL]: <一句话目标>
[BRANCH_NAME]: <branch-name>
[WORKING_CARRIER]: <branch-or-worktree>
[BRANCH_SCOPE]: <本次范围与不做项>
[COMMIT_PLAN_PATH]: <path>
[CURRENT_COMMIT_ID]: C2
[CURRENT_COMMIT_GOAL]: 接入详情接口并完成数据展示
[CURRENT_COMMIT_STATUS]: doing
[LAST_COMPLETED_COMMIT]: C1
[LAST_VALIDATION]: bun run type-check passed
[BRANCH_READINESS_STATUS]: not-ready
[PR_REVIEW_STATUS]: not-opened
[NEXT_ACTION]: 完成当前页面空态展示后做 quick review
[BLOCKERS]: 无
[PENDING_USER_CONFIRMATIONS]: 是否保留当前 loading 交互
```

## Update Timing

建议在这些时机更新：

1. 工作载体确认后
2. commit plan 确认后
3. 切换到下一个 commit 时
4. 做完一次验证后
5. 完成一次提交后
6. readiness 状态变化时
7. 出现新的阻塞点时

## Recovery Flow

任务恢复时优先按这个顺序看：

1. `[BRANCH_GOAL]`
2. `[CURRENT_COMMIT_ID]`
3. `[CURRENT_COMMIT_STATUS]`
4. `[LAST_VALIDATION]`
5. `[NEXT_ACTION]`
6. `[BLOCKERS]`
7. `[PENDING_USER_CONFIRMATIONS]`

如果这些信息还不够，再回读完整 plan 和相关 skill。
