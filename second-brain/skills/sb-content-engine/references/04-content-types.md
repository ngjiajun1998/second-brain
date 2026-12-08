# 04 · Content Types：32 类 canon

> **这份档是干什么的**：L4 Seed 阶段挑 `content_type` 时查这张表；L5/L6 body 路由查 `family` 标时也查这张表。它是唯一的分类法正本，其余曾经存在过的分类法全部降级（见档尾 alias 表）。
> **什么时候读它**：写 seed 之前、判 body 结构之前。不确定一个类型主场在哪个阶段、或它的 family 标是什么，来这张表找答案，不要凭直觉派。

---

## 0. 先说清楚一件事：family 不是类型的属性，是 (类型 × 阶段) 的函数

这是这份档最容易被跳过、也最容易导致 body 路由出错的一点，所以放在最前面。

**同一个类型，换一个阶段，family 会换，body 结构也会换。** 不是「这个类型固定长成什么样子」，是「这个类型在这个阶段要做什么事」决定它长什么样子。

拿 **制作过程 (Production Process)** 举例：

| 摆在哪个阶段 | family | 它在干什么 | body 结构 |
|---|---|---|---|
| Post-Purchase（主场） | `reinforce` | 「你选对了，看我们没人看着时怎么做事」，巩固她已经做过的选择 | R-E-C |
| Comprehension（也服务） | `mechanism` | 「看我们的流程跟同行多不一样」，秀结构性差异，说服她还没做的选择 | C-W-D |

同一支素材（后厨镜头、生产线画面）可以两边用，但**写法不能照抄**：Post-Purchase 版收在「巩固」，Comprehension 版收在「机制」。把 Post-Purchase 版原封不动搬去 Comprehension，读者会觉得「所以呢，这跟别家有什么不一样」，因为巩固式的写法根本没有回答那个问题。

所以查这张表时，**先看阶段，再看类型**，两个都对上了才去查 family。

---

## 1. 32 类 canon 全表

按 G1 到 G6 六组列。`主场` = 类型的家（intent group 定义的原生阶段）；`也服务` = 这个类型在另一个阶段也能借用，但角度要换（见 §3）；`family` 是 body router 用的键，六种 family 的定义与它们各自解析到哪个 body 结构，查 `07-body-structures.md` §「路由表」。

### G1 · Identity & Stance（4）

| # | 中文 | English | 主场 | family@主场 | 也服务 | family@S |
|---|---|---|---|---|---|---|
| 1 | 宣战檄文 | War Declaration / Manifesto | Awareness | `validate` | Comprehension | `mechanism` |
| 2 | POV 观点 | POV Statement | Awareness | `validate` | Comprehension | `mechanism` |
| 3 | 挑战常规 | Challenging Norms | Awareness | `validate` | 无 | |
| 4 | 行业批判 | Industry Critique | Awareness | `validate` | 无 | |

### G2 · Problem & Pain（4）

| # | 中文 | English | 主场 | family@主场 | 也服务 | family@S |
|---|---|---|---|---|---|---|
| 5 | 共鸣痛点 | Relatable Struggles | Awareness | `validate` | 无 | |
| 6 | 行业共同难题 | Community / Industry Issues | Awareness | `validate` | 无 | |
| 7 | 红旗预警 | Red Flags or Warnings | Awareness | `mechanism` | 无 | |
| 8 | 对比反差 | Finding Contrast | Awareness | `validate` | 无 | |

### G3 · Method & Expertise（6）

> ⚠️ **免费老师警告：这一组是全套 canon 里风险最高的区域，写之前先读这一段。**
>
> **知识很廉价，因为随便一个模型都生成得出来；观点才值钱。** G3 这六类全部是「教东西」的类型，教东西最容易滑进免费老师陷阱：写出一篇任何同行、任何 AI 都写得出来的内容，还以为自己在建立权威。
>
> **测试**：**把品牌名遮住，如果这条内容随便哪个同行都能发，它就失败了；一看就知道是你，才算成功。**
>
> `干货 tips` 尤其危险，必须**来自 Named Method**，不是泛泛的实用建议。**没有 Named Method 撑着的干货 tips，不是内容，是百度百科词条**：正确、无害、跟你的生意毫无关系，同行原样复制过去一样成立。

| # | 中文 | English | 主场 | family@主场 | 也服务 | family@S |
|---|---|---|---|---|---|---|
| 9 | 方法拆解 | Method Breakdown | Comprehension | `mechanism` | Purchase | `proof` |
| 10 | 问题-解决 | Problem-Solution Insights | Comprehension | `mechanism` | 无 | |
| 11 | 破除迷思 | Dispelling Myths | Comprehension | `mechanism` | 无 | |
| 12 | 干货 tips | Actionable Tips | Comprehension | `mechanism` | 无 | |
| 13 | 品类洞察 | Category Insights | Comprehension | `mechanism` | 无 | |
| 14 | 行业冷知识 | Industry Trivia | Comprehension | `mechanism` | 无 | |

### G4 · Character & Personality（6）

| # | 中文 | English | 主场 | family@主场 | 也服务 | family@S |
|---|---|---|---|---|---|---|
| 15 | 创作者人设 | Creator's Personality | Awareness | `validate` | Comprehension · Post-Purchase | `mechanism` · `reinforce` |
| 16 | 幕后 | Behind-the-Scenes | Awareness | `validate` | Comprehension | `mechanism` |
| 17 | 身份认同 | Shared Identity | Awareness | `validate` | 无 | |
| 18 | 朋友故事 | Friend Stories | Comprehension | `validate` | 无 | |
| 19 | 个人反思 | Personal Reflection | Comprehension | `mechanism` | 无 | |
| 20 | 重要时刻 | Significant Events | Comprehension | `validate` | 无 | |

### G5 · Proof & Transformation（8）

| # | 中文 | English | 主场 | family@主场 | 也服务 | family@S |
|---|---|---|---|---|---|---|
| 21 | 顾客故事 | Customer Stories | Purchase | `proof` | Awareness（当「这是真的」素材） | `validate` |
| 22 | 成功故事 | Success Stories | Purchase | `proof` | 无 | |
| 23 | 顾客旅程 | Customer Journey | Purchase | `proof` | 无 | |
| 24 | 转变证明 | Transformation Proof | Purchase | `proof` | 无 | |
| 25 | 产品卖点 | Product Features | Purchase | `proof` | 无 | |
| 26 | 对比 | Comparisons or Alternatives | Comprehension | `mechanism` | Purchase | `proof` |
| 27 | 使用场景 | User Scenarios | Comprehension | `mechanism` | Purchase | `proof` |
| 28 | 评论区 Q&A | Q&A from Comments | Comprehension | `qa` | 无 | |

转变证明是最强的 Purchase 素材（「她以前是 X，现在是 Y」），因为它直接回答「我会变成谁」，这正是 Purchase 阶段她在问的问题。

### G6 · Trust & Consistency（4）

| # | 中文 | English | 主场 | family@主场 | 也服务 | family@S |
|---|---|---|---|---|---|---|
| 29 | 制作过程 | Production Process | Post-Purchase | `reinforce` | Comprehension | `mechanism` |
| 30 | 匠心 | Craftsmanship | Post-Purchase | `reinforce` | Comprehension | `mechanism` |
| 31 | 危机 / 脆弱时刻 | Crisis / Vulnerability | Post-Purchase | `reinforce` | Comprehension | `mechanism` |
| 32 | DNA 仪式 | DNA Ritual | Post-Purchase | `reinforce` | Comprehension | `mechanism` |

⛔ **G7 Defer Window（6 类）不出货。** 理由跟 barrier 表、objective 表一样：Defer Window 只在高客单、长决策周期、身份权重高的 offer 才触发，出货对象按定义就是四阶段漏斗，不是五阶段。

---

## 2. family 是查表用的键，不是这份档的正文

六个 family（`validate` · `mechanism` · `proof` · `reinforce` · `qa` · `direct-response`）各自解析到恰好一个 body 结构，完整的路由表、每个 family 的行为定义、`direct-response` 的特殊限制，全部住在 **`07-body-structures.md` §「路由表」**。这份档只负责告诉你**一个 (类型, 阶段) 对应哪个 family**；那个 family 具体要求 body 长什么样，翻过去查。

**两条硬断言（实现时照字面写，不可违反）**：

1. 上面表格里每一个 `(content_type, stage)` 组合都必须解析到**恰好一个** family。
2. 解析不到 family 就**整跑报错**，⛔ **绝不静默 fallback 到泛模板**。查不到 family 的空格是这份档的缺口，不是可以现场发明的空间。

---

## 3. 跨阶段铁律：「也服务」不是复制贴上

一个类型在「也服务」的阶段借用，**角度必须换**，不是原文照搬换个发布时间。理由回到 §0：family 换了，那个阶段要它做的事也换了，用旧阶段的写法填新阶段的坑，坑填不满。

**实测对照**（同一个类型，两个阶段，两种写法）：

| 类型 | 阶段 | family | 这一篇要做的事 | 写法差异 |
|---|---|---|---|---|
| 方法拆解 | Comprehension（主场） | `mechanism` | 教育：为什么传统做法会失败，你的方法结构上不同 | C-W-D 骨架：传统做法 → 为什么失败 → 不同的做法。收在「对她意味着什么」，不 pitch |
| 方法拆解 | Purchase（也服务） | `proof` | 买前信心：「这正是你即将买到的东西」 | P-R-T 骨架：这个方法已经在谁身上跑通了 → 卸险 → 现在下单能拿到什么。收在明确 CTA |

两篇的素材可以来自同一套方法论，但**Comprehension 版证明「我们不一样」，Purchase 版证明「这个不一样值得你现在买」**。Comprehension 版结尾问句，Purchase 版结尾 CTA；把 Comprehension 版原样发去 Purchase slot，读者读完不知道要干嘛，因为那篇根本没打算说服人现在动。

**判断一篇「也服务」稿有没有真的换角度，问一句**：如果把这一篇原封不动搬回主场阶段发，读者会不会觉得奇怪？不奇怪 = 没换角度，退回重写。

---

## 4. 批量规矩：第一轮只出主场

**第一轮生成只在每个类型的「主场」阶段各出一次，铺一层干净、不重复的底版。** 32 类里有 12 类带「也服务」，它们的次阶段变体**不进第一轮**，留作**下一轮的库存**（月度换版、内容疲劳时的储备角度）。

理由跟 §3 是同一件事的两面：也服务变体需要重新想角度才立得住，不是免费产出的副产品。第一轮就把主场和也服务一起铺满，等于把「角度还没想清楚」的稿子也塞进了第一批发布，稀释了主场那一层本该干净的效果。

一次性铺满看起来产能更高，实际是把返工推迟到发布之后。

---

## 5. 旧分类法 alias 表（退役，只当映射用）

以下分类法曾经在不同源文件里各自成一套，**现在全部映射到上面 32 类 canon，不再是独立分类法**。查旧文件遇到这些名字时用这张表翻译。

| 旧分类 | 出处 | 映射到 |
|---|---|---|
| 误区型 | `旧的五类选题法` 5 类 | 破除迷思（G3） |
| 教育型 | `旧的五类选题法` | 干货 tips / 问题-解决（G3） |
| 故事型 | `旧的五类选题法` | 顾客故事（G5）或个人反思（G4），看主角是谁 |
| 争议型 | `旧的五类选题法` | 挑战常规 / 行业批判（G1） |
| 冷知识型 | `旧的五类选题法` | 行业冷知识（G3） |
| 各平台自带的 5-7 类 | `08-formats/` 各平台档 | **不是分类法**，降级为平台执行注解，不再单独判类 |
| 4 approach（actionable / analytical / aspirational / anthropological） | 旧的四 approach 法 | **不是分类法**，是**角度发散透镜**，用在 L4 当 seed 的角度轴，不是 content_type |

---

## 待裁定

无。
