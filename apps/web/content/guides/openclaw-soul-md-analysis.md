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
