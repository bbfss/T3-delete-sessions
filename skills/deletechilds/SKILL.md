---
name: deletechilds
description: 用户独立发送 /deletechilds 或 $deletechilds 时，删除当前会话的全部后代，保留当前会话。
---

# 删除后代

1. 从 `t3_thread_list` 获取真实 `currentThreadId`，用 `inspect_target` 获取本机 `hostname` 和 `db_path`。以这三项作为 `thread_id`、`target_host`、`db_path` 调用 `delete_subsessions(dry_run=true)`。范围只含当前节点的后代，保护当前会话及其原生端点。
2. 若预览发现 `remoteChildren` 或已有跨设备登记，先走下方远端步骤。远端全部核验后，携带 `remote_receipts` 调用本机 `delete_subsessions(dry_run=false)`。纯本机直接执行本地步骤。每次预览列出 `worktreeConfirmationsRequired` 时，先确认列出的目录是否一并删除，仅在用户同意后传 `confirm_remove_git_worktrees=true`。
3. 核对返回的 T3、原生会话及目录结果，报告实际完成和受阻项。没有后代即结束。

## 远端步骤

- 用真实环境与会话 ID 调用 `plan_cross_device_cleanup(current_environment_id, current_thread_id)`。有额外登记时一并提供完整 `registry`。按计划从深到浅处理；遇到回派本机的顺序冲突则保留现场。
- 运行中的委派由原创建者定向取消。在所属设备由独立清理 worker 使用完整计划，逐项调用 `execute_cleanup_step(plan, node_id, receipts, worker_thread_id, dry_run)`。使用 worker 自身的真实 ID，先预览、处理目录确认，再执行。逐步累积回执，回传最后一步的 `workerSelfCleanup` 结果。
- 按环境、会话与节点核对每份回执，只接受核实的 `deleted` 或 `already_deleted`。远端离线、原生清理未完成或回执缺失时，报告未完成分支并保留本机会话。
