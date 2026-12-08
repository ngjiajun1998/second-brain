# Content Engine · 路径记录

> **这是这个引擎的地址簿，唯一一份。** 每个 mode 开场都会用一道 glob（`**/Content-Engine/content-engine-paths.md`）把它找出来，路径全部从这里拿。
> ⛔ 别的档里出现的路径都是出厂示意，以这一份为准。
> 用户改了 vault 结构之后这份档会过期，届时重认一次并覆盖。

| 名目 | 路径 |
|---|---|
| 生意翼 | `{{BUSINESS_WING}}` |
| 八柱地基 | `{{BRAND_ASSETS}}` |
| Marketing Assets | `{{MARKETING_ASSETS}}` |
| 引擎工作夹 | `{{CONTENT_ENGINE_DIR}}` |
| Playbook lab 夹 | `{{PLAYBOOK_LAB_DIR}}`（`04_Methodology/Playbooks/Content-Engine/`）|
| Lessons 夹 | `{{LESSONS_DIR}}`（`04_Methodology/Lessons/`）|
| 命令台 | `{{COMMAND_BASE}}`（扫 `*_Command-Base/`，出厂是 `02_`，用户可能改过编号）|
| 门铃接线 | `{{DOORBELL_STATUS}}`　·　{{DOORBELL_DATE}} |

品牌：{{BRAND}}　　认路时间：{{DATE}}

⚠️ **「门铃接线」四个合法值**（判定与写法见 `references/_vault.md` §1.5 的「认完路还有一步」）：

| 值 | 意思 |
|---|---|
| `wired rev=N` | 接好了，`N` 是围栏里那一版的号码 |
| `n/a` | 这台机没有产品生成的 command-base（很可能这个用户不用 second brain）|
| `skipped` | 找到了 command-base，但它绑的是别的宅 |
| `failed: <原因>` | 绑对了却读不到或写不进。⭐ **只有这一个值要当轮讲一句** |

⛔ **这一行是纪录，不是判准。** 每一轮的判定都要去 grep 那份**装着的** SKILL.md，⛔ 不准读这一行就当接好了：换机、重装、Windows 的 copy 安装都会让这一行跟现场对不上。

⚠️ **一个品牌一份地址簿。** 同一个 vault 里跑两个品牌，就有两份，glob 会命中两个；那时引擎**列出来问跑哪一个**，⛔ 不准自己挑第一个。
