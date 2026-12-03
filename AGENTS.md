# Agent workflow

Read README.md before work. Use the current user request to determine the goal, scope, and completion criteria.
Read further docs or relevant source only as needed; no mandatory layer traversal.
Run checks, update necessary usage docs, verify, then close with a knowledge summary.
Docs contain purpose and usage only. Notes and temporary findings are optional.
Check the working tree before editing. If the user changes a file during the task, re-read it and verify the result again.
Keep modifications in Git task branches. Use git_status to resume, git_create to allocate a worktree before assigning a writing delegate; explicitly set its working directory and allowed paths. Read-only delegates need no branch.
Review git_diff, git_commit, then test and git_verify the exact commit. Integrate verified workers into the managed coordinator only; test the combined result again. Main merge/push requires human approval. Never stash/reset user changes automatically.

## 笔记维护

- 整理一个主题前先读该主题的 README。新增入口应指向有正文的笔记，或能继续导航的索引页。
- 移动或改名时查找旧路径和旧文件名，更新相关索引、双链和附件引用。保留已有的别名和标签。
- 遇到空白笔记，先查哪些页面引用了它。优先补全索引直接指向的条目，其余可保留为选题占位。
- 公开笔记的同步范围见根目录 README 和 .gitignore。本地配置、凭据和私有附件留在本机。
