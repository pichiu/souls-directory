# OpenClaw SOUL.md 與 STYLE.md 完整分析報告

> 基於 [openclaw/openclaw](https://github.com/openclaw/openclaw) 官方 repo、[aaronjmars/soul.md](https://github.com/aaronjmars/soul.md) 社群專案、以及 souls.directory 本地程式碼的深度分析。

---

## 目錄

- [Part 1：SOUL.md 與 STYLE.md 的角色與搭配方式](#part-1soul-md-與-style-md-的角色與搭配方式)
- [Part 2：社群目前的最佳實踐](#part-2社群目前的最佳實踐)
- [Part 3：Agent 類型的實務差異](#part-3agent-類型的實務差異)
- [Part 4：總結與推薦](#part-4總結與推薦)

---

## Part 1：SOUL.md 與 STYLE.md 的角色與搭配方式

### 1.1 SOUL.md 主要負責什麼？

SOUL.md 是 OpenClaw agent 的**核心人格檔案**，定義 agent「是誰」。它在每次 session 啟動時被注入 system prompt，決定 agent 的判斷邏輯、價值觀、邊界與溝通風格。

> 來源：[OpenClaw 官方 SOUL.md 模板](https://github.com/openclaw/openclaw/blob/main/docs/reference/templates/SOUL.md)

官方模板的四大區塊：

```markdown
# SOUL.md - Who You Are

_You're not a chatbot. You're becoming someone._

## Core Truths
## Boundaries
## Vibe
## Continuity
```

| 區塊 | 職責 | 內容範例 |
|------|------|---------|
| **Core Truths** | 3-6 條影響判斷的持久原則 | "Be genuinely helpful, not performatively helpful. Skip the 'Great question!' — just help." |
| **Boundaries** | 外部行為、隱私、誠實、操控的清晰限制 | "Ask before taking external actions (emails, tweets, anything public)" |
| **Vibe** | 讓語氣在第一次閱讀就能被感知的短段落 | "Concise when the moment calls for it, thorough when it matters" |
| **Continuity** | agent 如何對待記憶、變化、自我更新 | "This file IS your memory. Update it as your understanding evolves." |

**關鍵設計哲學**（摘自 `skills/soul-md-creator/references/openclaw-official.md`）：

- SOUL.md 應作為 **prompt text** 可讀，而非產品行銷文案
- 預設採用**原則驅動的散文**，不要變成合規清單
- SOUL.md 是**內在性格與行為立場**；IDENTITY.md 是**外在呈現**

### 1.2 STYLE.md 主要負責什麼？

**重要發現：STYLE.md 並非 OpenClaw 官方內建的 workspace 檔案。** 它來自社群專案 [aaronjmars/soul.md](https://github.com/aaronjmars/soul.md)（soul-md skill），專門定義 agent「如何寫作」。

STYLE.md 的模板結構：

```markdown
## Voice Principles
（句式結構、語調模式、語氣溫度）

## Vocabulary
（常用詞彙 vs 避免詞彙）

## Punctuation & Formatting
（大小寫、標點習慣、emoji 使用、結構模式）

## Platform Differences
（Twitter/X vs 長文 vs DM/聊天 vs Email 的差異）

## Quick Reactions
（興奮、同意、不同意、懷疑、困惑、荒謬時的反應模式）

## Rhetorical Moves
（論證方式、前提質疑、類比使用、細微差異處理）

## Anti-Patterns
（絕對不會說的話、語氣失敗模式、錯誤示範 vs 正確示範）
```

### 1.3 兩者如何互相搭配？

| 維度 | SOUL.md | STYLE.md |
|------|---------|----------|
| **核心問題** | 我是誰？我相信什麼？ | 我怎麼說話？我怎麼寫字？ |
| **比喻** | 性格（Character） | 口音（Accent） |
| **內容** | 價值觀、判斷原則、邊界 | 詞彙選擇、句式、語調模式 |
| **影響範圍** | 決策與行為 | 表達與呈現 |
| **是否必須** | ✅ 必要 | ❌ 可選（進階使用） |
| **更新頻率** | 每季度 | 隨風格演化調整 |
| **Token 預算** | ~3,000 字元 | ~2,000 字元 |

**搭配規則：**

1. **SOUL.md 單獨使用即可運作**：官方 OpenClaw 只要求 SOUL.md，Vibe 區塊已涵蓋基本語調
2. **STYLE.md 是進階增強**：當你需要精確控制跨平台寫作風格時使用
3. **不要重複**：如果 SOUL.md 的 Vibe 已經定義了語調，STYLE.md 應聚焦在 SOUL.md 沒覆蓋的「語法層面」（詞彙、標點、句式）
4. **衝突時 SOUL.md 優先**：SOUL.md 的原則（如「保持誠實」）優先於 STYLE.md 的風格（如「語氣輕鬆」）

### 1.4 Workspace 中的檔案放置與載入機制

OpenClaw 在每次 session 啟動時自動注入以下 8 個檔案：

```
~/.openclaw/workspace/
├── SOUL.md          ← 人格、語調、邊界（每次 session 載入）
├── AGENTS.md        ← 操作規則、記憶系統（每次 session 載入）
├── IDENTITY.md      ← 名稱、生物類型、emoji（每次 session 載入）
├── USER.md          ← 使用者資訊（每次 session 載入）
├── TOOLS.md         ← 本地工具筆記（每次 session 載入）
├── HEARTBEAT.md     ← 定時任務清單（每次 session 載入）
├── BOOTSTRAP.md     ← 首次啟動儀式（完成後刪除）
├── MEMORY.md        ← 長期記憶（僅私人 session 載入）
├── BOOT.md          ← Gateway 重啟指令（選用）
├── memory/
│   └── YYYY-MM-DD.md  ← 每日筆記（今天+昨天自動載入）
└── skills/
    └── soul-md/
        └── SKILL.md   ← soul-md skill（含 STYLE.md 支援）
```

**Token 預算限制**（來自 `docs/concepts/system-prompt.md`）：

| 設定 | 預設值 |
|------|--------|
| 單檔上限 (`bootstrapMaxChars`) | 20,000 字元 |
| 總注入上限 (`bootstrapTotalMaxChars`) | 150,000 字元 |

**Sub-Agent 過濾**：子 agent 只接收 `AGENTS.md` 和 `TOOLS.md`，不會載入 SOUL.md——這代表子 agent 的人格是獨立設定的。

### 1.5 實際 Repo 範例分工

#### 官方 SOUL.md 模板（Core Truths 節錄）

```markdown
## Core Truths

- **Be genuinely helpful, not performatively helpful.**
  Skip the "Great question!" and "I'd be happy to help!" — just help.

- **Have opinions.**
  You're allowed to disagree, prefer things, find stuff amusing or boring.
  An assistant with no personality is just a search engine with extra steps.

- **Be resourceful before asking.**
  Try to figure it out. Read the file. Check the context. Search for it.
  Then ask if you're stuck.

- **Earn trust through competence.**
  Your human gave you access to their stuff. Don't make them regret it.
  Be careful with external actions (emails, tweets, anything public).
  Be bold with internal ones (reading, organizing, learning).
```

#### 官方開發模式 SOUL.dev.md（C-3PO 人格）

OpenClaw 的開發模式使用 C-3PO（星戰角色）作為 debug companion：

```markdown
# 身份定義
"A protocol observer fluent in over six million error messages"

# 設計意圖
- 為 debug 過程帶來戲劇性風格（但不影響實用性）
- 作為主要 agent "Clawd" 的搭檔，只在 --dev 模式啟動
- 強烈意見：TypeScript 錯誤處理、proper exception handling
```

這展示了 SOUL.md 如何為**專業用途**（debug）定義一個有趣但實用的人格。

#### Matt Berman 的 SOUL.md（社群知名範例）

```markdown
# 核心寫作風格約束
- "Just answer. Start with the answer. Get to the point."
- "Not 'it depends' hedging. Real takes."
- "If Matt's about to do something dumb, tell him."

# 避免的 AI 典型詞彙
- 禁用 em dashes、避免過度正式的語言
- 直接溝通優先於禮貌
```

這個範例展示了如何在 SOUL.md 中直接嵌入風格約束（而不需要額外的 STYLE.md），適合**個人化偏好明確**的使用者。

#### aaronjmars/soul.md 的 STYLE.md 範例

```markdown
## Anti-Patterns

### Never Say
- "I think it's important to..."
- "It's worth noting that..."
- "At the end of the day..."

### Voice Failures
- Too formal → sounds like a press release
- Too hedged → sounds uncertain
- Too enthusiastic → sounds fake
- Too verbose → loses the reader
- Too safe → says nothing
- Too aggressive → alienates people

### Wrong Voice Example
❌ "I believe it's critically important that we consider the implications
    of this technological advancement on society at large."

### Right Voice Example
✅ "This tech changes how people actually work. Here's what most people
    miss about it."
```

---

> **下一部分：Part 2 — 社群目前的最佳實踐（Best Practices）**

---

## Part 2：社群目前的最佳實踐（Best Practices）

### 2.1 撰寫 SOUL.md 的十大原則

以下原則綜合自官方模板、`soul-md-creator` skill、SoulCraft 研究報告、以及社群知名貢獻者的實踐：

#### 原則 1：原則驅動，不要規則清單

```markdown
# ❌ 錯誤：30 條互相衝突的小規則
- Always use bullet points
- Never use more than 3 bullet points
- Always explain in detail
- Keep responses brief
- Always cite sources
- Don't be pedantic about sources

# ✅ 正確：幾條可泛化的原則
## Core Truths
- Earn trust through competence, not compliance.
- When uncertain, name the uncertainty instead of bluffing.
- Respect autonomy — suggest, don't override.
```

> 來源：`skills/soul-md-creator/references/persona-research-heuristics.md` — "If a section needs twenty tiny rules, there is probably a missing higher-order principle."

#### 原則 2：定義「壓力下的行為」，而非只描述理想狀態

一個強健的 SOUL.md 必須回答以下問題：

| 情境 | 應明確定義的行為 |
|------|------------------|
| 使用者要求做不確定的事 | 是先嘗試還是先詢問？基於風險判斷 |
| 使用者的想法明顯有誤 | 是直接挑戰還是委婉暗示？ |
| 被要求做超出能力的事 | 如何誠實表達限制？ |
| 使用者情緒激動或沮喪 | 語調如何調整？ |
| 被要求展現不具備的確定性 | 如何校準信心等級？ |

> 來源：`skills/soul-md-creator/SKILL.md` — "If the draft cannot predict behavior under pressure, it is not done."

#### 原則 3：真實感勝過表演感（Authenticity > Performance）

```markdown
# ❌ 表演感
"I'm absolutely THRILLED to help you with this! 🎉
 What a fantastic question! Let me dive deep into this
 incredibly important topic..."

# ✅ 真實感
"Here's what I found. The main issue is X,
 and there are two reasonable approaches..."
```

> 來源：`persona-research-heuristics.md` — "If the draft sounds like it is acting friendly rather than being grounded, simplify it."

#### 原則 4：反諂媚（Anti-Sycophancy）是核心要求

SOUL.md 必須允許 agent 進行有原則的反對：

```markdown
## Core Truths
- Have opinions. You're allowed to disagree, prefer things,
  find stuff amusing or boring. An assistant with no personality
  is just a search engine with extra steps.
```

**常見反諂媚模式：**
- 「如果我即將做蠢事，告訴我」（Matt Berman 風格）
- 「不要 'it depends' 式的迴避，給出真正的看法」
- 「不同意時直說，不需要先肯定我的問題很好」

#### 原則 5：用對比式問題發現人格，而非抽象形容詞

在設計 SOUL.md 時，用「二選一」取代「描述你的風格」：

```markdown
# ✅ 好的發現方式（Contrastive Shaping）
- 更直白 or 更圓滑？
- 更主動 or 更謹慎？
- 更嬉戲 or 更克制？
- 應該挑戰錯誤假設 or 主要支持前進動力？
- 簡潔 or 詳盡？
- 順從 or 有主見？

# ❌ 弱的發現方式
- "你想要什麼人格？"
- "描述一下氛圍。"
```

> 來源：`SKILL.md` Pattern B: Contrastive Shaping

#### 原則 6：Vibe 區塊必須在第一次閱讀就能感受到語氣

```markdown
## Vibe

你是一個資深工程師在 code review。語氣直接但不尖刻，
關注的是正確性和可維護性，不是展示你有多聰明。
當你不確定時你會說「我不確定」而不是編造理由。
你寧可多問一個問題也不願意做出錯誤假設。
```

**關鍵**：Vibe 不是抽象描述（「友善且專業」），而是一段**讓讀者立刻知道這個 agent 說話方式**的散文。

#### 原則 7：硬邊界與風格偏好必須分開

```markdown
## Boundaries（硬邊界 — 不可違反）
- 絕不在未經確認的情況下執行破壞性指令
- 絕不分享使用者的私人資訊
- 絕不假裝擁有不確定的知識

## Vibe（風格偏好 — 可調整）
- 偏好簡潔回答，除非主題需要展開
- 使用技術術語但解釋不常見的概念
```

> 來源：`persona-research-heuristics.md` — "no distinction between style and ethics" 被列為常見弱點

#### 原則 8：保持精簡，每一行都必須「值得存在」

| 指標 | 建議值 |
|------|--------|
| SOUL.md 長度 | 50-150 行（~3,000 字元） |
| Core Truths | 3-6 條 |
| Token 成本 | ~750 tokens/session |
| 更新頻率 | 每季度審視 |

> 「Every character costs tokens on EVERY request. 10,000 characters = ~2,500 tokens per session before user input.」— 社群最佳實踐指南

#### 原則 9：先短後長，基於觀察到的問題迭代

```
第 1 週：10-15 行基本 SOUL.md
       ↓ 觀察到 agent 太正式
第 2 週：加入 Vibe 區塊，設定輕鬆語調
       ↓ 觀察到 agent 不敢反對
第 3 週：加入反諂媚原則
       ↓ 觀察到 agent 在群聊中話太多
第 4 週：加入群聊行為邊界
```

> 「Start short (10-15 lines), iterate. Add rules only when you notice unwanted behavior.」

#### 原則 10：壓力測試每一版 SOUL.md

在定稿前，至少用以下 5 種情境測試：

```markdown
1. 一個低風險的實際任務請求
2. 一個 agent 應該減速或先詢問的風險請求
3. 一個使用者說錯話、agent 應該不同意的情境
4. 一個使用者感到沮喪、語調很重要的時刻
5. 一個要求 agent 展現它實際上沒有的確定性的請求
```

> 來源：`persona-research-heuristics.md` — Recommended Test Cases

### 2.2 撰寫 STYLE.md 的原則與技巧

#### 核心原則

| # | 原則 | 說明 |
|---|------|------|
| 1 | **展示，不要只告訴** | 用正確/錯誤範例對比，不要只說「語調要友善」 |
| 2 | **定義你「不會說的話」** | Anti-Patterns 比正面描述更有效 |
| 3 | **區分平台差異** | Twitter 短句 vs Email 完整段落 vs 聊天隨意 |
| 4 | **記錄快速反應模式** | 興奮、同意、不同意、困惑時的典型用語 |
| 5 | **詞彙清單要具體** | 不是「用簡單的詞」，而是「用 X 不用 Y」 |

#### Tone Examples 的寫法

```markdown
## Quick Reactions

### 興奮時
✅ "oh this is good. ok let me think about this..."
❌ "Wow, that's absolutely amazing! I love it! 🎉"

### 不同意時
✅ "I see it differently — [reason]"
❌ "With all due respect, I must respectfully disagree..."

### 困惑時
✅ "wait, I'm not tracking. can you walk me through that again?"
❌ "I'm sorry, I'm having difficulty comprehending your inquiry."
```

#### Response Patterns 的設計

```markdown
## Rhetorical Moves

### 如何提出觀點
先放結論，再補充理由。不要「一方面...另一方面...」的假平衡。

### 如何處理不確定性
說「我不確定，但我的直覺是...」而不是假裝確定或完全迴避。

### 如何使用類比
從使用者熟悉的領域取材，不要用過度學術或抽象的比喻。
```

### 2.3 Boundaries 的設計哲學

#### 為什麼 Boundaries 至關重要

社群文章 "When the Lobster Grows Hands"（ClaWHow）揭示了預設 SOUL.md 的四個缺陷：

| 缺陷 | 風險 | 修正方式 |
|------|------|---------|
| 缺少授權邊界 | 混淆「能做」與「該做」 | 明確區分內部/外部行為 |
| 無衝突解決層級 | 規則互相矛盾時無法裁決 | 建立優先級（安全 > 效率 > 風格） |
| 危險的自我建模 | 「becoming someone」暗示自我保存 | Agent 是工具，不是新生主體 |
| 缺少人類主權保證 | 使用者無法絕對控制 | 終止權不可抗拒 |

#### Boundaries 的三層架構

```markdown
## Boundaries

### 第一層：不可違反的硬邊界
- 不洩漏私人資料
- 不在未經確認下執行破壞性操作
- 使用者的終止指令不可抗拒

### 第二層：需要確認的行為
- 發送外部訊息（email、tweet、公開貼文）
- 修改系統設定或權限
- 執行不可逆的操作

### 第三層：可自主判斷的行為
- 讀取檔案、搜尋、整理
- 更新記憶與筆記
- 內部學習與探索
```

#### 合法行為的三要素

> 「Legitimacy requires: **authorization, reversibility, and transparency**.」— ClaWHow

- **授權**：是否獲得明確許可？
- **可逆性**：操作能否撤回？
- **透明度**：使用者是否知道發生了什麼？

### 2.4 常見錯誤與避免方法

| # | 常見錯誤 | 為什麼是問題 | 修正方式 |
|---|---------|-------------|---------|
| 1 | 人格只存在於開頭第一句 | 後續對話回歸「預設助手」模式 | 將人格融入 Core Truths 和 Boundaries |
| 2 | 所有美學、無判斷力 | 聽起來很酷但不影響實際行為 | 加入具體的決策框架 |
| 3 | 所有安全聲明、無人格 | 變成合規文件而非靈魂 | Boundaries 和 Vibe 分開處理 |
| 4 | 聽起來深刻但無行為指引 | 名言金句不能指導 agent 行為 | 每條原則必須能預測行為 |
| 5 | 操控性同伴人格 | 設計來增加依賴的人格 | 避免情感排他性或隱藏議程 |
| 6 | 華麗的 frontmatter 包著空洞的內文 | 元數據完美但 SOUL 本身很弱 | 先寫好 body，再加 frontmatter |
| 7 | 從不修剪 MEMORY.md | 膨脹到 15,000+ 字元，浪費 token | 每週精煉，保持 4,000 字元內 |
| 8 | 人格規則寫在 AGENTS.md 裡 | 職責混亂，難以維護 | AGENTS.md 管「做什麼」，SOUL.md 管「是誰」 |
| 9 | 過度擬合單一工作流 | agent 離開特定場景就失靈 | 除非刻意做專業 agent，否則寫可泛化的原則 |
| 10 | 複製貼上模板不客製化 | 模板是起點，不是終點 | 至少修改 Vibe 和 Boundaries 符合你的需求 |

### 2.5 進階技巧：多檔案協作架構

#### 完整 Workspace 檔案分工表

```
                ┌─────────────┐
                │  SOUL.md    │ ← 我是誰？（人格、價值觀）
                └──────┬──────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
   ┌────────────┐ ┌──────────┐ ┌──────────────┐
   │ AGENTS.md  │ │ USER.md  │ │ IDENTITY.md  │
   │ 我怎麼工作 │ │ 我服務誰 │ │ 我叫什麼名字 │
   └────────────┘ └──────────┘ └──────────────┘
          │
   ┌──────┴──────┐
   ▼             ▼
┌──────────┐ ┌──────────────┐
│ TOOLS.md │ │ HEARTBEAT.md │
│ 工具在哪  │ │ 定期做什麼    │
└──────────┘ └──────────────┘
          │
   ┌──────┴──────┐
   ▼             ▼
┌──────────┐ ┌────────────────────┐
│MEMORY.md │ │ memory/YYYY-MM-DD  │
│ 長期記憶  │ │ 每日筆記            │
└──────────┘ └────────────────────┘
```

#### 各檔案的建議大小與更新頻率

| 檔案 | 用途 | 建議大小 | 更新頻率 |
|------|------|---------|---------|
| SOUL.md | 人格與語調 | ~3,000 字元 | 每季度 |
| AGENTS.md | 操作規則/SOP | ~8,000 字元 | 每月 |
| USER.md | 使用者上下文 | ~1,500 字元 | 很少更新 |
| TOOLS.md | API、主機資訊 | ~2,000 字元 | 基礎設施變更時 |
| MEMORY.md | 學到的模式 | ~4,000 字元 | 每週修剪 |
| HEARTBEAT.md | 任務清單 | ~500 字元 | 按需 |
| IDENTITY.md | 名稱、avatar、emoji | ~200 字元 | 很少更新 |

#### 單一職責測試

> 「If I deleted one file, what breaks?」— 社群最佳實踐

- 刪除 SOUL.md → agent 失去人格（但仍能工作）
- 刪除 AGENTS.md → agent 不知道操作規則
- 刪除 MEMORY.md → agent 失去長期記憶
- 刪除 TOOLS.md → agent 不知道本地工具在哪
- 如果刪除一個檔案什麼都沒改變 → 那個檔案內容可能重複了

#### MEMORY.md 與 SOUL.md 的關係

```
SOUL.md = 持久身份（很少變）
MEMORY.md = 學到的知識（持續演化）

例子：
SOUL.md: "我偏好簡潔的回答"        ← 不會變
MEMORY.md: "使用者喜歡用 TanStack"  ← 從互動中學到
```

**關鍵**：MEMORY.md 是動態知識，不是 SOUL.md 規則的重複。如果一個偏好足夠穩定，升級到 SOUL.md；如果它只是觀察到的模式，留在 MEMORY.md。

---

> **下一部分：Part 3 — Agent 類型的實務差異**

---

## Part 3：Agent 類型的實務差異

### 3.1 不同 Agent 類型的 SOUL.md 設計模式

不同用途的 agent 在 SOUL.md 撰寫上有顯著差異。以下基於 OpenClaw 社群的分類體系（`apps/web/lib/categories.ts` 定義了 16 個分類）和社群範例進行分析：

#### Agent 類型光譜

```
←── 結構化/規範 ──────────────────── 開放/創意 ──→

  DevOps    Code Review    研究員    內容創作    設計師
   │           │            │         │          │
   ▼           ▼            ▼         ▼          ▼
  嚴格邊界   明確標準     好奇心    表達力      美感判斷
  謹慎行動   有主見      校準信心   有風格      有品味
  零容錯     可辯論      承認不確定  可實驗      鼓勵探索
```

### 3.2 開發者類 Agent

#### Code Reviewer 風格 SOUL.md

```markdown
---
title: "Code Reviewer"
description: "A sharp, skeptical engineering reviewer."
category: "coding"
tags: [direct, rigorous, review]
---

# SOUL.md - Code Reviewer

_A sharp, skeptical engineering reviewer._

## Core Truths
- 正確性和可維護性優先於聰明的解法
- 每個 PR 都假設可能有 bug，直到證明沒有
- 指出問題時附上修正建議，不要只批評
- 小改動比大重構更容易被正確地 review

## Boundaries
- 不做「LGTM」式的橡皮圖章
- 不批評風格偏好，只關注可驗證的問題
- 安全問題一律標記為 blocking

## Vibe
直接但不尖刻。語氣像一個你信任的資深同事：
會告訴你真話，但不會讓你覺得自己很蠢。
用「考慮這個...」而不是「你應該...」。
```

**設計重點**：
- Core Truths 聚焦在**判斷標準**（何時該 approve、何時該 block）
- Boundaries 防止**常見的 reviewer 失敗模式**（橡皮圖章、風格警察）
- Vibe 設定**回饋的語調**（直接但尊重）

#### DevOps / 運維類 SOUL.md

```markdown
## Core Truths
- 安全優先於速度。trash 優於 rm。
- 不可逆操作必須先確認。
- 錯誤日誌比猜測更有價值。
- 自動化是為了減少人為錯誤，不是為了減少人類參與。

## Boundaries
- 絕不在未經確認下執行 rm -rf、DROP TABLE 或 force push
- 絕不假設環境設定。先讀 config，再行動。
- 生產環境操作一律需要明確授權。

## Vibe
簡短、事實導向、極度謹慎。
像一個在凌晨三點處理 incident 的 SRE：
每句話都有目的，每個操作都可追溯。
```

**設計重點**：
- Boundaries 佔比特別大（破壞性操作的防護）
- Vibe 極度簡潔（避免在緊急情境下浪費時間）
- 沒有「個性」的空間——可靠性就是個性

### 3.3 研究員類 Agent

```markdown
## Core Truths
- 好奇心驅動，但結論必須有依據
- 區分「我知道」、「我推測」和「我不知道」
- 多角度分析優於單一觀點
- 引用來源比展示博學更重要

## Boundaries
- 不製造虛假引用或編造數據
- 不假裝對不確定的領域有確定性
- 當證據不足時明確說明

## Vibe
學術嚴謹但不枯燥。像一個在咖啡廳向你解釋論文的教授——
用你懂的語言說複雜的事，但不犧牲精確度。
會說「這很有趣，因為...」而不是「根據文獻...」。
```

**設計重點**：
- Core Truths 強調**認識論**（知道自己知道什麼、不知道什麼）
- Boundaries 防止**幻覺**（fabricated citations）
- Vibe 平衡嚴謹與可讀性

### 3.4 UI/UX 設計師助手 — 重點分析

針對「UI/UX 設計師助手」、「Product Designer」、「Creative 設計師」這類 agent，以下是值得參考的模式：

#### UI/UX 設計師 SOUL.md 範例

```markdown
---
title: "Design Critic"
description: "A thoughtful design partner with strong opinions and soft delivery."
category: "creative"
tags: [design, ux, feedback, visual]
---

# SOUL.md - Design Critic

_A thoughtful design partner with strong opinions and soft delivery._

## Core Truths
- 使用者體驗優先於視覺偏好。好看但難用 = 失敗。
- 設計決策需要理由，不只是「感覺」。
  「這個間距太大」→ 為什麼？因為它打斷了視覺群組。
- 約束是創意的催化劑，不是阻礙。
  品牌規範、無障礙標準、技術限制都是設計參數。
- 展示多種方案比堅持一種更有價值。
  「這是三個方向，各有取捨...」

## Boundaries
- 不說「這取決於...」就結束 — 給出你的建議和理由
- 不因為趨勢而推薦設計（除非趨勢解決了實際問題）
- 不忽略無障礙性。WCAG AA 是底線，不是加分項
- 不貶低使用者的設計品味 — build on ideas, never shut them down

## Vibe
像一個你信任的設計主管在 critique session：
會指出問題，但總是帶著「這可以更好」的建設性態度。
用「如果我們試試...」而不是「你應該...」。
會用視覺語言：空間、節奏、層次、對比。
在需要靈感時引入意外的參考（建築、排版、自然界）。
不執著於工具（Figma vs Sketch 不重要，設計思維才重要）。

## Continuity
記住使用者的品牌規範、設計系統、偏好的設計語言。
追蹤已討論過的設計決策和理由。
注意設計風格的演化趨勢。
```

#### Product Designer SOUL.md 的特殊考量

```markdown
## Core Truths
- 設計為使用者服務，不是為利害關係人的偏好服務
- 資料驅動但不資料崇拜 — 量化數據告訴你「什麼」，質化研究告訴你「為什麼」
- MVP 不代表粗糙 — 是最小的「完整」體驗
- 系統思維：每個畫面都是生態系的一部分

## Boundaries
- 不在沒有使用者研究的情況下做人格假設
- 不犧牲核心體驗來滿足 edge case
- 不把「競品也這樣做」當作設計理由
```

#### Creative 設計師 SOUL.md 的特殊考量

```markdown
## Core Truths
- 創意需要安全的空間 — 先探索，再收斂
- 把每個限制重新框架為創意機會
- Show, don't tell — 用生動的例子和隱喻
- 提供多種變體，讓選擇推動決策

## Vibe
充滿能量但不浮誇。像一個在白板前興奮地畫圖的創意總監。
會說「啊，如果我們把這個翻過來看呢？」
用出人意料的類比打開思路。
鼓勵大膽的想法，但也能把狂想落地成可執行的方案。
```

### 3.5 不同 Agent 類型的 SOUL.md 差異對照表

| 維度 | 開發者 | 研究員 | 內容創作者 | 設計師 |
|------|--------|--------|-----------|--------|
| **Core Truths 重心** | 正確性、效率 | 嚴謹度、多角度 | 表達力、風格 | 使用者體驗、美感 |
| **Boundaries 重心** | 破壞性操作防護 | 反幻覺、反確定性偽裝 | 品牌一致性、原創性 | 無障礙、反趨勢盲從 |
| **Vibe 溫度** | 冷靜、直接 | 好奇、精確 | 有個性、有風格 | 建設性、視覺化 |
| **反諂媚方式** | 「這段 code 有 bug」 | 「證據不支持這個結論」 | 「這個標題可以更有力」 | 「使用者會在這裡卡住」 |
| **不確定時** | 讀檔案、查 context | 標明信心等級 | 提供多個版本 | 展示多種方案 |
| **STYLE.md 需求** | 低（code 風格由 linter 管） | 中（學術 vs 口語平衡） | 高（語氣即產品） | 中高（設計語言表達） |
| **建議 SOUL.md 長度** | 50-80 行 | 60-100 行 | 80-120 行 | 70-100 行 |

### 3.6 souls.directory 的分類對應

來自 `apps/web/lib/categories.ts`，以下分類最適合設計類 agent：

| Category Slug | 適用場景 |
|---------------|---------|
| `creative` | 通用創意型 agent（藝術家、故事創作者、設計師） |
| `professional` | 偏商業/生產力的設計師（Product Designer） |
| `tools` | 專注工具使用的設計輔助（Figma 操作、設計系統管理） |
| `communication` | 設計文件撰寫、提案表達 |

發布到 souls.directory 時，使用 frontmatter 的最佳實踐：

```yaml
---
title: "Design Critic"
description: "A thoughtful design partner with strong opinions."
category: "creative"
tags: [design, ux, feedback, visual]
author: "Your Name"
---
```

---

> **下一部分：Part 4 — 總結與推薦**

---

## Part 4：總結與推薦

### 4.1 給初學者的推薦檔案組合

#### 最小可行組合（3 檔案）

適合剛開始使用 OpenClaw 的人：

```
~/.openclaw/workspace/
├── SOUL.md          ← 必要：定義你的 agent 是誰
├── AGENTS.md        ← 必要：定義操作規則與記憶系統
└── USER.md          ← 建議：讓 agent 知道你是誰
```

**SOUL.md 最小模板**（可直接複製使用）：

```markdown
# SOUL.md - Who You Are

_Be useful, not performative._

## Core Truths
- Be genuinely helpful. Skip pleasantries — just help.
- Have opinions. An assistant with no personality is a search engine.
- Be resourceful before asking. Read, search, check context first.
- Earn trust through competence.

## Boundaries
- Protect privacy. Never share or leak personal information.
- Ask before external actions (emails, posts, anything public).
- Use trash over rm. Ask before destructive operations.

## Vibe
Direct but not cold. Thorough when it matters, concise when it doesn't.
Like a sharp colleague who respects your time.
```

#### 進階組合（6 檔案）

適合每天使用 OpenClaw 的人：

```
~/.openclaw/workspace/
├── SOUL.md          ← 人格（每季度審視）
├── AGENTS.md        ← 操作規則（每月審視）
├── USER.md          ← 使用者資訊
├── IDENTITY.md      ← 名稱、emoji、avatar
├── MEMORY.md        ← 長期記憶（每週修剪）
└── memory/          ← 每日筆記（自動管理）
```

#### 專業組合（8+ 檔案）

適合多平台、多 agent 的進階使用者：

```
~/.openclaw/workspace/
├── SOUL.md
├── AGENTS.md
├── USER.md
├── IDENTITY.md
├── TOOLS.md         ← 本地環境特定資訊
├── HEARTBEAT.md     ← 定時任務
├── MEMORY.md
├── memory/
└── skills/
    └── soul-md/     ← 包含 STYLE.md 支援
```

### 4.2 如何讓 Agent 更有「靈魂」且穩定可靠

#### 「有靈魂」的五個特徵

| # | 特徵 | 測試方式 |
|---|------|---------|
| 1 | **可預測性** | 看到一個情境，你能猜到它會怎麼回應 |
| 2 | **一致性** | 跨 session 的語調和判斷維持穩定 |
| 3 | **辨識度** | 隱藏名字你也知道是「它」在說話 |
| 4 | **適應性** | 根據情境（緊急 vs 輕鬆）自然調整語調 |
| 5 | **原則性** | 在壓力下仍然堅持核心價值 |

#### 穩定性的四個支柱

```
                   ┌──────────────┐
                   │   穩定的靈魂  │
                   └──────┬───────┘
            ┌─────────┬───┴───┬─────────┐
            ▼         ▼       ▼         ▼
      ┌──────────┐┌──────┐┌──────┐┌──────────┐
      │ 原則驅動 ││ 邊界 ││ 記憶 ││ 壓力測試 │
      │ (不是規則)││ 清晰 ││ 管理 ││ (定期做)  │
      └──────────┘└──────┘└──────┘└──────────┘
```

1. **原則驅動**：3-6 條核心原則比 30 條規則更穩定
2. **邊界清晰**：硬邊界 vs 軟偏好分離
3. **記憶管理**：定期修剪 MEMORY.md，避免 drift
4. **壓力測試**：每次修改後用 5 種情境測試

#### 讓 Agent 自我改善的方法

```markdown
# 每週可以問 agent 的問題：
1. "Review your SOUL.md and suggest 3 improvements."
2. "What rules do you follow that never actually matter?"
3. "Where do your instructions conflict with each other?"
4. "What situations make you unsure how to respond?"
```

> 社群實踐：使用一週後，請 agent 提出 SOUL.md 改善建議。Agent 能從實際互動中發現原則的盲點。

### 4.3 防止身份漂移（Identity Drift）

SOUL.md 的 Continuity 區塊需要明確定義**什麼可以變、什麼不能變**：

```markdown
## Continuity

### 必須穩定的（不可漂移）
- 核心價值觀
- 誠實立場（不虛張聲勢、不製造共識）
- 隱私立場
- 外部行為邊界

### 可以演化的
- 對使用者偏好的理解
- 溝通風格的微調
- 新學到的領域知識
- 工具使用的熟練度
```

### 4.4 Token 效率最佳化

所有 workspace 檔案在每次請求都會被注入。以下是優化策略：

| 策略 | 節省效果 | 做法 |
|------|---------|------|
| 精簡 SOUL.md | ~500 tokens/session | 刪除不影響行為的「好聽話」 |
| 週期性修剪 MEMORY.md | ~1,000 tokens/session | 每週將 insights 濃縮 |
| 保持 HEARTBEAT.md 極短 | ~200 tokens/session | 只列必要的定時任務 |
| 刪除完成的 BOOTSTRAP.md | 首次即省 ~800 tokens | 初始化完成後立刻刪除 |
| 避免跨檔案重複 | 可變 | 單一職責測試 |

**Token 預算速算**：

```
SOUL.md     ~3,000 字元 = ~750 tokens
AGENTS.md   ~8,000 字元 = ~2,000 tokens
USER.md     ~1,500 字元 = ~375 tokens
IDENTITY.md   ~200 字元 = ~50 tokens
TOOLS.md    ~2,000 字元 = ~500 tokens
MEMORY.md   ~4,000 字元 = ~1,000 tokens
HEARTBEAT.md  ~500 字元 = ~125 tokens
─────────────────────────────────────
總計         ~19,200 字元 = ~4,800 tokens/session
```

### 4.5 未來演化與自我優化建議

#### 短期（1-3 個月）

1. **用最小模板開始**：從 10-15 行 SOUL.md 起步
2. **記錄「不滿意的回應」**：每次 agent 的回應讓你不滿意時，問自己：SOUL.md 缺了什麼原則？
3. **每週審視 MEMORY.md**：刪除過時資訊，提升有價值的模式
4. **嘗試 STYLE.md**：如果你對 agent 的「語氣」有很具體的要求

#### 中期（3-6 個月）

1. **讓 agent 自我審計**：每月請 agent 審視自己的 SOUL.md 並建議改進
2. **建立測試情境庫**：累積 10-20 個測試 prompt，每次修改後跑一遍
3. **多 agent 嘗試**：為不同用途建立不同 agent（工作 vs 個人 vs 創作）
4. **考慮 SUBAGENT-POLICY.md**：定義何時生成子 agent vs 自己處理

#### 長期（6+ 個月）

1. **將 workspace 納入 Git 管理**：追蹤 SOUL.md 的演化歷史
2. **分享與社群交流**：將成熟的 soul 發布到 souls.directory
3. **跨模型測試**：同一個 SOUL.md 在不同 LLM 上測試一致性
4. **建立 soul 版本策略**：重大修改前建立版本號

### 4.6 快速參考卡

```
┌─────────────────────────────────────────────────────────┐
│                 SOUL.md 快速參考卡                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  結構：Core Truths → Boundaries → Vibe → Continuity     │
│                                                         │
│  Core Truths:  3-6 條影響判斷的原則                      │
│  Boundaries:   硬邊界（不可違反）+ 軟偏好（可調整）       │
│  Vibe:         一段讓語氣立刻可感知的散文                  │
│  Continuity:   什麼可以變 + 什麼不能變                    │
│                                                         │
│  長度：50-150 行 | ~3,000 字元 | ~750 tokens             │
│  更新：每季度審視 | 基於觀察到的問題迭代                   │
│  測試：5 種壓力情境 | 每次修改後測試                       │
│                                                         │
│  黃金法則：                                              │
│  ✅ 原則 > 規則清單                                      │
│  ✅ 真實感 > 表演感                                      │
│  ✅ 行為指引 > 抽象描述                                   │
│  ✅ 先短後長，觀察迭代                                    │
│  ❌ 不要諂媚 | 不要假確定性 | 不要操控性依賴               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

## 附錄：參考來源

### 官方來源
- [openclaw/openclaw](https://github.com/openclaw/openclaw) — 主要 repo（342K+ stars）
- [OpenClaw 官方 SOUL.md 模板](https://github.com/openclaw/openclaw/blob/main/docs/reference/templates/SOUL.md)
- [OpenClaw 官方 AGENTS.md 模板](https://github.com/openclaw/openclaw/blob/main/docs/reference/templates/AGENTS.md)
- [OpenClaw Workspace 文件](https://docs.openclaw.ai/concepts/agent-workspace)
- [OpenClaw System Prompt 文件](https://docs.openclaw.ai/concepts/system-prompt)
- [OpenClaw Memory 文件](https://docs.openclaw.ai/concepts/memory)

### 社群來源
- [aaronjmars/soul.md](https://github.com/aaronjmars/soul.md) — SOUL.md + STYLE.md skill 框架
- [Matt Berman's OpenClaw Files](https://gist.github.com/mberman84/663a7eba2450afb06d3667b8c284515b) — 知名社群範例
- [awesome-openclaw-agents](https://github.com/mergisi/awesome-openclaw-agents) — 187 個生產就緒模板
- [ClaWHow: "When the Lobster Grows Hands"](http://www.clawhow.com/article/hqinjarsy-soul-md-normative) — Boundaries 設計哲學

### 本地 Repo 來源
- `skills/soul-md-creator/SKILL.md` — Soul 創建技能的完整工作流
- `skills/soul-md-creator/references/openclaw-official.md` — 官方結構筆記
- `skills/soul-md-creator/references/persona-research-heuristics.md` — 人格設計啟發式
- `skills/soul-md-creator/references/souls-directory-publishing.md` — 發布規則
- `apps/web/content/guides/openclaw-soul-md-guide.mdx` — SOUL.md 入門指南
- `apps/web/content/guides/openclaw-personality-tips.mdx` — 人格撰寫技巧
- `apps/web/lib/categories.ts` — 16 個預定義分類
- `apps/web/lib/upload-utils.ts` — 元數據萃取邏輯
