# Vault 连接与覆盖层

> **这份档是干什么的**：告诉引擎在有 second-brain vault 时怎么读它、怎么在它里面长东西、以及**用户学到的东西住在哪里**。
> **什么时候读它**：每个 mode 开场第一件事。

---

## 0. 一条前提：vault 是加分，不是前提

**没有 vault 一样跑。** 没有就照 `00-intake.md` 问那六件事，一切照旧。

有 vault 的差别只有两个：**开场省掉一半问题** · **学到的东西有地方长**。

⛔ 不准把「请先安装 second brain」当成使用条件。那会让这个工具从一个内容工具变成另一个产品的附属功能。

---

## 1. 怎么认出有 vault

看得到 `99_Meta/structure-doctrine.md` 就算有。那是 second-brain vault 的宪法，其他结构都从它长出来。

认出来之后，**先读它，不要凭这份档的记忆办事**。落点法、frontmatter schema、命名法全部以那份宪法为准；它会随版本变，这份档不会。

---

## 1.5 🛑 开场认路：每一轮都跑同一个动作

> **每个 mode 的第一个动作，不分第一次还是第一百次。** ⛔ 不准凭记忆猜路径，也不准假设上次跑完路还在。

**一道 glob，从 vault 根目录跑：**

```
**/Content-Engine/content-engine-paths.md
```

| 命中几个 | 意思 | 做什么 |
|---|---|---|
| **0 个** | 这个 vault 还没装过引擎 | 跑 §8 的认路 · 建夹 · 记路，然后继续 |
| **1 个** | 认到了 | **读它**，路径全部从它拿，⛔ 不要再扫一次结构 |
| **2 个以上** | 这个 vault 有多个品牌 | **列出来问他这一轮跑哪一个**，⛔ 不准自己挑第一个 |

⭐ **为什么锚点是 glob 不是一个写死的路径**：`content-engine-paths.md` 要记的东西，正是生意翼夹名与品牌夹名，而**那两个名字是用户自己取的**。把它放在一个需要先知道那两个名字才找得到的地方，等于要先知道答案才读得到答案。

**glob 里唯一固定的是 `Content-Engine/` 这个夹名，而那个名字是我们自己取的**，所以它永远算得准。上层怎么叫都不影响。

⚠️ **没有 vault 的时候这道 glob 也要跑**，改从批量工作目录的**上一层**找同一份档（那是 `Content-Engine-Brand-Memory.md` 与 `Content-Engine-Scoreboard.md` 的家，见 `12-batch.md` §3）。⛔ 没有 vault 不等于没有跨轮记忆。

### 认到之后，路径全部从那一份档拿

⛔ **`content-engine-paths.md` 是这个引擎唯一的地址簿。** 别的档里出现的路径（包括这一份档里的 `01_Assets/…`）都是**出厂示意**，实际以地址簿认到的为准。地址簿过期了（用户改了 vault 结构）就重认一次并覆盖，⛔ 不要一边用旧地址一边报错。

### 认完路还有一步：门铃接线检查（每一轮都跑）

⛔ **这一步不属於 §8。** §8 只在地址簿不存在时跑，而**先装了引擎、跑过一轮、之后产品才长出这条接线的那批用户，地址簿早就在了，§8 永远不会再跑第二次**。把接线挂在那里，等於出厂就欠一笔没有人会来还的债。所以它挂在这里：**每个 mode、每一轮，认完路就查一次。**

**① 找到要改的那一支 skill。** glob `~/.claude/skills/*-command-base/SKILL.md`，再拿**这一轮认到的 vault 绝对路径**去筛：产品把 vault 路径写死进那份 SKILL.md 的正文，所以正文含它的那一支，就是这个宅的那一支。

⛔ **不准只看档名。** `*-command-base` 会命中用户自己写的、名字刚好一样的私人 skill，而改错档**不会报错**。
⛔ **也不准拿 `doorbell-rev:` 当判准**，早期版本的 generated skill 可能根本没有那个 marker。

| 命中几个 | 做什么 |
|---|---|
| **0 个** | 这个用户没有产品生成的 command-base（很可能根本不用 second brain）。⛔ **不提醒、不安装、不劝**，地址簿那一行记 `n/a` 就走 |
| **1 个** | 就是它，往下走 ② |
| **2 个以上** | **列出来问他这一轮接哪一个**，⛔ 不准自己挑第一个 |

**② 查有没有接过（幂等全靠这一步）。** grep 那份档找 `content-engine-doorbell:start`：

| grep 到什么 | 做什么 |
|---|---|
| **找不到** | **插入**（插在哪、插什么见 §9），地址簿记 `wired rev=N` 加今天 |
| **找到，`rev` 跟本版一样** | ⛔ **什么都不做**，⛔ **地址簿那一行也不要动**：每轮重写日期会把「接线时间」变成「上次开机时间」，那一栏就废了 |
| **找到，但 `rev` 比本版旧** | **只换 `:start` 到 `:end` 之间**，⛔ 围栏以外一个字都不碰，换完更新地址簿那一行 |

⛔ **判准是 grep 那份装着的档，不是地址簿那一行。** 地址簿会过期（换机、重装、Windows 的 copy 安装），**现场那份档才算数**。

**③ 接不上就记一笔，⛔ 不准静默跳过。** 地址簿「门铃接线」那一栏四个值：`wired rev=N` · `n/a`（本机没有产品生成的 command-base）· `skipped`（找到了但绑的是别的宅）· `failed: <原因>`（绑对了却读不到或写不进）。

⭐ **只有 `failed` 当轮讲一句**，其余三个安静记完就走。理由：`failed` 是「本来该成而没成」，其余三个是正常状态。⚠️ 而这一句**不算第二个铃**：铃是 session start 自己响的东西，这一句是用户发动的这一轮跑到一半的现场回报，**两者的分界是「谁开的场」，不是「有没有出声」。**

⭐ **这一轮接不上不是坏事，因为这道检查每一轮都跑**：用户哪天装了 command-base，下一轮认路就自动接上，⛔ 不需要任何人记得回来补这一步。

---

## 2. 开场读什么（Plan mode 用）

生意翼底下四层，只读前一层加最后一层：

| 读哪里 | 拿到什么 | 喂给谁 |
|---|---|---|
| `01_Assets/<Business>-Brand-Assets/` 的 `Brand-Strategy/` 与 `Target-Audience/`（**八柱地基**） | 定位、DNA、人格、主张、关系、感官线索、**风格**、受众（+ 顾客旅程） | L0 intake · L2 主轴的「大路货基线」对照 |
| `01_Assets/…/Marketing-Assets/` | 既有素材、旧内容 | L0 · L4 的 `evidence_or_scene` **候选**（注意下一节） |
| `01_Assets/…/Marketing-Assets/Content-Engine/` | 本引擎自己长出来的东西 | 全部 mode |
| `04_Methodology/Playbooks/Content-Engine/` | **这个用户的覆盖值** | 全部 mode，见 §4 |

`02_Work` 与 `03_SOP` 不读。前者是项目管理，后者是流程，都不是内容策略的输入。

⚠️ **八柱里标着 `status: empty` 的是缺口，不是答案。** vault `CLAUDE.md` 的原话：「treat them as gaps to fill, not answers」。读到空的柱子就当那一格没有，不要拿它的标题去推内容。

---

## 3. 🛑 扫回来的是上下文，不是证据

**这一节是整份档最重要的一节。**

八柱地基、品牌策略报告、Avatar 练习产出的那些文件，读起来像证据、结构像证据、**连引号都像证据**。它们不是。

例如，策略档里的画像练习写着「她真的这么说过」，却没有原始对话、时间或场景。先把这句标成〔构造〕，有独立出处时再升级。

所以：

1. **扫 vault 的第一个动作是跑引号出处扫描。** 未标注的引述句一律按 `〔构造〕` 处理。
2. **`〔构造〕` 的句子可以启发角度，永远不准填进 `evidence_or_scene`，也永远不准原句出现在成品里。**
3. 八柱地基喂给 L0 与 L2 当**上下文**（省掉「你的定位是什么」这类问题），不喂给 L4 当证据。
4. 真证据只有一条路进来：`Capture` mode 收进来的、带 `〔采集〕` 出处的东西。

**素材越厚，这个错越容易犯，因为没有人会去怀疑一份详尽的品牌策略。**

---

## 4. 覆盖层：出厂默认 + 用户学到的

引擎自带的 13 份 reference 是**出货的、只读的**。用户改了，下次更新会被冲掉。所以迭代不能写进去，要有另一个地方。

```
引擎自带（只读）              用户 vault（会长）
─────────────────            ────────────────────
出厂阈值 · 规则 · 语料   ←    04_Methodology/Playbooks/Content-Engine/
```

**优先级：用户覆盖值 > 出厂默认。** 每次读一个数字，先看覆盖层有没有，有就用覆盖的，并在输出里说明「这个数字是你自己校出来的，不是出厂值」。

### 覆盖层住哪：借 playbook-lab 的三个器官，不另立门户

⭐ **这个夹不是我们发明的。** second-brain 的 playbook lab 已经定义好一个 lab 长什么样，我们照它长，⛔ 不另铺一套平行的档案系统：

```
04_Methodology/Playbooks/Content-Engine/
├── Content-Engine-Thresholds.md   这个用户校出来的数字（覆盖出厂值）
├── Content-Engine-Rubric.md       什么算好（这个用户额外在乎的判准）
└── Content-Engine-Register.md     ⭐ live bets 的总账，见 §5
```

**为什么正好对得上**：产品对 Register 的定义原话就是 "the ledger of live bets this lab is running"，跟 §5 要的东西一模一样；Thresholds 收数字、Rubric 收判准，也各就各位。

⛔ **`04_Methodology/` 底下只有 `Playbooks/` 与 `Lessons/` 两个夹**，不准在第四层根部长出第三个兄弟夹。lab 夹名与三个器官的档名格式（`<Name>-Thresholds.md` 等）是产品定的，照抄。

### 学到的东西写去 `04_Methodology/Lessons/`

**一条一篇**，⛔ **人拍板才准写。** 生意翼第四层的原话是「Capture cannot fill it; only reviewed judgment can」。引擎可以提案，不能自己写进去。放 Lessons 而不是塞进 lab 夹，因为那正是那个夹的用途。

---

## 5. `Content-Engine-Register.md`：两种赌注，两种改动门槛

引擎出厂带着一堆**我们自己都不确定的数字**，它们全部标着 `prior`。这份档把它们摆在台面上，等真实表现来验。

**两种要分开，因为覆盖它们需要的证据量不一样：**

| 种类 | 例子 | 什么时候准改 |
|---|---|---|
| **关于这个用户的事实** | 我的周产能其实是 2 支不是 3 支 · 我的客人真的会问那句话 · 我的 IG 其实只有 600 粉 | **观察到就可以改。** 他数过了，就是那样 |
| **关于世界的主张** | 常青型的中段是不是真该最重 · 千粉以下是不是真的是断崖 · seed 超过 20 条是不是真会滑 | **一轮不够，要连续两到三轮同一个方向。** 一个月的表现可能是季节、可能是那几篇刚好选题好 |

**第二种的门槛必须硬**，否则就是拿一个月的噪音去改一个结构性判断，而那正是这套引擎从头到尾在躲的假精确。

### 出厂就该登记在案的赌注

| 赌注 | 出厂值 | 种类 |
|---|---|---|
| 五个 objective 型的 base 配比向量 | 冷启动 55:35:10 · launch 相位 40/35/25 · 常青 35:40:25 · 养受众 60:30:10（Purchase 归零时变 70:30:0） · 唤回 15:45:40 | 世界 |
| 诊断修形幅度 | N≥20 最多 ±2 支、N<20 最多 ±1 支 | 世界 |
| 格式亲和表 | Awareness 短视频 60-70% 等 | 世界 |
| 规模闸阈值 | IG 1,000 · TikTok 500 · FB 3,000 | 世界 |
| 大马味强度四档 | 0 / ≤1 / 1-2 / 2-4 每百字 | 世界 |
| seed 审核上限 | 20 | 世界 |
| 句式密度阈值（八条里七条） | 每 800 字 N 次 | 世界 |
| 周产能 | 问出来的 | 用户 |
| 各平台粉丝数 | 问出来的 | 用户 |
| 单件生产耗时 | 出厂无值（已知证据空洞） | 用户 |

⛔ **全部本地。不上传，不汇总，不回流。** 用户的 vault 是用户的。

---

## 6. 引擎在 vault 里长出来的东西

```
01_Assets/…/Marketing-Assets/Content-Engine/
├── _Content-Engine-Guide.md        这个夹的门（⚠️ 一个夹只准有一扇，见下）
├── Content-Engine-Brand-Memory.md  跨轮记忆：原话 · scene_id · barrier 证据层级与升级记录 · 用过的角度 · NEEDS-CAPTURE 队列 · 现行主轴卡
├── Content-Engine-Scoreboard.md    3 / 7 / 15 天数据（纯录入）
├── content-engine-paths.md         认到的真实路径（见 §8）
└── Captures/                       每次采集的原始材料，一次一档
```

🛑 **成品媒体不进 vault。** 拍好的影片、做好的图一律放 vault 外，**一个种类一个夹**（`Video/` · `Photo/` · …），slot 档里只留一行 `media:` 指针。理由是硬的：Obsidian 会把宅里的东西整包同步，重媒体进宅就是慢与胖。⚠️ `Captures/` 收的是**采集回来的原料**（客人那句话、交付时随手录的 10 秒），不是成品，两者不要混。

🛑 **档名规矩是宪法定的，不是我们定的，照做否则写不进去**：

- **`_` 前缀 = 那个夹的门，一个夹最多一扇。** 出厂的 frontmatter 闸会**当场挡下**第二份 `_` 开头的档，而且报的错跟内容无关，现场很难看懂。所以这个夹里只有 `_Content-Engine-Guide.md` 带前缀，其余一律不带。
- **夹名与档名一律英文。** 中文档名在这套 vault 里不可移植。

⚠️ **一档内容的产物不住这个夹，住 `02_Work/Grow/<Brand>-Content-<YYYY-MM>/`**（它是一个有起讫的 campaign，所以是 Grow 的一个 project）。跑完之后，**可复用的东西交回这里**：宪法给 Grow 的判准原话就是「the reusable output it leaves behind graduates to `01_Assets/Marketing-Assets/` when the project closes」。档名规矩与 Home 登记见 `12-batch.md` §3。

`Content-Engine-Brand-Memory.md` 是**跨轮记忆的唯一住处**。⛔ 批量工作目录里不放它的副本，那个夹每轮新建一个，放进去它就不可能是跨轮的。没有它，第二轮会长出跟第一轮一模一样的 seed 而没有任何东西拦得住。那还是「自己跟自己抢」，只是隔了六个星期。

---

## 7. 落点法照宪法，不照这份档

要在 vault 里建任何一份档之前，**先跑 `99_Meta/structure-doctrine.md` §0 的判决树**，frontmatter 照 §8 的 schema。

⛔ 不准照这份档的记忆去建档。宪法会随版本变，这份档不会；两边不一致时以宪法为准，并回来提醒主人这份档过期了。

---

## 8. 地址簿不存在时：认路、建夹、记路（幂等）

**这一节只在 §1.5 那道 glob 命中 0 个的时候跑。**

**不另开一个 setup mode。** 逼用户先跑一次安装才准规划内容是多余的摩擦，而要做的事只有三件，任何一个 mode 第一次跑时顺手做完就行。**每次跑都检查一遍，已经有的就跳过。**

1. **认路。** 生意翼的夹名是用户自己取的（`04_<Business>-Business-Wing/`），品牌夹也是。⛔ **不准猜**，去读 `99_Meta/structure-doctrine.md`；命令台的夹名从 vault 根目录扫 `*_Command-Base/`（**出厂是 `02_`，但用户可能改过编号**）。认到的写进 `content-engine-paths.md`。
2. **建夹。** `Marketing-Assets/Content-Engine/`（含 `Captures/`）与 `04_Methodology/Playbooks/Content-Engine/`，照 `templates/` 铺档。落点与 frontmatter 一律先跑宪法 §0 判决树、照 §8 schema。
3. **记路。** 把认到的真实路径写进 `Marketing-Assets/Content-Engine/content-engine-paths.md`。**这一份是地址簿**，下次开场 §1.5 那道 glob 会找到它，就不用再认一次。

⛔ **门铃接线不是这里的第四件事。** 它住 §1.5「认完路还有一步」，**每一轮都跑，跟 §8 跑不跑无关**。理由是硬的：这一节一辈子只跑一次，接线挂在只跑一次的地方，就救不到地址簿已经存在的那批用户，而那批正是最早装的人。

---

## 9. 🛑 这个 skill 永远不改自己

引擎自带的档是**出货的、只读的**。它不会、也不准回头改写自己去记住任何东西。

三个理由：

1. **改了会被冲掉。** 用户下次更新 skill，所有自我修改一笔勾销，而且悄无声息。
2. **只读是整个覆盖层设计的前提。** 如果引擎能改自己，就不需要 §4 那一层了，而那一层正是让用户的东西活下来的地方。
3. **改了就没有两个用户在跑同一个 skill。** 各自的副本各自漂移之后，任何一条规则出问题都没办法追是引擎的错还是那一份副本的错。

**所以「记住这个用户的路径 / 数字 / 学到的东西」一律写进 vault 的覆盖层，不写进 skill。**

### 唯一的例外：认路时改用户的 command-base

引擎会去改**用户已经装好的 command-base skill**，让门铃认得内容到期这件事。

⛔ **这件事不发生在「安装时」。** `npx skills add` 是一个套件管理器：它抓档、放档、记一个 hash，**不执行 skill 里的任何一句话**；而且装的那一刻**没有人知道这个用户的宅在哪、生意翼与品牌夹叫什么名字**（那些名字是他自己取的，见 §8）。⇒ **接线的时刻是认完路那一刻**，因为那是第一个「已经知道路径」的时刻。触发点与幂等判定住 §1.5「认完路还有一步」，**每一轮都跑**。

这不违反上面那条，因为：**改的是另一个 skill，而且那一份是产品替这个用户生成的、本来就该按他的情况长的东西。** ⛔ 不是改产品的 template（那只影响以后的新装，救不了已经装好的这一位）。

⚠️ 门铃教条：**铃只响一次，而且由铃自己点名什么到期了，不丢一道选择题给主人**（产品 `modes/maintenance.md` 的「One doorbell, two files」讲的就是这件事）。所以**不新增第二个铃**，只是把「哪几篇到 3 / 7 / 15 天了」写进现有门铃读得到的地方。

⛔ **改的是 Claude Code 实际载入的那一份**（`~/.claude/skills/<slug>-command-base/SKILL.md`）；vault 里那一份在 copy 安装上只是副本，**改了什么都不会发生而且不报错**。

#### 插在哪：`## Session start` 第 9 步与第 10 步之间

那份 SKILL.md 的 session start 是一张编号清单。**插在 dashboard doorbell（第 9 步）之后、companion-soul（第 10 步）之前**，原本的第 10 步顺延成第 11 步（⛔ 不要留下两个 10）。

⛔ **这个位置不是随便挑的**，三条边界夹出来只有这一格：

1. ⛔ **不要写进门铃区块本身**（它带 `<!-- doorbell-rev: N -->` marker，产品升版会整块覆盖，塞进去的东西会被静默清掉）。⚠️ **而「排在 marker 后面」本身不够**：产品对那一块的定义是「marker 是那一块的一部分，不是跟在后面的注释」，所以紧跟着 marker 的那段警语照样属於它，一个执行升版的 session 多半会连它一起换掉。**要隔一整个不相干的编号步才是真边界**，第 9 步就是那个缓冲。
2. 第 9 步是产品自己的 dashboard 补装步骤会插进来的地方。排在它**之后**，它插它的，两边不碰。
3. 第 10 步逐字要求 companion-soul `load it LAST so the character is the freshest context`，⛔ 排到它后面会破坏那句话。

#### 插什么：一对围栏包住一步

⚠️ **这一块是英文，⛔ 不是笔误。** 它写进的是产品生成的那份 SKILL.md，那一整份是英文；塞一段中文进去会跟上下文打架。**sb-content-engine 自己的档照旧中文。**

```markdown
10. **Content engine doorbell (one line, fail-soft).**
    <!-- content-engine-doorbell:start rev=1 -->
    Glob `<VAULT_PATH>/**/Content-Engine/content-engine-paths.md`. No hit means the content
    engine is not installed in this vault: skip silently. On a hit, read that address book,
    take its 引擎工作夹 row, and read `Content-Engine-Scoreboard.md` in that folder. A row
    whose 发布日 is 3, 7 or 15 days ago or older, while the matching D3 / D7 / D15 cells are
    still empty, is due. If any are due, add ONE line to the morning brief naming how many
    and which slot_ids, and stop there. ⛔ Do not record any numbers here: that is the
    content engine's Log mode, which the owner reaches by saying 「记一下成绩」. ⛔ Do not
    ring a second bell and ⛔ never nag: one line, once, inside the brief that is already
    ringing. Fail-soft throughout: any error, any missing file, skip silently, because a
    doorbell must never delay a morning brief.
    <!-- content-engine-doorbell:end -->
```

**三条硬规矩**：

- `<VAULT_PATH>` 换成这一轮认到的**绝对路径**，⛔ 不要留占位符。
- **`rev` 的号码牌自己管**：围栏里的字改了就 +1，⛔ 字没改不准动号码（动了会让 §1.5 ② 的幂等判定误以为要重写）。⛔ 也**不准去动产品的 `doorbell-rev:`**，那是它的号码牌不是我们的。
- **验证：改完 grep 装着的那条路径读回，比对 `rev`。** ⛔ 不准 grep 一句你从新内容里随手挑的话：旧版可能也有那句，会在一份根本没改到的档上读成成功。

#### 门铃读的资料面是既有的成绩簿

⛔ **不另造 state 档。** `Content-Engine-Scoreboard.md` 一篇一行，已经带着发布日与三个时间点的空栏。**到期 = 今天减发布日 ≥ 3 / 7 / 15 而对应那栏还空着**；栏位一旦填上就不再到期，⭐ **资料本身就是状态**，不需要第二份档去记「通知过没有」。
