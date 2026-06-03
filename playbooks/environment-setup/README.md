# environment-setup（公共环节）

这是一个**公共环境自查 SOP**，被其他 playbook 在"环节 1：环境配置"中引用，通常你不需要单独使用它。

它统一约定了任务开始前的环境检查：
- 分支是否已切到 `tasks/<task_name>`
- 传统软件环境（uv / go / node 等）
- agent 环境（skill / subagent / mcp）

具体某类任务还需要哪些环境，由各 SOP 自己在引用本环节时补充差异项。
