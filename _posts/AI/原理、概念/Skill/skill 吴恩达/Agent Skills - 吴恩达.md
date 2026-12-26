【【中英双语】吴恩达Agent Skills：用技能文件夹扩展Claude智能体｜2026中文重制】 https://www.bilibili.com/video/BV1CFuY69Efd/?share_source=copy_web&vd_source=9c1e19a73fa7bd23bb37aa8d7467d862

斯坦福大学教授吴恩达 联合 Anthropic 推出了官方Skill课程《Agent Skills with Anthropic》
主讲人是 Anthropic 技术培训负责人 Elie Schoppik，系统讲解如何用 Skills 让通用 AI 秒变领域专家。
课程地址： https://www.deeplearning.ai/short-courses/agent-skills-with-anthropic/


## 01 课程导论


## 02 为什么要用skill（上）


## 03 为什么要用skill（下）

## 04 Skills vs Tools、MCP与子智能体

`MCP`（Model Context Protocol、模型上下文协议）能**把agent、AI应用跟外部数据、外部系统连接起来**。这些数据可以来自**外部数据库，或云存储**（如Google Drive）。**模型需要不了解的外部数据，MCP就极其有用**。
`Skill` 可以利用来自MCP的底层工具和数据，来教会agent如何处理这些数据。

MCP 把我们需要的所有底层工具都带进来了；Skill 就是一套指令，用来把这些工具组合到一起，构建出特定的工作流程，这些工作流程是可重复的，并且能生成你想要的数据。
当我们考虑利用外部数据来计算指标、处理数据、研究数据时，所有这些底层工具都可以通过MCP从外部提供。

![[_posts/AI/原理、概念/Skill/skill 吴恩达/media/62da78891f4fccc2d2ed671ff8fcd28c_MD5.webp]]

