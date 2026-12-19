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
- 协调端和远端使用 `t3-delete-sessions` v1.9.7 及以上版本。已有回执先从协调会话的 T3 消息中取回并复用。同一设备用一个独立清理 worker；运行中的委派由原创建者定向取消。
- worker 用自身真实会话 ID 和完整计划调用 `execute_cleanup_step`，先预览该设备的步骤并处理目录确认，再按顺序执行、累积完整 JSON 回执。**在执行启用 `self_cleanup_worker=true` 的最后一步之前**，先通过 `tool_search` 预加载 `t3_thread_send`（若为延迟工具）；最后一步返回后，立即用 `t3_thread_send(mode="queue")` 将完整回执数组发给协调会话（仅作结果交付），并在最终答复中原样输出同一完整回执数组，确保双路交付不丢失。
- 协调者按环境、会话和节点核对 `deleted` 或 `already_deleted` 及原生清理结果。将完整回执数组原样传给本机 `delete_subsessions`；`workerSelfCleanup` 应包含匹配 worker 的 `thread_id` 和 `status`。工具接受 `status: "scheduled"` 作为 worker 自清理调度凭据，无需跨设备读取 `receipt_path`。调度状态与独立进程的最终删除状态分别报告。
- 若旧回执缺少字段或本机仍报 `blocked_by_remote_descendants`，保留本机会话。优先复用已送达的回执，或通过已连接且具备文件访问能力的通道取回远端已有的最终回执。`thread_not_found` 只核实 T3 状态，不能代替工具回执。避免为读取回执反复新建当前会话的后代；缺少有效交付通道或原生清理未核验时，报告具体受阻分支。
