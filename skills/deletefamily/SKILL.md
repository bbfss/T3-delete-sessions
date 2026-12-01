---
name: deletefamily
description: 用户独立发送 /deletefamily 或 $deletefamily 时，先删除全部后代，最后删除当前会话。
---

# 删除后代及当前会话

1. 执行 [deletechilds 的后代清理流程](../deletechilds/SKILL.md)，保留远端成功回执。只有远端、本地后代均已核验清完，或已确认没有后代时，才继续。任一分支受阻时保留当前会话供重试。
2. 用相同的 `target_host`、`db_path`、`thread_id` 及已有的 `remote_receipts` 调用 `schedule_delete_family(dry_run=true)`，检查当前会话自身的工作目录。列出需确认的 Git 目录时，询问用户是否一并删除；只在同意后传 `confirm_remove_git_worktrees=true`。
3. 使用同一组参数调用 `schedule_delete_family(dry_run=false)`。收到 `scheduled_detached_delete` 后，告知用户最终回执的 `receipt_path` 并结束回合。独立进程执行自删，最终结果以回执为准。
