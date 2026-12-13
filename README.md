# frontend-design-standards

給 AI coding agent 用的**前端設計規範 skill**：讓 AI 生的網站不要個個都一樣。

規則主體來自 Google Gemini 團隊開源的 [`gemini-frontend-design`](https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design)（Apache-2.0），本 repo 是它的整理版 + 一份可攜的 Hermes/Claude Code/Codex 通用 SKILL.md。

## 為什麼需要

每個模型都有自己的慣性，所以 AI 生的網頁會出現固定的「AI 味」。五個最常見：

1. **米色／奶白 ＋ 磚紅 terracotta** — 只要 prompt 出現「手作」「溫暖」「食物」，AI 就自動用。
2. **深灰底 ＋ 霓虹紫光** — 所謂的科技感。
3. **50/50 分割式 hero** — 左邊 H1＋段落＋按鈕＋底線連結＋分隔線＋底部 3-4 欄數據，右邊一個媒體框。
4. **標題上方的小 eyebrow／kicker 標籤** ＋ 裝飾性膠囊 badge ＋ hero 底部 3-4 欄 spec 條。
5. **按鈕牆 ＋ 卡片包卡片** ＋ 裝飾性 `01` / `02` 編號與假 `LIVE` 燈。

對應方向：先鎖定一個明確的視覺觀點（來自主題的真實材質、環境、受眾），讓 typography／比例／色彩／圖像／動態 承載整個體驗；交付前一定要**實際渲染截圖**自己看過。

## 內容

- `SKILL.md` — 規範本體（可直接放入 agent 的 skills 目錄）。含硬指標：最多 2 個字體家族、頁面本體最多 3 個字級（hero 與 navbar 品牌字不計）、body 行寬 `<= 65ch`、above-the-fold 不得小於 `13px`、transition `140-240ms`、WCAG AA `4.5:1`、hero 副標 `<= 25` 字、每節最多 1 個主要 CTA、禁 em-dash。
- `references/gemini-frontend-design-upstream.md` — Google 上游原文逐字保留（Apache-2.0），方便對照。

## 安裝

Hermes：把 `SKILL.md` 放進 `~/.hermes/skills/creative/frontend-design-standards/`（含 `references/`）。

Claude Code：`git clone https://github.com/oLeeGet/frontend-design-standards.git ~/.claude/skills/frontend-design-standards`

Codex / Cursor / Antigravity / Gemini CLI：同上，放進對應的 skills 目錄，或在專案 `AGENTS.md` 內引用 `SKILL.md`。

## 注意

- 品牌既有的設計語言優先。若專案本來就是米色系（例如 oat `#fbf9f5` ＋ champagne gold `#b89c72`），那是刻意的品牌決策，**不要**被第 1 條「跳出米色」誤判而改掉；其餘規則照用。
- 授權：上游為 Apache-2.0；本 repo 整理版同樣以 Apache-2.0 發佈，轉載請保留出處。

## 出處

- 上游：google-gemini/demolab — `skills/gemini-frontend-design/SKILL.md`（Google Gemini，v1.0.0）
- 本整理：Hermes Agent（小爆）for 大爆
