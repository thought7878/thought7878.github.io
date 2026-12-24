

A standardized way to give AI agents new capabilities and expertise.
一种为人工智能智能体**赋予新能力和专业知识**的标准化方式。

## 什么是智能体技能？
What are Agent Skills?

Agent Skills are a lightweight, open format for extending AI agent capabilities with specialized knowledge and workflows.
智能体***技能***是一种轻量级、开放的格式，用于**为AI智能体扩展专业知识和工作流**。

At its core, a skill is a folder containing a `SKILL.md` file. This file includes metadata (`name` and `description`, at minimum) and instructions that tell an agent how to perform a specific task. Skills can also bundle scripts, reference materials, templates, and other resources.
从本质上讲，***一个技能***就是*一个包含`SKILL.md`文件的文件夹*。该文件至少包含**元数据**（`name`和`description`）以及**指导智能体执行特定任务的说明**。技能还可以**整合脚本、参考资料、模板和其他资源**。

```
my-skill/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
├── assets/           # Optional: templates, resources
└── ...               # Any additional files or directories

my-skill/
├── SKILL.md          # 必需：元数据 + 说明文档
├── scripts/          # 可选：可执行代码
├── references/       # 可选：参考文档
├── assets/           # 可选：模板、资源文件
└── ...               # 其他任意文件或目录
```

## 为什么需要智能体技能？
Why Agent Skills? 

Agents are increasingly capable, but often don’t have the context they need to do real work reliably. Skills solve this by packaging procedural knowledge and company-, team-, and user-specific context into portable, version-controlled folders that agents load on demand. This gives agents:
智能体的能力在不断提升，但往往***缺乏可靠完成实际工作所需的上下文信息***。`技能`通过将**流程性知识**以及公司、团队和用户**特定的上下文信息**，**封装到**智能体**按需加载的可移植、版本控制的文件夹中**，*解决了这一问题*。*这为智能体带来了：*
- **Domain expertise**: Capture specialized knowledge — from legal review processes to data analysis pipelines to presentation formatting — as reusable instructions and resources.
  **领域专业知识**：*将专业知识*——从法律审核流程到数据分析流程，再到演示文稿格式——*转化为可重复使用的指导说明和资源*。
- **Repeatable workflows**: Turn multi-step tasks into consistent, auditable procedures.
  **可重复的工作流**：*将多步骤任务转化为一致且可审计的流程*。
- **Cross-product reuse**: Build a skill once and use it across any skills-compatible agent.
  **跨产品复用**：一次构建一项技能，即可在任何兼容技能的智能体上使用。

## 智能体技能如何运作？
How do Agent Skills work? 

Agents load skills through **progressive disclosure**, in three stages:
智能体通过**渐进式披露**的方式加载技能，分为三个阶段：

1. **Discovery**: At startup, agents load only the name and description of each available skill, just enough to know when it might be relevant.
   **发现机制**：启动时，智能体仅加载每个可用技能的名称和描述，信息量仅足以判断该技能何时可能相关。
2. **Activation**: When a task matches a skill’s description, the agent reads the full `SKILL.md` instructions into context.
   **激活**：当任务与技能描述匹配时，智能体会将完整的`SKILL.md`说明读取到上下文中。
3. **Execution**: The agent follows the instructions, optionally executing bundled code or loading referenced files as needed.
   **执行**：智能体遵循指令，可根据需要选择性执行捆绑代码或加载引用的文件。

Full instructions load only when a task calls for them, so agents can keep many skills on hand with only a small context footprint.
只有在任务需要时才加载完整指令，因此智能体可以在仅占用少量上下文空间的情况下掌握多项技能。

## 我可以在哪些场景使用智能体技能？
Where can I use Agent Skills? 

Agent Skills are supported by a large number of AI tools and agentic clients — see the [Client Showcase](https://agentskills.io/clients) to explore some of them!
智能体技能由大量 AI 工具和智能体客户端提供支持——查看[客户端展示](https://agentskills.io/clients)来探索其中一部分！

## 开放开发
Open development 

The Agent Skills format was originally developed by [Anthropic](https://www.anthropic.com/), released as an open standard, and has been adopted by a growing number of agent products. The standard is open to contributions from the broader ecosystem.
智能体技能格式最初由[Anthropic](https://www.anthropic.com/)开发，作为开放标准发布，并已被越来越多的智能体产品采用。该标准向更广泛的生态系统开放贡献渠道。
