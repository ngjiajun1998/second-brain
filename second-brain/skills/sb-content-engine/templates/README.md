# Templates

**判准：这份档以后会不会被引擎再读一次？**

| 会被机器再读 → **要 template** | 只给人看一次然后变历史 → **不要** |
|---|---|
| `_Content-Engine-Guide.md` · `Content-Engine-Brand-Memory.md` · `Content-Engine-Scoreboard.md` · `content-engine-paths.md` · `Content-Engine-Register.md` · `Content-Engine-Thresholds.md` · `Content-Engine-Rubric.md` · `04_Methodology/Lessons/` 的一条 lesson | `Mainline-Card.md` · `Package-Table.md` · `Seed-Sheet.md` · `Content-Map.md` · 每一篇成稿 |

**为什么右边那栏不要 template**：它们的形状已经写在定义它们的那份 reference 里（seed 有哪些字段住 `05-seed-sheet.md`，主轴卡五行住 `02-mainline.md`）。再抄一份到 template，就有两个地方要同步，**而两个地方迟早会不一样**。

**为什么左边那栏一定要**：跨轮的回路整个挂在这两份档上（`Content-Engine-Brand-Memory.md` 与 `Content-Engine-Scoreboard.md`）。**形状一漂，引擎下一轮读不到，而且是静默读不到**，不会报错，只会当作没有。

### 这个夹里有什么

| template | 铺去哪 |
|---|---|
| `guide.template.md` | `Marketing-Assets/Content-Engine/_Content-Engine-Guide.md`（**那个夹唯一的一扇门**）|
| `brand-memory.template.md` | `Marketing-Assets/Content-Engine/Content-Engine-Brand-Memory.md` |
| `scoreboard.template.md` | `Marketing-Assets/Content-Engine/Content-Engine-Scoreboard.md` |
| `paths.template.md` | `Marketing-Assets/Content-Engine/content-engine-paths.md` |
| `thresholds.template.md` | `04_Methodology/Playbooks/Content-Engine/Content-Engine-Thresholds.md` |
| `rubric.template.md` | `04_Methodology/Playbooks/Content-Engine/Content-Engine-Rubric.md` |
| `register.template.md` | `04_Methodology/Playbooks/Content-Engine/Content-Engine-Register.md` |
| `lesson.template.md` | `04_Methodology/Lessons/<一条一篇>.md`（⛔ 人拍板才写）|

🛑 **`_` 前缀 = 那个夹的门，一个夹最多一扇。** 出厂的 frontmatter 闸会当场挡下第二份 `_` 开头的档。所以只有 guide 带前缀。**档名一律英文**，中文档名在这套 vault 里不可移植。

`{{PLACEHOLDER}}` 在建档时替换。落点与 frontmatter 一律先跑 `99_Meta/structure-doctrine.md` §0 判决树、照 §8 schema，⛔ 不照这里的记忆办事。
