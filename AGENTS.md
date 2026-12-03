# Agent workflow

Use the current user request to determine the goal, scope, and completion criteria.
Read further docs or relevant source only as needed; no mandatory layer traversal.
Run checks, update necessary usage docs, verify, then close with a knowledge summary.
Docs contain purpose and usage only. Notes and temporary findings are optional.
Check the working tree before editing. If the user changes a file during the task, re-read it and verify the result again.
Keep modifications in Git task branches. Use git_status to resume, git_create to allocate a worktree before assigning a writing delegate; explicitly set its working directory and allowed paths. Read-only delegates need no branch.
Review git_diff, git_commit, then test and git_verify the exact commit. Integrate verified workers into the managed coordinator only; test the combined result again. Main merge/push requires human approval. Never stash/reset user changes automatically.

## 笔记维护

- 博客按目录分类。新文章放在对应的主题目录，相关概念可以在正文里用双链互引。无需另建首页、分类导航页或集中待办页。
- 论文笔记用论文标题或可辨认的简称命名。移动或改名时检查旧文件名、双链、相对路径和图片，保留有效的别名与标签。
- 整理空白笔记前先查看引用，保留有用途的选题占位。
- 摘录价格、分区和排名时保留来源，区分资料适用日期与核对日期。公开同步范围见根目录的 .gitignore，本地配置、凭据和私有附件留在本机。
