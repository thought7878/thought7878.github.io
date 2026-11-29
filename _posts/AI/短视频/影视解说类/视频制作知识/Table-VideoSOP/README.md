[抖音 · 一只桌子](https://v.douyin.com/7jbgafVeA4U/) · [YouTube · 一只桌子](https://www.youtube.com/@%E4%B8%80%E5%8F%AA%E6%A1%8C%E5%AD%90) · [小红书 · 一只桌桌桌子](https://xhslink.cn/o/2iZQ3Yc2j4E) · [bilibili · 一只桌子_table](https://b23.tv/7Y34qaP) · [X · 一只桌子](https://x.com/D_uoduo)

**简体中文** · [English](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/README.en.md)

# Table-Video SOP


## 第08期《多 Agent 协作入门》工程下载

|   |   |
|---|---|
|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/5d0d6b26f17d0096815f68d907cc3267_MD5.svg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/episode-08-project.svg)|这是第09期视频中提到的第08期制作工程，分享给大家参考实际项目的制作思路、工程组织和迭代过程。工程文件通过夸克网盘提供，本仓库保留下载入口。<br><br>**[下载第08期工程 · 夸克网盘](https://pan.quark.cn/s/be83db2ff9ae)** · **[观看第08期《多 Agent 协作入门》 · YouTube](https://www.youtube.com/watch?v=wYMfX2GiGUU)**<br><br>运行前请按自己的环境检查依赖和素材路径。黑蛋形象保留所有权利，第三方素材遵循各自许可。|

## 用 Skill 简化制作


`table-video` 将这套 SOP 封装成了 Skill，由 Agent 按阶段读取资料、组织制作和记录进度，减少你反复查文档、复制提示词的操作。已有的有效确认可以复用，关键方案和成片仍需要你审查。

**安装：** 打开任意 Agent，发送下面这句话：

```
帮我安装这个 Skill：https://github.com/duoduoler-ops/Table-VideoSOP/tree/main/skills/table-video
```

想手动装也行：下载本仓库，把 [skills/table-video](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/skills/table-video) 整个文件夹放进项目的 `.agents/skills/` 里。[安装位置说明](https://learn.chatgpt.com/docs/build-skills#where-to-save-skills)

**开始使用：** 提供文稿、已有配音和参考材料，在对话中发送：

```
用 table-video Skill 做这期视频。文稿：[路径]；配音：[路径／还没有]；参考：[路径或链接／没有]。
```

**简化后的流程：** 文稿与配音 → 参考和风格 → 分段、镜头与设计确认 → 制作首版 → 人工审片与返修 → 总装交付。你不用逐条操作下面的提示词，但仍要审查关键方案。制作环境按需检查；生图、生视频由你按提示手动生成并回传。

> **请预留人工审查和返修，不要期待一次就出好片。** 自己以 1 倍速完整观看，重点检查画面有没有讲清楚、运镜与速度是否舒服、部件变化是否表达了内容。保留首版，针对实际问题返修，再看完整结果。渲染成功、测试通过和抽帧检查都不能代替实际观看；Agent 没有看过的项目必须标明“未验证”。

不使用 Skill，也可以按下方 SOP 手动推进。

## 关于这套资料


**AI 视频制作的 SOP、规则、经验、模板与提示词。**

把确认好的文案和配音，逐步做成有画面增量、可分段协作、能继续修改的视频。这套资料来自我的实际制作与返工，适合科普、观点讲解、产品演示等以配音为基准的视频。

你负责内容、风格与采用决定；Agent 负责规划、任务准备、动画与后期、检查和记录。生图、生视频由你在选定工具中手动完成。

> **可选模块**：我的文案、配音与声音设计仍在持续学习和优化。文案检查、音效与配乐制作方法供参考，可以选用或替换；不影响主制作流程的使用。

## 三个关键做法


- **镜头剧本先写看点**（大段表确认后、出设计图前）：每段先写一句看点，每句配音安排一件有分量的事，并换一次构图或取景；总控写清镜头怎么走、高潮与读字停顿，并指定对标片的版本、区间和借鉴关系。你审一次再出图。设计图按变化类型覆盖起止构图、转换机制或交接过程，是过程中途的截图，不当关键帧，也不按每几秒一张或固定图数凑量。[关键状态覆盖](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/templates/%E9%95%9C%E5%A4%B4%E5%89%A7%E6%9C%AC.template.md#%E5%85%B3%E9%94%AE%E7%8A%B6%E6%80%81%E8%A6%86%E7%9B%96)
- **完整过程先于参数精修**：新类型或仍有高返工风险的段落，在设计阶段用带配音预演验证真正难点；同类且相关风险已解决时，引用已确认过程，在首版完整预览核实适配，不重复增加样片或审批。正式批量制作前由总控核对跨段衔接与当前设计确认范围；以实际片的主动作、观看推进与整段节奏判断，参数齐全和[动态自检](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/tools/README.md)不能代替审看。[预演与精修](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/04_%E9%AA%8C%E6%94%B6%E4%B8%8E%E8%BF%94%E4%BF%AE.md#%E5%AE%8C%E6%95%B4%E8%BF%87%E7%A8%8B%E9%A2%84%E6%BC%94%E4%B8%8E%E7%B2%BE%E4%BF%AE)
- **期末复盘**（整期交付后）：用你的原话记录返工，并区分规则没写、写了没执行、规则导向错误、判断失误；同时记下满意的画面作为以后的对标片，列出可以删减的规则。规则只改你选定的项。[模板](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/templates/%E5%A4%8D%E7%9B%98.template.md) · [提示词](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/prompts/09_%E5%A4%8D%E7%9B%98.md)

## 跟着做：从初始化到交付


先把完整资料包放入自己的系列目录，用能读写本地文件的 Agent 打开该目录。已有项目将资料包放入独立参考目录，先做接入映射，保留原有文件。**第一次对话作为总控**，负责整期规划、采用记录和总装；后续分段对话只负责各自任务。

下面的提示词只说这一步做什么，再给出你手上的材料和决定。**方括号换成你的内容，用不上就删掉。** 该读哪些文档、做哪些检查，`AGENTS.md` 会指给 Agent；缺什么信息，Agent 会问你。**每次只发当前这一步**，看过结果再发下一步。新对话都从系列根目录开始；如果 Agent 没有自动读规则，开头加一句“先读根目录 AGENTS.md”。

**步骤跳转：** [1 环境](https://github.com/duoduoler-ops/Table-VideoSOP#step-1) · [2 DESIGN](https://github.com/duoduoler-ops/Table-VideoSOP#step-2) · [3 稿件与配音](https://github.com/duoduoler-ops/Table-VideoSOP#step-3) · [4 大段表](https://github.com/duoduoler-ops/Table-VideoSOP#step-4) · [5 分段设计](https://github.com/duoduoler-ops/Table-VideoSOP#step-5) · [6 视觉确认与制作](https://github.com/duoduoler-ops/Table-VideoSOP#step-6) · [7 总装](https://github.com/duoduoler-ops/Table-VideoSOP#step-7) · [8 声音与交付](https://github.com/duoduoler-ops/Table-VideoSOP#step-8) · [9 封面与发布](https://github.com/duoduoler-ops/Table-VideoSOP#step-9)

---

### 1. 初始化项目，检查工具是否可用


**用途：** 建立本期资料入口，确认工具、版本和缺失项。默认路线是 Remotion＋FFmpeg，想用别的就在提示词里写上。

```
初始化项目：[新建系列／接入已有项目]。系列名：[名称]；这期讲：[主题]；已有材料：[路径]。
```

**检查结果：** 本期目录能找到，工具可用性有实际证据。需要安装时，确认具体方案后再让 Agent 执行并验证预览、渲染与解码。

[环境说明](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/07_%E5%B7%A5%E5%85%B7%E4%B8%8E%E7%8E%AF%E5%A2%83.md)

---

### 2. 确认静态与动态风格，建立 DESIGN.md


**用途：** 把“喜欢什么样子、怎样运动”变成可执行规范。已有确认过且适用的 `DESIGN.md` 可以复用；缺项只补测对应部分。

|设计与影像参考|
|:--|
|可以从这些网站寻找**配色、字体、构图与运动节奏**参考，选好后把作品链接或截图交给 Agent，并说明想借鉴的部分。  <br>  <br>[Behance](https://www.behance.net/) · [Vimeo](https://vimeo.com/) · [Dribbble](https://dribbble.com/) · [站酷 ZCOOL](https://www.zcool.com.cn/) · [Pinterest](https://www.pinterest.com/) · [花瓣网](https://huaban.com/)|

**① 静态候选：先确认外观**

```
建立 DESIGN.md，先出几版静态风格候选。参考：[图片路径或链接，各借鉴什么]。
```

**② 动态测试：确认运动方式**

```
静态用 [候选编号]，接着测动态。运动偏好：[克制／活泼／参考链接]。
```

**③ 两项确认后，生成规范**

```
动态用 [样本编号]，整理成 DESIGN.md。
```

**检查结果：** `DESIGN.md` 能定位采用样本，参数可执行；静态确认没有代替动态确认。

[详细模板](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/templates/DESIGN.template.md) · [填写示例](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/examples/03_DESIGN%E5%A1%AB%E5%86%99%E7%A4%BA%E4%BE%8B.md)

---

### 3. 准备确认稿件与配音


**用途：** 确定“讲什么”和制作所用的真实时基。把稿件放入本期 `01_稿件/`，配音放入 `02_配音/`。

**文案检查（可选）**：需要建议时发送；已有确认稿可跳过。

```
帮我检查这份文案：[稿件路径]。
```

**采纳建议时发送：**“采纳 `[编号]`，其他不改，另存一版给我看。”

**确认稿件与配音：** 自己确认定稿并准备配音后，在总控发送：

```
定稿：[路径]；配音：[路径]。核对后记进本期说明。
```

**检查结果：** 采用文件与内容范围明确，配音和稿件相符；“有音频文件”不等于时基已核对。

[审稿方法](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/05_%E6%96%87%E6%A1%88%E6%A3%80%E6%9F%A5_%E5%8F%AF%E9%80%89.md)

---

### 4. 出制作大段表，确认划段与路线


**用途：** 先确定每段新增什么画面信息、用什么做、哪里容易返工。有特别要求就接着写在后面。

```
出这期的制作大段表。
```

**确认大段方案：** 看过表与审查项后，在总控发送：

```
大段表确认。生视频用在 [段落／不用]，[并行／串行]做。
```

**检查结果：** 每段有负责人、输入、设计交付和依赖；并行开工指令已填完，可直接复制；镜头剧本已交你审。

[两段规划示例](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/examples/01_%E4%B8%A4%E6%AE%B5%E6%BC%94%E7%A4%BA.md)

---

### 5. 开新对话，完成分段设计与素材准备


**用途：** 各段独立设计，保留统一风格与总控记录。

从**同一个系列根目录**开新对话，逐段复制 `分段开工指令.md` 里的完整指令。每个对话只做一个分段；串行则在当前任务逐段推进。按任务书和你审过的镜头剧本交真实干净设计图和独立运动标注，写入指定接入说明；总控文件由总控维护。

设计图须覆盖已确认变化的关键状态：变形要能看懂转换机制，交接要看清前后关系；相邻过程可以共享状态，过程态不等于必须停顿或切镜。按[关键状态覆盖](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/templates/%E9%95%9C%E5%A4%B4%E5%89%A7%E6%9C%AC.template.md#%E5%85%B3%E9%94%AE%E7%8A%B6%E6%80%81%E8%A6%86%E7%9B%96)与[完整过程参考](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E9%95%9C%E5%A4%B4%E6%8E%A8%E8%BF%9B%E4%B8%8E%E8%BD%AC%E5%9C%BA.md#%E5%AE%8C%E6%95%B4%E8%BF%87%E7%A8%8B%E5%8F%82%E8%80%83)执行。程序化动画的新风险预演并入原有样片环节，可简化次要装饰，但主对象、取景、文字大小和阅读时间须真实；不替代关键设计状态的确认或本批授权。

#### 生图与生视频


为每张参考图**分配职责**，锁定角色与画风，写清场景、动作、镜头和声音要求。你**手动生成并选片**，Agent 收片检查，再按实际画面校准动作与音效。

|示例 1|示例 2|
|:-:|:-:|
|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/9711d2e0eb8b67e93240b41f1138e300_MD5.jpg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/screenshots/generated-office.jpg)|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/3fb52e8ad80ff187a286c70579803a49_MD5.jpg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/screenshots/generated-collaboration.jpg)|

[生成经验](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E6%89%8B%E5%8A%A8%E7%94%9F%E5%9B%BE%E7%94%9F%E8%A7%86%E9%A2%91.md) · [提示词准备与收片](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/prompts/06_%E7%94%9F%E5%9B%BE%E7%94%9F%E8%A7%86%E9%A2%91.md)

**需要生图／生视频的段落**，在对应分段对话发：

```
这段要[生图／生视频]，工具用 [名称]，帮我准备提示词。
```

**收片检查：** 自己生成后，将文件交回同一分段对话：

```
生成好了：[文件路径]。看看能不能用。
```

**检查结果：** 设计图既能看到实际外观，也能解释关键变化；运动标注能说明注意力如何转移、何时变化和停稳。MG 与录屏路线同样按任务书交设计与检查依据，无需为了走流程去生视频。

[生成提示词示例](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/examples/02_%E7%94%9F%E5%9B%BE%E7%94%9F%E8%A7%86%E9%A2%91%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%A4%BA%E4%BE%8B.md) · [录屏经验](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E5%BD%95%E5%B1%8F%E5%89%AA%E8%BE%91.md)

---

### 6. 核对跨段衔接，分批开始制作


**用途：** 在正式制作前统一检查各段风格、信息表达与衔接。

#### MG 动画与运镜


结合**配音、场景和情绪**先写看点：观众会记住的那一下，再选择对象动作与镜头方式。**对比、传递、循环交接和空间揭示**都应给出具体方案；读字窗口保持稳定。运动从[运动默认件](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/motion/production-core/README.md#%E8%BF%90%E5%8A%A8%E9%BB%98%E8%AE%A4%E4%BB%B6)起步，运动标注写清触发、落点、接触、状态变化及停稳。

**每个语义组一件有分量的事，并换一次构图或取景**，共同安排动作、观察路径和注意力接力；画面可为读字或用户确认的证据展示停住。光标或线尾还在动，不等于主画面在推进。纯 MG 讲解直接放在画布上，窗口框只装界面、截图、录屏和生成视频；镜头运动作用于整个画面，框与内容一起推拉移动。

**先给主变化、阅读和交接分配时间，再安排入场与装饰。** 看着太快、太突然时，先按识别难度与表达任务查过程和时间组织，再调曲线；时间不足先删重复入场和等待，不压缩核心变化或重排已确认人声。阅读从文字完整、清晰、无遮挡且达到可读大小时计；比较对象须有共同可辨的窗口，无关运动让位。详见[给运动和画面留足时间](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E8%A7%86%E8%A7%89%E5%8F%99%E4%BA%8B%E4%B8%8E%E8%BF%9E%E7%BB%ADMG.md#%E7%BB%99%E8%BF%90%E5%8A%A8%E5%92%8C%E7%94%BB%E9%9D%A2%E7%95%99%E8%B6%B3%E6%97%B6%E9%97%B4)。

|局部聚焦：看清当前问题|拉远总览：揭示完整关系|
|:-:|:-:|
|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/7be764e40e0e1eb6e14443879cb317e8_MD5.jpg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/screenshots/mg-detail.jpg)|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/073c4272fdc5be3ad82fd6845d49ea76_MD5.jpg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/screenshots/mg-overview.jpg)|

|对象传递：任务跨越边界|视角推进：进入工作区|
|:-:|:-:|
|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/7eba5554b178e01c66f600bcbbb4cf05_MD5.jpg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/screenshots/mg-handoff.jpg)|[![[_posts/AI/短视频/影视解说类/视频制作知识/Table-VideoSOP/media/72b46ff21aa1d682a0641b08ca6acd1b_MD5.jpg]]](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/screenshots/mg-worktree.jpg)|

[视觉叙事与连续 MG](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E8%A7%86%E8%A7%89%E5%8F%99%E4%BA%8B%E4%B8%8E%E8%BF%9E%E7%BB%ADMG.md) · [镜头推进与转场](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E9%95%9C%E5%A4%B4%E6%8E%A8%E8%BF%9B%E4%B8%8E%E8%BD%AC%E5%9C%BA.md) · [动作与声音标记](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/templates/%E5%8A%A8%E4%BD%9C%E4%B8%8E%E5%A3%B0%E9%9F%B3%E6%A0%87%E8%AE%B0.template.md)

_本页截图来自我第 4 期视频，用于展示视觉表达；它们不是本分享包的独立复现结果，静态截帧也不能展示完整运动效果。[截图来源](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/assets/README.md)_

**① 回到总控，核对跨段衔接**

```
各段设计都交了，核对跨段衔接。
```

**② 确认视觉后，开放制作阶段**

选定关键状态后在总控发送：“确认设计 `[版本]`，第一批做 `[段落]`。”第一批看过、改好，再放后面的段落。

**③ 回到各分段对话，继续制作**

```
本段设计已确认，开始制作。
```

**检查结果：** 各段交付可定位、可继续修改；候选与已采用版本分清。重渲染由总控协调。

[分段任务与边界](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/03_%E7%9B%AE%E5%BD%95%E4%B8%8E%E5%B9%B6%E8%A1%8C%E5%8D%8F%E4%BD%9C.md)

---

### 7. 总装并确认全片画面


**用途：** 把选定分段接入同一正式工程，检查跨段连续性。

```
用这些分段总装：[段落和版本]。出全片审片版给我看。
```

**确认锁画：** 实际看完并接受画面后发送：“确认 `[审片版本]` 锁画，进入声音和字幕。”锁画就是确认当前画面版本；后续改画面要同步复查受影响的声音与字幕。[验收与返修](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/04_%E9%AA%8C%E6%94%B6%E4%B8%8E%E8%BF%94%E4%BF%AE.md)

---

### 8. 处理声音与字幕，验收并交付


**音效与配乐（可选）**：选用时发送下面提示词；不选则直接进入最终合成。声音方案可以提前规划，正式对点以实际采用画面为准。

```
帮我做声音：[音效／配乐／两者]。
```

**字幕与最终验收：** 声音取舍确定后，在总控发送：

```
声音用 [版本／只用配音]。做字幕、最终合成和验收。
```

**检查结果：** 能找到成片和可复现源文件；检查过什么、没检查什么写清楚。跳过可选声音制作，仍要检查实际采用的配音、原声和字幕。

[声音方法](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/06_%E9%9F%B3%E6%95%88%E4%B8%8E%E9%85%8D%E4%B9%90_%E5%8F%AF%E9%80%89.md)

---

### 9. 准备封面与发布材料


**用途：** 让标题、封面和简介准确对应成片。需要发布时再做。

```
准备封面和发布材料，发 [平台]。
```

**确认封面方向后发送：**

```
封面用 [方案]，准备生图提示词。
```

**检查结果：** 发布材料齐全且与成片相符；实际上传由你操作，或明确指定平台、材料与权限后再交给 Agent。

[封面与发布检查](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/experience/%E5%AD%97%E5%B9%95%E4%B8%8E%E5%B0%81%E9%9D%A2.md)

完成后复盘（可选）

```
这期交付了，帮我复盘。
```

---

## 分工与使用范围


`AGENTS.md` 负责任务路由，SOP 负责制作顺序，`DESIGN.md` 负责外观和运动，制作大段表记录本期采用版本与进度，QA 表记录实际检查结论。并行任务只写自己的专属目录，总控负责中央状态与总装。

资料包包含正文、模板、提示词、文字示例、[可运行的完整 MG 过程摘编](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/examples/05_%E5%AE%8C%E6%95%B4%E8%BF%87%E7%A8%8B%E6%BA%90%E7%A0%81.md)及 README 展示图片；Git 仓库本身不包含完整私人制作工程、原片媒体、运行依赖、生成服务或角色素材包。第08期工程通过独立网盘分享，见上方[工程下载](https://github.com/duoduoler-ops/Table-VideoSOP#episode-08-project)。默认介绍 Remotion 与 FFmpeg 路线，也可以在保持相同输入、确认和验收要求的前提下使用其他工具。安装、登录、额外费用与发布需按任务范围取得授权。

模板与提示词中的方括号需要填写；正式分段指令由总控补齐实际路径。无需我的私人知识库、账号或旧项目，使用者也不应将自己的成片、账户资料和私人文件提交到这个资料仓库。

## 维护公开正文与 Skill


公开正文为方法来源；Skill 保留自身的 state、QA 和手动生成边界。维护者在独立开发封装工作区使用唯一入口 `tools/package-skill.mjs`，必要适配在该入口维护；本公开仓库分发生成后的 Skill，不另维护一套打包规则。

先提交公开源文件，再用开发入口的 `--sync-source <source-repository> --source-commit <source-commit>` 同步、`--refresh-hashes` 更新清单，并通过 `tools/validate-package.mjs` 及相关测试。校验后的 Skill 作为第二个提交，`source-map.json` 指向前面的源提交；权威、项目镜像和公开 Skill 使用同一结果，不两边手改。

清单的 `sourceSha256` 记录实际源字节，`sha256` 记录包文件；`hashBasis` 声明包内 UTF-8 文本统一 LF 后计算 SHA-256，二进制仍按原始字节，历史来源保留。公开脚本与 Skill 的测试分别在 `scripts/tests/` 和 `skills/table-video/scripts/tests/`；测试产物用 `TABLE_VIDEO_TEST_OUTPUT` 指向本地验证目录，不提交用户素材或运行产物。同步不安装宿主副本，也不自动发布。

本次升级：设计先写看点，每句配音安排一件有分量的事并换一次构图；画面可为读字或用户确认的证据展示停住；新 MG 用运动默认件起步（`assets/motion/production-core/motion-kit.cjs`）；运动检查第 1 项改为“几乎不动”加“构图多久没变”（`scripts/stillness.mjs`），声明固定的镜头逐帧核对漂移；镜头剧本先写看点，并恢复“镜头怎么走”栏。运动检查第 1 项另查“一帧换场”：同一章里连着讲的内容做成一个连续场景，不硬切、不清场重来；只有章与章之间或用户确认的断点用 `--cut` 登记为切点。2026-11 又补了几条流程上的做法：并行启动前先写明各段共用的东西；镜头剧本文首放一张全片空间镜头表；还没被采用的草稿版只交预览、检查结果和三行说明；返修要求写成返修单，数字只照抄规则或检查输出；字和图只等比缩放；复盘先问能不能删、能不能做成工具，再给出定好的结论。本次补充了五项做法：商单开工先确认要求，写剧本时核对原片，分段交审用六项检查小表，返修用同帧候选选定方向，同类元素连续出现时只给首个或重点配声。公开正文、脚本与 Skill 同步更新。

## 验证与许可状态


本资料来自实际制作与返工，主要在 Windows 上开发和检查。

2026-11-09 用两道固定测试题检验了这次的改法：一段 Skill 里没有写过的单对象动画，一段纯 MG 讲解（这段的做法在 Skill 的例子里写过）。每道题由一个全新的执行者（Claude）从头做一次，我按 1 倍速看过，两段都达到了我满意的质量。

Codex CLI 已识别项目 Skill；全新电脑的完整安装与制作流程、桌面热加载仍未验证。请按自己的内容实际制作、审查和返修。

许可：

- `skills/table-video/`：正文与代码分别遵循包内的 [CC BY 4.0／MIT 许可说明](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/skills/table-video/LICENSES/ATTRIBUTION.md)。
- 正文、模板、提示词与文字示例：[CC BY 4.0](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/LICENSE)。可以复制、修改和商用，需要署名、附许可链接并说明是否改动，例如：“基于一只桌子的 [Table-Video SOP](https://github.com/duoduoler-ops/Table-VideoSOP)，CC BY 4.0，有改动”。
- `tools/`、`scripts/` 的脚本及 `assets/motion/` 的程序、运行与回归数据：[MIT](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/LICENSE-CODE)。过程说明按正文许可。
- `assets/` 下的封面与截图（含黑蛋形象）：保留所有权利，不在上述许可范围内，未经许可请勿复制或改作他用。
- 第三方内容仍按各自许可处理，见[来源与许可](https://github.com/duoduoler-ops/Table-VideoSOP/blob/main/docs/08_%E6%9D%A5%E6%BA%90%E4%B8%8E%E8%AE%B8%E5%8F%AF.md)。