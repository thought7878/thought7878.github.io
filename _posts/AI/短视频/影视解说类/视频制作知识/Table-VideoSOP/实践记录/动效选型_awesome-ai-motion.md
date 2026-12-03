# 动效选型说明 v2 · awesome-ai-motion →《数剧》第01期

  

> 产出：2026-12-03　｜　阶段：S03　｜　性质：**候选参考，非采用**

> 依据：`DESIGN.md`（design-v6，已采用）＋ `01_稿件/原稿.md`（script-v1）＋ `02_配音/字词时间戳.json`

> 上游：<https://gongnyang.github.io/awesome-ai-motion>（MIT；GSAP 与字体许可见其 ATTRIBUTIONS.md）

> 本文件替代 `参考说明_动效选型_awesome-ai-motion.md`（2026-12-02）中与 DESIGN v6 冲突的结论，旧版保留不删。

  

---

  

## 一、这份文档解决什么

  

上游共 **637 个效果（仅 128 个有成片，其余只有参数表）**。逐个看完没有意义，本片只回答三个问题：

  

1. **DESIGN 已经定死的动作**，上游有没有更准的参数可以对照？（第三节，8 条）

2. **DESIGN 还没设计、但原稿和配音需要的段落**——开场 5s、结尾 8.85s、黑底剧名卡接详情页——上游能补什么？（第四节，4 段）

3. **看着合适、实际不能用**的是哪些，为什么？（第七节，分三类）

  

结论：**真正能落到画面上的 9 个**（091／095／059／105／632／407／079／316，以及 006 的有限用法）；

**8 个只作已定案动作的参数对照**；**33 个明确不用**（含 4 类效果族）；**4 项待你拍板**。

  

**怎么用**：只取语义、参数区间与时序；代码不移植（上游是 GSAP/CSS，本片是 Remotion）。曲线一律走

`assets/motion/production-core/motion-kit.cjs` 的 `ease.*`，上游曲线只作"快慢比例"参考。

每条结论都标了 `直接用 / 改造用 / 待定 / 否决`，标 `待定` 的不要动手。

  

---

  

## 二、先看原稿：内容对动画提了什么要求

  

原稿是"10 部剧＋统一五层"的结构，动画需求只有 9 类，且时长被配音钉死：

  

| 内容单元 | 原稿原文 | 词点（秒） | 观众要做的动作 | 动画职责 | 时长预算 |

|---|---|---|---|---|---|

| 口径句 | 十部 90 分以上的短剧 | 0.00 十部 / 0.40 90 / 1.12 短剧 | 知道范围 | 主句立住 | 1.6s |

| 排序句 | 从低分盘起 | 2.08–2.96 | 知道顺序 | 不加动作 | 0.9s |

| 二选一 | 谁值得熬夜，谁适合下饭 | 3.04 熬夜 / 4.00 下饭 | 记住两个钩子 | 两次点词 | 各 0.9s |

| 剧名＋季数 | 《朕有全明星阵容 第四季》 | 各段起点 | 认出是哪部 | 整行上移／裁切揭示 | 0.45–0.55s |

| 三胶囊 | 漫剧／朝堂权谋·征战·大男主／240 集 | 集数 d01 12.42 | 快速扫描 | 错峰落位 | ≤1.2s |

| 看点 | 2–3 条，带前导词 | d01 13.70 起 | 逐条读 | 逐条落位／高亮 | 每条 5–11s |

| 人群 | 2–3 行 | d01 28.87 起 | 对号入座 | 逐行高亮 | 每行 4.6–7s |

| 评分 | 综合评分，91 | d01 44.59 → 45.39「91」 | 收束 | 计数 | 0.8s＋保持 1.2s |

| 结尾 | 5 句，8.85s | 409.08–417.93 | 互动＋记住品牌 | 逐句收 | 逐句 0.8–2.4s |

  

### 四条内容事实约束（后面每条选型都要过这四关）

  

1. **91–93 只差 2 分，且 91 有 5 部、92 有 4 部、93 有 1 部** → 名次不唯一。任何"序号／名次／排行榜"动画都不成立。

2. **原稿没说类型分布，也没说哪部"熬夜"哪部"下饭"** → 动画不能替它统计，也不能给每部贴判断标签。

3. **集数 60–408，相差 6.8 倍** → 只能表达"量级"，不能表达"精度"；且 DESIGN 明写"集数不计数"。

4. **每部 36.4–43.4s，看点单句 5–11s** → 动画必须让位给读字，不能靠加动作填时间。

  

---

  

## 三、DESIGN v6 已定案的动作：上游只作参数对照

  

| 动作 | DESIGN v6 已定 | 上游最接近 | 上游正本参数 | 差在哪 | 用法 |

|---|---|---|---|---|---|

| 剧名整行上移 | `ease.travel`，40px，0.45–0.55s | [Nº 009 Motion Hierarchy](https://gongnyang.github.io/awesome-ai-motion/site/effect/motion-hierarchy.html) | 标题 84px／起 0.30s／0.70s／上浮 32px；副标题起 1.05s／0.40s；细节 1.50s／0.22s | 上游是"标题→副题→细节"三级阶梯，本片只有一级 | 只借"先大后小、逐级延迟"的顺序，不借 0.70s／32px |

| 黑底卡剧名揭示 | 0.28s 裁切＋上移 10px | [Nº 059 Clip Reveal](https://gongnyang.github.io/awesome-ai-motion/site/effect/clip-reveal.html)（无成片） | inset 100%→0，0.35s（0.25–0.6），power3.out | 上游窗口＝整块元素，本片窗口＝黑底卡 | **改造用**：窗口方向照搬，时长压到 0.28s、位移 10px |

| 三胶囊错峰 | `ease.reveal`＋0.08s 错峰，总出现 ≤1.2s | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html) | 间隔 0.06s（0.04–0.10）、单件 0.55s（0.35–0.70）、位移 24px（16–40） | 区间完全吻合 | **直接用区间**；位移按竖屏取 20–28px |

| 逐条看点／人群 | 已选"全部在位＋念到哪条亮哪条" | [Nº 079 Focus Handoff](https://gongnyang.github.io/awesome-ai-motion/site/effect/focus-handoff.html) | 3–6 项、hold 400–1200ms、切换 100–250ms、非当前 0.35（0.25–0.5） | 本片 hold＝读字窗口 5–11s，比上游上限长 5 倍以上 | 只用"非当前 0.35＋切换 150ms"；hold 按 DESIGN 读字窗口登记，不抄 500ms |

| 前导词下划线 | 3–4px，`ease.process` | [Nº 094 Underline Draw](https://gongnyang.github.io/awesome-ai-motion/site/effect/underline-draw.html) | 1.35s（0.7–1.5）、线宽 6px（按 84px 标题）、pathLength 1、ease none | 线宽与时长都要缩 | **改造用**：0.5s、3–4px、线宽/字高≈1:8 照搬 |

| 评分计数 | 0→91，0.8s **线性**，数字落在词点 | [Nº 242 Count-up](https://gongnyang.github.io/awesome-ai-motion/site/effect/count-up.html) | 0.30s 出发、1.65s（1.0–2.0）、power2.out、单位 2.02s 最后出现 | 曲线不同：上游减速，本片线性；单位同现 | 只借"单位最后出现"；曲线用本片线性，不改 |

| 评分回弹 | 3%，0.12s 内回正 | [Nº 004 Spring & Overshoot](https://gongnyang.github.io/awesome-ai-motion/site/effect/spring-overshoot.html) | back 1.5 → 峰值 1.08，1.4s（0.8–1.6） | 上游过冲 8%、1.4s；本片 3%、0.12s | 只借"过冲→回正"的结构，幅度和时长都取本片值 |

| 读字前推近 | 1.00→1.035，0.5–0.6s | [Nº 221 Push-in](https://gongnyang.github.io/awesome-ai-motion/site/effect/push-in.html)／[Nº 218 Ken Burns](https://gongnyang.github.io/awesome-ai-motion/site/effect/ken-burns.html) | 221：1.6×／2.0s；218：1.12×／2.2s | **不是一个量级**：本片 0.035 倍／0.55s | **不服参数**：只取"单点、慢起慢停"，曲线用 `ease.push` |

  

> 更正：2026-12-02 版写"push-in 0.15–0.3s、scale 1.05–1.15"，与上游正本（1.3–1.7／1.4–2.1s）不符，本版按正本更正。

  

---

  

## 四、DESIGN 未覆盖、上游能补的四段

  

### 4.1 开场 0–5.0s（DESIGN 的拍级结构从剧名起，这一段没有设计）

  

| 词点 | 上游 | 正本参数 | 落到本片 | 结论 |

|---|---|---|---|---|

| 0.00–1.60「十部 90 分以上的短剧」 | [Nº 091 Mask Reveal](https://gongnyang.github.io/awesome-ai-motion/site/effect/mask-reveal.html) | 起始 110%（100–120）、1.05s（0.6–1.2）、行间隔 0.35s、起 0.30s、power3.out | 单行裁切揭示 0.30–1.20s；本片行高 71px（60×1.18），露出 10–14px 即可看到过程，不必 110% | **改造用** |

| 0.40「90」 | [Nº 242 Count-up](https://gongnyang.github.io/awesome-ai-motion/site/effect/count-up.html) | 1.0–2.0s、power2.out | 0→90，0.6s | **待定①**：全片"只有评分计数"，再开一处会稀释"念到才揭晓" |

| 2.08「从低分盘起」 | — | — | 不加动作：只有 0.9s，加任何动作都会与 3.04 的点词挤在一起 | 不选型 |

| 3.04「谁值得熬夜」／4.00「谁适合下饭」 | [Nº 095 Word Emphasis](https://gongnyang.github.io/awesome-ai-motion/site/effect/word-emphasis.html) | 1.06×（1.03–1.10）、周边 0.32（0.25–0.5）、0.65s、**0.65s 才开始（先给整句预读）** | 开场 4.88s 念完，没有 0.65s 预读窗；改为"词到即点"，每处 0.30–0.40s，先点亮"熬夜"、再换"下饭" | **改造用**（去掉预读，两次接力，同一时刻只亮一个） |

  

上游 [R10 Title Opener](https://gongnyang.github.io/awesome-ai-motion/site/recipe/title-opener.html)（mask-reveal → char-stagger → underline-draw，4s）与本段几乎同长，可当骨架，

但**副句用 char-stagger 逐字，中文会散**，必须改成整行或逐词。

  

### 4.2 黑底剧名卡 → 详情页的接续（DESIGN 自己标了"揭出方式待定"）

  

| 做法 | 上游 | 参数 | 判断 |

|---|---|---|---|

| 卡面窗口上移，剧名在窗口内继续走 | Nº 059 Clip Reveal | inset 100%→0，0.35s | **推荐**：卡就是裁剪窗口，语义最贴；时长按 DESIGN 压到 0.28s |

| 整行 110% 大幅升起 | Nº 091 Mask Reveal | 110%、1.05s | 幅度太大，会与"卡面只给方章＋剧名"的克制冲突 → 否决 |

  

接续方向只能是**同一位置、同一字号**：卡上的剧名和详情页 `h1` 若字号不同，裁切接续会露馅。

  

### 4.3 结尾 409.08–417.93s（8.85s，DESIGN 完全未设计）

  

| 词点 | 原稿 | 上游 | 参数 | 落法 | 结论 |

|---|---|---|---|---|---|

| 409.08 | 你在追哪部剧？ | — | — | 提出问句：现有卡片整体降为 0.35，问句落位 | **改造用**（沿用 Focus Handoff 的降透明，不新增效果） |

| 410.31–412.55 | 评论区推荐给大家，我们一起追好剧 | [Nº 105 Quote Card Build](https://gongnyang.github.io/awesome-ai-motion/site/effect/quote-card-build.html)（无成片） | 引号 300ms → 行 500ms（行间 120ms）→ 署名 +250ms → 保持 4s | 没有引文也没有署名；只借"**最后一句最后出现**"的顺序 | **改造用** |

| 413.29／413.77／414.17 | 关注、点赞、收藏 | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html) | 间隔 0.06s | 实际词点间隔 0.40–0.48s，比上游慢 5 倍 | **不照抄错峰**：三枚按词点逐枚落位 |

| 415.31 | 这里是《数剧》，帮你选好剧 | [Nº 632 Lower Third Reveal](https://gongnyang.github.io/awesome-ai-motion/site/effect/lower-third-reveal.html) | 条 0.35s → 名 +0.10s → 隶属 +0.18s → 保持 3.5s；须在画面高度 10% 以上 | 位置可落在 280px 安全区之上，但它是"说话人／地点条"，本片没有人物；放底部会与字幕区争位 | **部分用**：不铺整条，只借"条→名→隶属"的先后，改到剧名区做落款 |

| 417.01 | 我们下期见！ | [Nº 090 Kinetic Beats](https://gongnyang.github.io/awesome-ai-motion/site/effect/kinetic-beats.html) | 0.5s／词（0.4–0.8）、1.4×→1、0.25s 停 | 全片只有剧名是大字 | **待定③** |

| 整段 | 情绪峰值 | [Nº 626 Caption Takeover](https://gongnyang.github.io/awesome-ai-motion/site/effect/caption-takeover.html) | 满屏 ≤1.5s、复归 250ms、**1 分钟最多 2 次** | 与 D1"禁背景大字"冲突 | **否决**（上限本身也说明它不适合每段用） |

  

### 4.4 长读字段里的动作分布（每部 36–43s）

  

| 需求 | 上游 | 参数 | 落法 |

|---|---|---|---|

| 别在读字中间堆动作 | [Nº 407 Segmented Explanation](https://gongnyang.github.io/awesome-ai-motion/site/effect/segmented-explanation.html)（无成片） | 动作块 2–4s＋休 0.8–1.5s，一块一个新概念 | 只借"一块一个新概念"；**休按 DESIGN 读字窗口 5–11s**，比上游长 5 倍，这正是本片与"教程片"的根本差别 |

| 看点 → 人群的分区切换 | [Nº 316 Spotlight](https://gongnyang.github.io/awesome-ai-motion/site/effect/spotlight.html) | 周边 0.25（0.15–0.4）、0.65s（0.3–0.8）、括号 0.45s／3px | 一部只用一次；括号改 3px 金线，不改色（全片单强调色） |

| 一屏内两个 section 抢焦点 | Nº 079 Focus Handoff | 非当前 0.35 | 已在 DESIGN；注意 0.35 是下限，再低就读不清 |

  

---

  

## 五、内容专属候选（按剧挑，只列有原稿依据的）

  

| 剧 | 原稿依据 | 候选 | 结论 |

|---|---|---|---|

| d04 魔神人生 | "水墨打斗…三千魔吼、八荒斩龙阵" | [Nº 472 Ink Bleed](https://gongnyang.github.io/awesome-ai-motion/site/effect/ink-bleed.html)：1200ms（800–1800）、blur 16→0、墨 #1a1a1f、纸 #f2ede2 | **待定④**：只允许一次，只作用于"水墨打斗"四字；落定后 blur 必须为 0 并停住；**不得**当背景，也**不得**换场（换场已是墨晕） |

| d05 觉醒伪神 | "五印硬撼七印，修为差两印" | [Nº 245 Unit Grid](https://gongnyang.github.io/awesome-ai-motion/site/effect/unit-grid.html)：10–100 格、0.32s／格 | **待定②**：5 格 vs 7 格是原稿明写的数字，语义成立；但 DESIGN 五层没有图形区，需先授权新版式 |

| d07 温夜潮湿 | "上司、闺蜜亲哥、对门邻居、未婚夫"四重身份 | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html)：4 枚标签叠入 | **待定②**：同需新版式；只用 0.08s 错峰，不做"叠成一张脸"这类具象 |

| d10 万妖图录传 | "斩白马尊者、越境斩金线老祖、覆灭青霄洞"三段递进 | Nº 079 Focus Handoff：3 项、切换 150ms | **待定②**：三段是看点正文里的并列分句，若单列成 3 行会改版面结构 |

| d01 朕有全明星阵容 | "排兵布阵、补给线" | [Nº 387 Path Beam](https://gongnyang.github.io/awesome-ai-motion/site/effect/path-beam.html)／[Nº 388 Path Convoy](https://gongnyang.github.io/awesome-ai-motion/site/effect/path-convoy.html) | **否决**：DESIGN `pathRole` 明写"不适用，不画路径" |

| d02 这个家我罩了 2 | "一体双魂…谁上线全靠猜" | [Nº 119 Word Slot Cycle](https://gongnyang.github.io/awesome-ai-motion/site/effect/word-slot-cycle.html)（无成片）：0.6s 停／0.25s 换 | **否决**：替剧情做"切换演示"＝二次创作；原稿明说"全靠猜"，画出来就没猜头了 |

| d08 大唐憨婿 | "陶罐…一声巨响" | [Nº 529 Particle Assemble](https://gongnyang.github.io/awesome-ai-motion/site/effect/particle-assemble.html)／[Nº 448 RGB Split](https://gongnyang.github.io/awesome-ai-motion/site/effect/glitch-rgb-split.html) | **否决**：禁粒子／故障；且本片无爆炸类表现需求 |

| d09 满院亲戚 | "十几口大妖"群像 | [Nº 243 Dot Regroup](https://gongnyang.github.io/awesome-ai-motion/site/effect/dot-regroup.html)：30 点、1.35s、seed 808 | **否决**：原稿没给数量分布，"十几口"也不能变成 30 个点 |

| 全部 | 集数 60–408 | Nº 245 Unit Grid／[Nº 241 Bar Grow](https://gongnyang.github.io/awesome-ai-motion/site/effect/bar-grow.html) | **不进单片**：DESIGN 明写"集数不计数"，五层也没有图形区；有总览页才谈 |

| 全部 | 评分 91/92/93 | Nº 241／[Nº 285 Progress Ring](https://gongnyang.github.io/awesome-ai-motion/site/effect/progress-ring.html)／[Nº 287 Rank Transition](https://gongnyang.github.io/awesome-ai-motion/site/effect/rank-transition.html) | **否决**：差 2 分，条形／环形／名次都读不出差别 |

  

---

  

## 六、参数重标尺（上游 1164×580 → 本片 1080×1920）

  

上游按 1164×580（16:9）舞台标定，参数单位是秒（与帧率无关），本片 30fps。

  

| 上游参数 | 上游值 | 本片建议 | 理由 |

|---|---|---|---|

| 大字字号 | 200px | 150–170px（仅"待定③"若授权才用） | 竖屏宽 1080，3 行 200px 会挤；本片剧名只有 60px |

| 标题行高 | 84px 基准 | 60px 剧名／34px 分区标题 | DESIGN 字号阶梯 |

| 正文基准 | 21px | 32px 看点／34px 人群 | DESIGN 正文 |

| 元素位移 | 24px（16–40） | 20–28px | 与版心 72–932 对齐 |

| 下划线粗 | 6px（84px 标题） | 3–4px（32px 正文） | 同比例 |

| 数字行高 | 72px | 52px 评分数字 | DESIGN 评分胶囊 |

| 遮罩半径 | 680px | ≥1101px | 竖屏半对角，否则边角露旧画面 |

| 边界位移 | 1164px | 1080px | 画幅宽 |

| 字符上升 | 64px | 48–56px（本片不做逐字） | 竖屏比例 |

  

---

  

## 七、否决清单

  

### 7.1 与 DESIGN v6 规则冲突（16 个）

  

| 效果 | 冲突点 |

|---|---|

| [Nº 030 Blur Reveal](https://gongnyang.github.io/awesome-ai-motion/site/effect/blur-reveal.html)／[Nº 038 Fade Slide](https://gongnyang.github.io/awesome-ai-motion/site/effect/fade-slide.html)／[Nº 120 Crossfade](https://gongnyang.github.io/awesome-ai-motion/site/effect/crossfade.html) | D1：纯透明度淡入淡出默认不允许；fade-slide 只有 24px 位移，属"只带十几像素的淡入" |

| [Nº 561 Deep Parallax](https://gongnyang.github.io/awesome-ai-motion/site/effect/deep-parallax.html)／[Nº 567 Layer Separation](https://gongnyang.github.io/awesome-ai-motion/site/effect/layer-separation.html)／[Nº 558 Card Flip Stack](https://gongnyang.github.io/awesome-ai-motion/site/effect/card-flip-stack.html)／[Nº 232 Giant Mask Reveal](https://gongnyang.github.io/awesome-ai-motion/site/effect/giant-mask-reveal.html)／[Nº 236 Perspective Tilt](https://gongnyang.github.io/awesome-ai-motion/site/effect/perspective-tilt.html) | 详情页是平面固定机位，不做纵深／穿行／透视 |

| [Nº 096 Kinetic Type Sweep](https://gongnyang.github.io/awesome-ai-motion/site/effect/kinetic-type-sweep.html)／Nº 529 Particle Assemble | 禁背景大字；鎏金宋体做粒子字形会糊 |

| [Nº 002 Anticipation](https://gongnyang.github.io/awesome-ai-motion/site/effect/anticipation.html) | 上游用 1.30 横向压缩做预备，本片禁挤压拉伸（`squashStretch.enabled=false`）；只取"反向 8–10px"的方向 |

| [Nº 565 Hard Shadow Pop](https://gongnyang.github.io/awesome-ai-motion/site/effect/hard-shadow-pop.html)／[Nº 575 Shadow Elevation](https://gongnyang.github.io/awesome-ai-motion/site/effect/shadow-elevation.html) | 卡片阴影已固定，再加"离地"会破坏平面层级 |

| [Nº 089 Highlight Sweep](https://gongnyang.github.io/awesome-ai-motion/site/effect/highlight-sweep.html) | 前导词已是内联胶囊，再铺荧光带＝双重强调且压字 |

| [Nº 092 Text Scramble](https://gongnyang.github.io/awesome-ai-motion/site/effect/text-scramble.html)／[Nº 093 Typewriter](https://gongnyang.github.io/awesome-ai-motion/site/effect/typewriter.html) | 开场只有 5s 且配音同时在说话，逐字符／乱码会与语音抢注意力；本片剧名是"认出哪部"而不是"解码"。（上游 Shorts 路由确实收了这两个，但那是给"标题即内容"的卡片视频，本片不适用） |

  

### 7.2 与内容事实冲突（5 组／10 个）

  

| 效果 | 为什么不成立 |

|---|---|

| [Nº 150 Chapter Interstitial](https://gongnyang.github.io/awesome-ai-motion/site/effect/chapter-interstitial.html) | 要求"编号字号＝标题 1.6 倍"，本片不写"第 N 名"（91 分并列 5 部） |

| Nº 287 Rank Transition／[Nº 250 Bar Chart Race](https://gongnyang.github.io/awesome-ai-motion/site/effect/bar-chart-race.html)／[Nº 255 Bump Chart](https://gongnyang.github.io/awesome-ai-motion/site/effect/bump-rank-reveal.html)／Nº 285 Progress Ring | 91–93 差 2 分，排序／比例都读不出差别；且名次不唯一 |

| Nº 243 Dot Regroup／Nº 245 Unit Grid（用于类型或分数分布） | 原稿没给分布，动画替观众统计＝编数据 |

| [Nº 313 Countdown Ticker](https://gongnyang.github.io/awesome-ai-motion/site/effect/countdown-ticker.html) | 没有倒计时语义 |

| [Nº 109 Split Flap](https://gongnyang.github.io/awesome-ai-motion/site/effect/split-flap.html)／[Nº 289 Rolling Digits](https://gongnyang.github.io/awesome-ai-motion/site/effect/rolling-digits.html) | 只有评分是数字且已在 DESIGN 定案；集数"不计数"，滚轮会与评分混淆 |

  

### 7.3 已被用户否决（2026-12-02）

  

| 效果 | 依据 |

|---|---|

| Nº 150 章卡＋[Nº 121 Push](https://gongnyang.github.io/awesome-ai-motion/site/effect/push-transition.html)＋[Nº 122 Wipe](https://gongnyang.github.io/awesome-ai-motion/site/effect/wipe.html) 组成的"章间转场" | v5 被判"这版转场是垃圾"，随后"全都回退"；DESIGN v6 用墨晕换场（`06_审片与QA/证据/用户要求回退_20261202.md`） |

  

**结论：章间不选型。** 墨晕换场是已有实现，上游转场一个都不进。

  

### 7.4 旧版（2026-12-02）需更正的三处

  

| 旧结论 | 问题 |

|---|---|

| 集数用 Rolling Digits／Count-up | 与 DESIGN `linearUseCases`"集数不计数"直接冲突 |

| push-in 为 0.15–0.3s、scale 1.05–1.15 | 与上游正本（1.3–1.7／1.4–2.1s）不符 |

| 章卡＋push＋wipe 作"章间直接用" | 已被用户否决，DESIGN v6 改为墨晕换场 |

  

---

  

## 八、待你拍板（4 项）

  

| # | 事项 | 不定的后果 |

|---|---|---|

| ① | 开场"90"是否 count-up（0→90，0.6s） | 会与"评分念到才揭晓"抢同一个"计数"语法；不授权就只做遮罩揭示 |

| ② | 是否允许为 d05 五印/七印、d07 四重身份、d10 三段越级新增一块图形／标签区 | 这三点有原稿依据，但超出 DESIGN 五层版式；不授权则全部走文字 |

| ③ | 结尾是否允许一次大字（"我们下期见"） | 全片大字只有剧名；破例一次会改变"剧名才大"的纪律 |

| ④ | d04 是否允许一次 ink-bleed 点"水墨打斗"四字 | 水墨是本片世界观之外唯一有原稿依据的质感；但墨晕换场已占用"墨"的语义，可能撞车 |

  

---

  

## 九、来源与许可

  

- 上游 <https://gongnyang.github.io/awesome-ai-motion>，MIT；数据取自其 `index.json`（637 效果／11 配方），

页面编号形如 `Nº 091`，与本文引用一致。

- 上游 637 个中仅 128 个有成片；本文引用且无成片的（059／105／119／287／255／407）只能看参数，不能看效果。

- 本文只引用**效果名、编号、参数区间、时序与引用条件**（事实性参数），未复制其 HTML／GSAP 实现。

- 本片实现为原创，曲线取自本包 `assets/motion/production-core/motion-kit.cjs`；上游曲线仅作快慢比例参考。

- 本文未登记进 `state.json`（S03 参考物），如需作为正式 artifact 采用，另行登记摘要与审阅。