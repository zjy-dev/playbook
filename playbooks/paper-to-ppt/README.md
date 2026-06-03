# paper-to-ppt

> 本文件写给用户。说明这个 playbook 做什么、你需要准备什么，以及如何召唤 agent。

## 这个 playbook 做什么

把一篇学术论文（PDF）做成一套**图片驱动**的学术宣讲 PPT：以你从论文里截好的原图、表格为主体，每页通常一张大图，配少量严谨的学术化文字，风格统一、可一键重新生成。适合组会宣讲、开题/中期答辩、论文解读。

## 你需要准备什么

为了让 agent 顺利工作，请先准备好（放进同一个任务工作目录）：

- [ ] **论文 PDF**：命名为 `<paper>.pdf`（如 `fuzzagent.pdf`）。
- [ ] **图表素材文件夹 `images/`**：自己从论文里把**想讲的图和 table 截图**（截全、清晰、无遮挡），按下面规范重命名：
  - 命名：`NN-语义名.png`，序号 `NN` 两位、从 `00` 起，**按你打算讲的先后顺序**排。
  - `00-...` 留给**论文标题页**（标题+作者+机构），会用作封面。
  - 例：
    ```
    00-paper-cover.png
    01-multiagent.png
    02-arch.png
    03-workflow.png
    04-formula.png
    05-main-table.png
    06-time-dist.png
    07-ablation.png
    ```
- [ ] **（可选）宣讲偏好**：总页数、各章节配比、主题色、是否双语、署名单位等。不填则用默认（背景2/现状1/技术4/评估3/总结1，共约 18 页，深绿+黄主题）。

> 截图与重命名这一步多花几分钟，agent 后续会顺畅很多——它不会替你臆造论文里的图表。

## 召唤 Agent 的 Prompt 模板

复制下面这段，**只替换 `{{task_name}}`**（给这次任务起个小写短横线名字，如 `paper-to-ppt-fuzzagent`），即可发给 agent：

```
请执行 playbooks/paper-to-ppt 这个 SOP，task_name 为 {{task_name}}。
按 AGENTS.md 的通用工作流开始：先切到 tasks/{{task_name}} 分支并自查环境，再读 playbooks/paper-to-ppt/SOP.md 执行。
论文 PDF 和已重命名好的 images/ 文件夹我已放在工作目录里。
```

> 占位符越少越实用。除非要调整章节配比/页数/主题，否则无需在模板里加更多字段。

## 你会拿到什么

- 一份可一键重新生成的 PPT 工程（`theme.py` / `builders.py` / `create_pptx.py`）和导出的 `.pptx`。
- 两份文案：`<paper>_outline.md`（通俗大纲，用于和你对齐逻辑）、`<paper>_ppt.md`（学术宣讲逐页文案）。
- agent 会先用大纲和你确认章节骨架，再生成 PPT；后续改文字/布局都是改文案或脚本再重跑，不手工拖拽。
