# 动效选型参考 · awesome-ai-motion → 本期短剧榜单片

## 二、逐拍选型表

标注说明：**直接用** = 语义与本片版式兼容，参数照抄后按竖屏重标；
**改造用** = 效果本身可用，但入场过程要换成非透明度过程，或参数要按本片尺度重算；
**否决** = 见第五节。

### 2.1 开场（0–4.96s，1 句）

### 2.2 单部剧详情页（每部 34–40s，五层结构）

对应 DESIGN 的五层：评分胶囊 → 剧名+季数 → 三胶囊 → 核心看点 → 适合人群。

| 层         | 拍                | 上游效果                                                                                                                 | 参数要点                                                                        | 结论       |
| --------- | ---------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | -------- |
| —         | 剧名落位             | **本片自研**                                                                                                             | DESIGN 主动作＝剧名从画面中心上移到顶部第一行（`ease.travel`）。上游无对应效果                           | 自研       |
| 评分        | "综合评分，91"        | [Nº 242 Count-up](https://gongnyang.github.io/awesome-ai-motion/site/effect/count-up.html)                           | 0→91，1.0–2.0s 线性；**必须在配音念出后才起**（见 §四未确认项①）                                  | 直接用      |
| 评分（备选）    | 同上               | [Nº 285 Progress Ring](https://gongnyang.github.io/awesome-ai-motion/site/effect/progress-ring.html)                 | 1.0s、起点 -90°、比例与数字同步                                                        | 改造用（需换皮） |
| 季数        | "第四季"            | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html)                             | 间隔 0.04–0.10s、单件 0.35–0.70s、位移 16–40px；**纯淡入须换成遮罩/裁切**                      | 改造用      |
| 三胶囊       | 类型/题材/集数         | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html)                             | 3 件，总出现 ≤1.5s（上游明确限制）                                                       | 改造用      |
| 集数        | "一共240集"         | [Nº 289 Rolling Digits](https://gongnyang.github.io/awesome-ai-motion/site/effect/rolling-digits.html)               | 位间 60ms、数字高 72px；**三位数滚动，本片 60/154/240/408 适用**；上游 render=planned 无参考片      | 改造用      |
| 集数（备选）    | 同上               | [Nº 242 Count-up](https://gongnyang.github.io/awesome-ai-motion/site/effect/count-up.html)                           | 数字递增线性允许                                                                    | 直接用      |
| 看点标题      | "核心看点是："         | [Nº 095 Word Emphasis](https://gongnyang.github.io/awesome-ai-motion/site/effect/word-emphasis.html)                 | 引导词变强调色、正文起始句淡入                                                             | 直接用      |
| 看点逐条      | 2–3 条（每条 5–11s）  | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html)                             | 逐条落位，读顺序＝`ease.process`（DESIGN 已指定 process 读顺序）                             | 改造用      |
| 看点前导词     | "历史人物还原""战争戏"    | [Nº 094 Underline Draw](https://gongnyang.github.io/awesome-ai-motion/site/effect/underline-draw.html)               | pathLength 1→0、1.35s、线宽 6px（→竖屏正文 32px 基准取 3–4px）、`none` → 换 `ease.process` | 直接用      |
| 看点前导词（备选） | 同上               | [Nº 089 Highlight Sweep](https://gongnyang.github.io/awesome-ai-motion/site/effect/highlight-sweep.html)             | 荧光带高 66px、左右余 8px、1.35s                                                     | 否决（§五-⑤） |
| 人群逐条      | 2–3 条（每条 4.6–7s） | [Nº 006 Stagger](https://gongnyang.github.io/awesome-ai-motion/site/effect/stagger.html)                             | 同看点                                                                         | 改造用      |
| 人群逐条（加强）  | 同上               | [Nº 079 Focus Handoff](https://gongnyang.github.io/awesome-ai-motion/site/effect/focus-handoff.html)                 | hold 400–1200ms、切换 100–250ms、非当前 opacity 0.25–0.5；**与旁白逐条同步**               | 改造用      |
| 分区焦点切换    | 看点→人群            | [Nº 316 Spotlight](https://gongnyang.github.io/awesome-ai-motion/site/effect/spotlight.html)                         | 周边 0.15–0.4、切换 0.3–0.8s、括号 2–4px 绘制、结束后 ≥0.5s 读字                            | 改造用      |
| 读字节律      | 每拍之间             | [Nº 407 Segmented Explanation](https://gongnyang.github.io/awesome-ai-motion/site/effect/segmented-explanation.html) | 动作块 2–4s、休 0.8–1.5s、一块一个新概念                                                 | 改造用      |

**「逐条读」的两种做法，取一种，不要叠加**：
- **A 落位式**（Stagger）：条目按配音逐条出现，未出现的不占位。适合"念到才出"。
- **B 高亮式**（Focus Handoff）：条目全部预先在位，旁白念到哪条哪条亮、其余降到 0.35。
  适合"人已经在画面上、注意力跟着旁白走"。本片原稿每条看点 5–11s 且句内有停顿，B 更省画面、也更贴读字窗口。

### 2.3 章间转场与名次推进（10 段之间，间隔 0.85s）

| 需求     | 上游效果                                                                                                               | 参数要点                                                                               | 结论           |
| ------ | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- | ------------ |
| 名次章卡   | [Nº 150 Chapter Interstitial](https://gongnyang.github.io/awesome-ai-motion/site/effect/chapter-interstitial.html) | 进 250ms(y+24→0) / 保持 1200ms / 退 250ms；编号字号＝标题 1.6 倍；**上游明确要求「编号+标题同卡」**            | 直接用          |
| 章卡完整流程 | [R04 Chapter Card Transition](https://gongnyang.github.io/awesome-ai-motion/site/recipe/chapter-transition.html)   | wipe 0.9s → motion-hierarchy → iris-mask 1.35s，共 4s；**本片章间隔仅 0.85s，必须压到 1.2–1.5s** | 改造用          |
| 部段之间   | [Nº 121 Push](https://gongnyang.github.io/awesome-ai-motion/site/effect/push-transition.html)                      | 1.2s、位移＝幅宽 1 倍、`power2.inOut` → 换 `ease.camera`/`travel`                           | 直接用          |
| 换页（备选） | [Nº 122 Wipe](https://gongnyang.github.io/awesome-ai-motion/site/effect/wipe.html)                                 | 1.2s、边界 4px 随移动、`none`                                                             | 改造用（横→竖需改方向） |

**章卡是本片唯一"必须自己设计"的连接件**：
上游章卡是"步骤 1/2"教学语气，本片是"第 10 名 → 第 9 名"的榜单语气，
外观可沿用（编号大、标题小、1.0–1.5s 保持），但语气文案要重写。

### 2.4 结尾 CTA（409–417.9s，5 句）

| 句 | 上游效果 | 参数要点 | 结论 |
|---|---|---|---|
| "这里是《数剧》，帮你选好剧" | [Nº 105 Quote Card Build](https://gongnyang.github.io/awesome-ai-motion/site/effect/quote-card-build.html) | 引号 300ms → 行 500ms（行间 120ms）→ 来源延迟 250ms → 保持 3–6s；**「来源必须最后出现」** | 改造用 |
| 品牌落款条 | [Nº 632 Lower Third Reveal](https://gongnyang.github.io/awesome-ai-motion/site/effect/lower-third-reveal.html) | 背景条 0.35s scaleX、名字 +0.1s、隶属 +0.18s、保持 3–5s；**须在底部 10% 安全区之上** | 改造用 |
| "我们下期见！" | [Nº 090 Kinetic Beats](https://gongnyang.github.io/awesome-ai-motion/site/effect/kinetic-beats.html) | 词间隔 0.5s、起始 1.4×、稳定 0.25s | 改造用 |
| 情绪峰值 | [Nº 626 Caption Takeover](https://gongnyang.github.io/awesome-ai-motion/site/effect/caption-takeover.html) | 0ms 进、满屏保持 1.0s、250ms 复归；**上游硬限「1 分钟最多 2 次」** | 直接用 |

### 2.5 榜单层（若后续做总览页；当前 DESIGN 尚未设计该层）

| 需求                  | 上游效果                                                                                                   | 参数要点                                                    | 结论        |
| ------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- | --------- |
| 表格 → 图表             | [Nº 297 Table-to-chart](https://gongnyang.github.io/awesome-ai-motion/site/effect/table-to-chart.html) | 数值强调 300ms → 标记生成 500ms → 落位 0.7s；**上游明确「行序与图序不可同时乱翻」** | 改造用       |
| 类型分组（漫剧7/真人剧2/AI剧1） | [Nº 243 Dot Regroup](https://gongnyang.github.io/awesome-ai-motion/site/effect/dot-regroup.html)       | 30 点分 18/12 两组、1.35s、固定随机种子                             | 改造用       |
| 集数量级差（60 vs 408）    | [Nº 245 Unit Grid Fill](https://gongnyang.github.io/awesome-ai-motion/site/effect/unit-grid.html)      | 30 格填 18 格、每格 0.32s                                     | 改造用       |
| 集数条形                | [Nº 241 Bar Grow](https://gongnyang.github.io/awesome-ai-motion/site/effect/bar-grow.html)             | 1.05s、stagger 0.08s、10px/%                              | 改造用（只配集数） |
| 评分条                 | —                                                                                                      | —                                                       | 否决（§五-④）  |

---

## 三、参数重标尺（横屏 → 竖屏 1080×1920）

上游全部按 1164×580 舞台标定。本片换算后大致值：

| 上游参数 | 上游值 | 本片建议 | 理由 |
|---|---|---|---|
| 大字字号 | 200px（kinetic type sweep） | 150–170px | 竖屏宽 1080，3 行 200px 会挤 |
| 标题行高 | 84px 基准 | 60px（剧名）/ 34px（分区标题） | DESIGN 字号阶梯 |
| 正文基准 | 21px | 32px | DESIGN 正文 |
| 字符上升距离 | 64px | 48–56px | 竖屏比例 |
| 元素位移 | 24px | 20–28px | 与版心 72–932 对齐 |
| 荧光带高 | 66px | 26px | 32px 正文 |
| 下划线粗 | 6px | 3–4px | 同上 |
| 数字行高 | 72px | 52px（评分 52px/900） | DESIGN 评分胶囊 |
| 边界位移 | 1164px | 1080px | 画幅宽 |
| 遮罩半径 | 680px | ≥1100px（半对角 ≈1101px） | 竖屏对角更长，否则边角露旧画面 |

**帧率**：上游参数单位是秒，与帧率无关；本片 30fps，直接换算秒→帧（×30）。
上游 `24f@60fps` 一类标定是 motion-kit 自己的，别混用。

---

## 四、时序与门禁（自研部分的上游约束）

### 4.1 每部剧的拍级节律

以 d01（10 句、37.7s）为例，其余各部同构：

```
0.0  剧名《朕有全明星阵容 第四季》      1.9s   ← travel 上移 + 季数接力
0.0  类型/题材/集数                     5.3s   ← 三胶囊 stagger + 集数数字
5.3  "核心看点是："                      1.1s   ← word-emphasis 点引导词
5.6  看点 1                             7.8s   ← 逐条落位/高亮 + 读字窗口
13.4 看点 2                             5.5s
18.9 "适合人群是："                      1.1s   ← 分区焦点切换（spotlight）
20.0 人群 1/2/3                    4.8/4.8/2.9s ← focus-handoff 跟旁白
25.0 "综合评分，91"                      1.5s   ← count-up 线性，念到才起
```

**每拍内部三段**：入场过程 ≤0.6s → 静止读字窗口（按句长）→ 下一拍起势。
用 `chain(beats)` 排，相邻动作交接重叠，间隙 >0.5s 用余摆或下一动作预备补掉。

### 4.2 静止门禁

- 详情页每部 34–40s，若整页只做一次入场后静止，会**直接撞门禁**（构图 2 秒以上没变的时间超过两成即不过）。
- 读字窗口可豁免，但**起止必须在运动标注里登记**。逐条看点/人群的停顿段就是登记对象。
- 竖屏取样网格（270×480 / 18×32 / 136×240）**尚未标定**，本片门禁数值只能当诊断参照。

### 4.3 镜头

- 详情页固定机位。本片唯一允许的两处相机运动：读字前一次整体推近、切下一部时的接续位移。
- 上游 `push-in`（0.15–0.3s，scale 1.05–1.15）可作"读字前推近"的参数参考。

---

## 五、否决清单（附理由）

| 效果 | 否决理由 |
|---|---|
| ⑤ Nº 089 Highlight Sweep | 与 DESIGN 看点标签样式冲突：前导词已是内联圆角胶囊，再叠荧光横带＝双重强调且压字 |
| ④ 评分用 Bar Grow / Bar Chart Race / Bump / Rank Transition | 评分只有 91–93，差 2 分；条形或曲线长度无法区分，且误导性大于信息量。**条形只配集数（60→408）** |
| ② Nº 038 Fade Slide / 030 Blur Reveal / 120 Crossfade | 本包 D1：纯透明度淡入淡出默认不允许；fade-slide 只有 24px 位移，属"只带十几像素位移的淡入" |
| ③ Nº 561 Deep Parallax / 567 Layer Separation / 558 Card Flip Stack / 232 Giant Mask Reveal / 562 Depth Card Flyby / 564 Exploded Assembly | DESIGN 详情页＝平面版式、不做空间镜头；这些依赖纵深/穿行 |
| ⑥ Nº 529 Particle Assemble / 232 Giant Mask Reveal / 096 Kinetic Type Sweep | DESIGN 文案纪律明令「禁背景大字」；鎏金宋体做粒子字形会糊 |
| ⑦ Nº 092 Text Scramble / 093 Typewriter | 占掉首屏、延后理解；上游短视频路由自己列为 Hook 首屏应避免 |
| ⑧ Nº 250 Bar Chart Race | 无时间序列可表达 |
| ⑨ 上游 GSAP 代码直接移植 | 本片运行时是 Remotion；且要遵守 motion-kit 曲线与"过程可见"规则，只能取语义与参数 |

---

## 六、未确认项（需用户拍板）

| #   | 事项            | 说明                                                                                                               |
| --- | ------------- | ---------------------------------------------------------------------------------------------------------------- |
| ①   | **评分胶囊的揭晓时机** | DESIGN 静态候选把评分胶囊放左上角常驻，但配音"综合评分，91"在每部**最后**才念。是 A）常驻并从第 10 名开始就显示 91（等于提前泄底），还是 B）前 9 部隐藏、念到才 count-up 出现？      |
| ②   | **皮肤三选一**     | DA 墨金朱 / CB 公告红章 / KB 副本黑黄未定。选色决定上游"朱红强调"映射到哪一枚 accent token                                                     |
| ③   | **榜单总览页是否存在** | 现有 DESIGN 只做了单部剧详情页。总览页若有，Table-to-chart / Dot Regroup 才有机会用上                                                    |
| ④   | **逐条读法 A/B**  | 逐条落位（Stagger）vs 全部在位+逐条高亮（Focus Handoff）。影响 10 段的工作量与读字窗口登记方式                                                    |
| ⑤   | **章卡语气**      | 上游章卡是"步骤 1/2"教学语气，本片要改成"第 N 名"榜单语气                                                                               |
| ⑥   | **动效上游的长期用法** | 是否把上游仓库接成本地 Skill（上游自带 SKILL.md + `index.json` 正本 + `jq` 确定性查询），供后续每期直接查参数。注意：机器上**未安装 `jq`**，其示例命令需改用 `python3` |

---

## 七、来源与许可

- 上游 <https://gongnyang.github.io/awesome-ai-motion>，MIT；原仓 `github.com/gongnyang/awesome-ai-motion`。
- 其效果卡代码为 GSAP / CSS / SVG / Canvas，字体与 GSAP 许可另见上游 `ATTRIBUTIONS.md`。
- 本文件只引用**效果名、编号、参数区间与时序**（事实性参数），未复制其 HTML/GSAP 实现代码。
- 本片实现为原创，曲线取本包 `assets/motion/production-core/motion-kit.cjs`。
