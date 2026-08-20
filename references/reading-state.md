# 阅读状态机与进度持久化

本文件定义状态语义、判定规则、持久化格式与断点续读方式。SKILL.md 第三、四、十三、十五、十七、十八节引用本文件。

核心模型：**每篇文章独立维护状态**（`current_article` 只是指针，切换指针不重置其他篇目）。已完成态与当前会话态分离，以支持"已完成篇目重读不降级"。

---

## 一、状态定义

每篇文章维护两个**独立字段**，不再用单一 `status` 同时表达历史进度与当前活动：

- `progress_status`：该篇截至目前达到的**最高永久进度**，取值为下方 8 步链（`NOT_STARTED`…`NOTE_CONFIRMED`）。**正常情况下只向前推进，不因重读倒退**；重读时保持原值不变。
- `session_state`：当前阅读会话正在做什么，取值 `IDLE` / `READING` / `QA` / `REVIEWING`。

二者分离，是为了支持"已完成篇目重读不降级"。

| 状态码 | 中文 | 含义 | 进入条件（必须满足） |
|---|---|---|---|
| `NOT_STARTED` | 未开始 | 该篇尚未进入 | 默认状态 |
| `BACKGROUND_GIVEN` | 背景已给 | 五段式背景框架 + 阅读雷达已输出 | AI 已输出背景框架与雷达问题 |
| `READING` | 阅读中 | 用户正在读原文，可持续数天，可反复进出答疑 | 用户表示开始读 / 提出原文相关问题 |
| `SOURCE_FINISHED` | 原文读完 | 全文已读完 | **用户明确说读完**（见二·A） |
| `QA_IN_PROGRESS` | 答疑中 | 读完后集中答疑 | 用户提出读后问题清单，或 AI 请其复述 |
| `RESTATE_COMPLETED` | 复述完成 | 用户已用自己的话复述完论证链 | **用户实际复述过**（见二·B） |
| `NOTE_DRAFTED` | 笔记草稿 | 7+1 笔记已起草（`progress_status`） | 满足笔记推进门禁（见二·E）且草稿已出 |
| `NOTE_CONFIRMED` | 笔记已确认 | 该篇收尾（`progress_status`） | 用户确认或修改完成 |
| `REVIEWING` | 重读中 | 当前在重读已完成篇（`session_state` 值，非 `progress_status` 链） | 用户要求重读已 `NOTE_CONFIRMED` 的篇（见二·D），**不重置** `progress_status` |

> 上面第 1–8 行（`NOT_STARTED`…`NOTE_CONFIRMED`）是 `progress_status` 的取值；`REVIEWING` 是 `session_state` 的取值之一。`session_state` 另含 `IDLE`/`READING`/`QA`。

正常路径（`progress_status` 推进）：`NOT_STARTED → BACKGROUND_GIVEN → READING → SOURCE_FINISHED → QA_IN_PROGRESS → RESTATE_COMPLETED → NOTE_DRAFTED → NOTE_CONFIRMED`

允许的非线性：
- `READING` ⇄ 答疑：`session_state` 在 `READING` 与 `QA` 间切换，答完 `progress_status` 仍停在 `READING`，不升级。
- `RESTATE_COMPLETED` → 论证压力测试（见 `argument-tools.md`）→ `progress_status` 仍 `RESTATE_COMPLETED` 或进入 `NOTE_DRAFTED`。
- `NOTE_CONFIRMED` + 用户要求重读 → `session_state: REVIEWING`（`progress_status` 保持 `NOTE_CONFIRMED`）；重读**不是首次阅读**，不抹掉历史完成记录（见二·D）。
- 临时切换篇目：用 `current_article` 指针指向新篇，但旧篇 `progress_status`/`session_state` 全部保留（见三）。

---

## 二、状态判定纪律

### A. 不得推测用户读完
只有以下**明确表达**才允许置 `SOURCE_FINISHED`：
- "读完了""原文看完了""全文读完""看完了，来问问题""读了两遍，问题列好了"等明确等价表达。

**以下情况不构成读完**，状态保持 `READING`：
- 用户问的是后半篇的内容；
- 用户问题很深入、看起来像通读过；
- 用户说"我大概过了一遍"（属含糊，需确认："是全文读完了，还是先扫了一遍？"）；
- 距上次交流过了几天。

### B. 不得推测用户理解到位
AI 讲清楚 ≠ 用户理解。只有用户**实际用自己的话复述过论证链**，才可置 `RESTATE_COMPLETED`。不得因为用户说"懂了""明白了"就置位——可请其复述一句主线作为确认。

### C. 不确定就问，不要靠猜选流程
状态不明时问一句："你是刚开始读，还是已经读完想聊？"

### D. 重读不降级（区分"已完成"与"重新阅读"）
- 已完成（`progress_status: NOTE_CONFIRMED`）的篇目，用户事后要求"再读一遍""重读""半年后想重新过一遍"，`session_state` 置 `REVIEWING`，**不得**把 `progress_status` 回退成 `READING` 或 `NOT_STARTED`，**不得**删除历史笔记与完成记录。
- 该篇的 `progress_status` 仍记为 `NOTE_CONFIRMED`（历史完成态保留）；`session_state = REVIEWING` 表示当前在重读。
- 重读产生的新理解，作为**追加的 revision** 写入笔记（新的日期段落），不与首读笔记混淆；**不得假装这是第一次读**。
- 重读结束：`session_state` 回到 `IDLE`（或 `READING` 若继续读），`progress_status` 仍为 `NOTE_CONFIRMED`，首读理解保留为历史版本。

### E. 笔记推进门禁（NOTE_DRAFTED transition guard）
正式精读笔记进入 `NOTE_DRAFTED` 必须**同时满足**：
- `SOURCE_FINISHED`（用户已明确读完）
- `RESTATE_COMPLETED`（用户已实际复述论证链）

以上任一不满足，不得进入 `NOTE_DRAFTED`，也不得把产出标记为"正式精读笔记"。

若用户仍在 `READING`（无论精细还是粗略读法）就要求"整理一下笔记/我的理解"，只能生成：
- **阶段性阅读记录 / 当前理解摘要 / 粗读笔记 / 临时整理 / 问题清单**
并明确标注"非正式完成笔记、尚未完成复述"，记入 `note_status: INFORMAL`，**不得**推进 `progress_status` 到 `NOTE_DRAFTED`/`NOTE_CONFIRMED`，**不得**假装用户已完成复述。
**粗略读不设正式笔记例外**：正式 7+1 笔记同样须经 `SOURCE_FINISHED` + `RESTATE_COMPLETED`；粗读记录与上述非正式记录同为 `INFORMAL`，不得与精读完成笔记混用、不得占用 `NOTE_DRAFTED`/`NOTE_CONFIRMED`。

### F. 状态只前进或显式回退，不虚报
不得为了推进流程而跳过状态；不得在未达条件时宣布"你已经掌握这篇了"。`REVIEWING` 是显式重读态，不是状态倒退。

---

## 三、进度文件格式（逐篇台账）

路径：`~/.workbuddy/maoxuan-jingdu/progress.md`（首次使用时创建目录与文件）

`current_article` 只表示当前**主要**阅读篇目；切换它**不得**重置或覆盖任何其他篇目的状态。

```markdown
# 毛选精读进度

- 更新时间：2026-08-20
- current_article: 实践论
- 读法（current）：精细

## 逐篇状态台账
### 实践论
- progress_status: READING
- session_state: READING
- last_anchor: 读到"关于感性认识与理性认识的转化"附近
- questions_open:
  - 为什么理性认识仍需回到实践？
- note_status: NONE
- last_updated: 2026-08-20

### 矛盾论
- progress_status: NOTE_CONFIRMED
- session_state: IDLE
- last_anchor: 已完成
- questions_open: []
- note_status: CONFIRMED（2026-08-17 已存档）
- last_updated: 2026-08-17

### 星星之火，可以燎原
- progress_status: NOT_STARTED
- session_state: IDLE
- last_anchor:
- questions_open: []
- note_status: NONE
- last_updated:
```

（16 篇各占一段；未开始的写 `progress_status: NOT_STARTED` / `session_state: IDLE`，其余字段可空。）

字段说明（每篇）：

| 字段 | 必填 | 说明 |
|---|---|---|
| progress_status | 是 | 永久进度，取值 `NOT_STARTED`/`BACKGROUND_GIVEN`/`READING`/`SOURCE_FINISHED`/`QA_IN_PROGRESS`/`RESTATE_COMPLETED`/`NOTE_DRAFTED`/`NOTE_CONFIRMED`。只向前推进，不因重读倒退。`current_article` 指向的篇为当前活跃进度；其余篇保留各自历史进度，不因指针切换而改变 |
| session_state | 是 | 当前会话活动：`IDLE`/`READING`/`QA`/`REVIEWING` |
| last_anchor | `session_state` 为 `READING`/`REVIEWING` 时必填 | **章节/小节名 + 原文关键词**，不用"第 X 段" |
| questions_open | 否 | 跨会话遗留问题，续读时主动提起 |
| note_status | 是 | `NONE` / `INFORMAL`（粗读或非正式记录）/ `DRAFT`（正式 7+1 草稿）/ `CONFIRMED`（正式确认）/ `REVISING`（重读修订） |
| last_updated | 是 | 该篇最近一次状态变化日期 |

> `note_status` 不得与 `progress_status` 矛盾：例如不得出现 `progress_status: READING` 却 `note_status: CONFIRMED`（若 `CONFIRMED` 指正式 7+1 精读笔记）。

写入纪律：
- **状态一变就写回**，不攒到最后。
- 切换 `current_article` 时，仅新建/指向目标篇目段，**不动**其他篇目段。
- 已完成篇目（含 `NOTE_CONFIRMED`）重读时，新理解以 revision 追加，**不覆盖**首读笔记。
- 若环境提供长期记忆写入能力，额外同步一行摘要：`[S] 毛选精读进度 <日期>：<篇目> <状态>`。

---

## 四、断点续读与篇目切换

用户说"继续昨天的《实践论》""接着读""上次读到哪了"时：

1. 读进度文件，取 `current_article` 指向篇目的 progress_status / session_state / last_anchor / questions_open；若用户指定了篇目（如"继续《实践论》"），以指定篇目为准。
2. 用**一两句话**接上上下文，例如：
   > 上次你读到第二次飞跃（"认识的能动作用……"附近），还留着一个问题：真理的检验标准怎么避免循环论证。要先解决这个，还是接着往下读？
3. **不重新输出完整背景框架。**
4. 若状态为 `SOURCE_FINISHED` 或之后，直接进入相应阶段。

**篇目切换（交错阅读）**：用户说"今天先读《矛盾论》"时——
- 置 `current_article: 矛盾论`；
- 从《矛盾论》自身状态继续；
- 《实践论》的锚点与状态**原样保留**，不重置、不降级。
之后用户说"继续《实践论》"，恢复其原 last_anchor，而非重新开始。

---

## 五、状态读取失败的保护

读取持久状态（progress.md / 知识库）出错或读不到时，**不得**直接当作 `NOT_STARTED` 并覆盖已有记录。按以下顺序处理：

1. 读取持久状态（progress.md 或相关知识库）。
2. 失败？→ 检查**当前会话上下文**（本轮对话里有没有已谈及的篇目与进度）。
3. → 检查**可用长期记忆 / 知识库**是否已存有该篇进度摘要。
4. 仍无法可靠恢复 → **明确告诉用户"当前无法可靠确认历史进度"**，并询问从哪篇继续；不假设从第 1 篇开始、不静默清零。
5. 在用户确认前，**禁止覆盖已有持久进度**。写入任何状态前，先确认目标文件不是"因读取失败而误判为空"。

原则：**读取失败 ≠ 从未阅读。** 一次文件权限、路径或工具错误，不应把长期记录清零。
