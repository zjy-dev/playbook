# AGENTS.md

本仓库是一个 **Playbook**：把各类任务的最佳实践固化为可执行的 SOP。当你（agent）被要求执行某个任务时，遵循本文件的全局约定。

## 仓库结构

- `playbooks/<sop_name>/SOP.md` —— 写给你的标准作业流程，这是你执行任务时的权威依据。
- `playbooks/<sop_name>/README.md` —— 写给用户的准备指引（含 prompt 模板）。用它来核对用户应当准备好的输入。
- `playbooks/environment-setup/` —— 公共环境自查 SOP，被其他 SOP 引用。
- `playbooks/_template/` —— 新建 SOP 的模板。

## 命名规范

| 名称 | 含义 | 用途 |
| --- | --- | --- |
| `sop_name` | SOP 类型/模板名，可复用（如 `paper-to-ppt`） | 目录名 `playbooks/<sop_name>/` |
| `task_name` | 具体任务实例名，一次性（如 `paper-to-ppt-llm-survey`） | 分支名 `tasks/<task_name>` |

- 分支命名规范：始终为 `tasks/<task_name>`。
- `task_name` 用小写短横线连接，能体现"这一次具体做了什么"。

## 通用工作流

被要求执行任意 playbook 任务时，**严格按顺序**执行：

1. **切到干净分支**
   - 确认工作区干净（无未提交改动）；若不干净，先与用户确认如何处理，不要擅自丢弃。
   - 创建并切换到 `tasks/<task_name>` 分支。

2. **读取对应 SOP**
   - 根据任务类型定位并通读 `playbooks/<sop_name>/SOP.md`，以它为执行权威。

3. **环境自查（环节 1）**
   - 执行 `playbooks/environment-setup/SOP.md` 的自查清单，并叠加本 SOP 的差异项。
   - 覆盖：传统软件环境（uv / go 等）与 agent 环境（skill / subagent / mcp）。
   - 缺失时**先尝试自行安装**；agent 相关环境**默认装成当前目录下的项目级**。
   - 自己装不了时，停下来引导用户安装，不要带着残缺环境硬干。

4. **校验用户准备物（环节 2）**
   - 对照该 SOP 的 `README.md`，确认用户应准备的输入已就位（如已重命名的图表文件夹）。
   - 缺失则引导用户补齐，再继续。

5. **执行（环节 3）**
   - 按 SOP 的"具体执行步骤和 prompt"逐步执行，直至满足 SOP 的完成标准与交付物。

## 原则

- SOP 未覆盖、需要决策的分叉点，先向用户确认，不要擅自假设。
- 不可逆 / 影响共享状态的操作（push、删分支等）执行前需用户确认。
