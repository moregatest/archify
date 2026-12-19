<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/archify-lockup-dark.svg" />
    <img src="docs/assets/archify-lockup-light.svg" alt="Archify" width="420" height="115" />
  </picture>
</p>

<h2 align="center">Archify — 互動式決策清單（Decision Lists）與繁體中文加強版</h2>

<p align="center">
  <strong>讓 AI Agent 產出的單頁 Explainer 不只能「看懂結論」，更能讓讀者「逐題點選、補充意見，一鍵複製結構化回覆貼回給 Agent」。</strong><br/>
  <sub>An enhanced fork of <a href="https://github.com/tt-a1i/archify"><strong>tt-a1i/archify</strong></a> adding interactive <strong>Decision Lists</strong> (with touch support &amp; unanswered-item guardrails) and native <strong>Traditional Chinese (zh-TW / zh-Hant)</strong> Explainer controls.</sub>
</p>

<p align="center">
  <a href="https://github.com/tt-a1i/archify"><img src="https://img.shields.io/badge/Upstream-tt--a1i%2Farchify-0856F5?style=flat-square&amp;logo=github" alt="Upstream tt-a1i/archify" /></a>
  <a href="https://github.com/moregatest/archify"><img src="https://img.shields.io/badge/Fork-moregatest%2Farchify-1DBBB7?style=flat-square&amp;logo=github" alt="Fork moregatest/archify" /></a>
  <a href="#互動式決策清單decision-lists"><img src="https://img.shields.io/badge/Feature-Decision_Lists-7C3AED?style=flat-square" alt="Feature: Decision Lists" /></a>
  <a href="#繁體中文閱讀器支援"><img src="https://img.shields.io/badge/Locale-zh--TW_%7C_zh--HK_%7C_zh--Hant-EA580C?style=flat-square" alt="Traditional Chinese locale support" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-22C55E?style=flat-square" alt="Apache License 2.0" /></a>
</p>

<p align="center">
  <a href="#為什麼需要決策清單"><strong>為什麼需要</strong></a> &nbsp;·&nbsp;
  <a href="#實機畫面一覽"><strong>實機畫面</strong></a> &nbsp;·&nbsp;
  <a href="#語法與四種題型"><strong>語法與題型</strong></a> &nbsp;·&nbsp;
  <a href="#運作流程與輸出格式"><strong>運作流程</strong></a> &nbsp;·&nbsp;
  <a href="#繁體中文閱讀器支援"><strong>繁中介面</strong></a> &nbsp;·&nbsp;
  <a href="#快速開始與安裝"><strong>快速安裝</strong></a> &nbsp;·&nbsp;
  <a href="#致謝與上游支援"><strong>致謝上游</strong></a>
</p>

<p align="center">
  <sub>上游原版完整說明書：<a href="./README_EN.md">English</a> · <a href="./README_ZH.md">简体中文</a> · <a href="./README_JA.md">日本語</a> · <a href="./README_KO.md">한국어</a></sub>
</p>

---

<p align="center">
  <img src="docs/assets/decision-list-hero-light.png" alt="Archify 互動式決策清單實機畫面（淺色模式，含方案比較、四種題型與一般勾選清單對照）" width="960" />
  <br/>
  <sub>▲ 單頁離線 Explainer 實機畫面：左側「請決定」面板自動將編號清單渲染為互動單選按鈕、補充欄與「複製逐條回覆」；右側無編號清單維持一般勾選框。</sub>
</p>

---

## 為什麼需要決策清單？

在與 AI Agent 協作架構設計、重構規劃或上線檢查時，Agent 經常會一次拋出 3～8 個待決事項（例如快取方案、錯誤處理策略、灰度比例、權限核准方式）。過去在靜態 Explainer 頁面中，讀者只能「看懂分析」，回覆時仍得回到對話框逐題重打文字。

| 比較項目 | 一般核取清單（原本） | 互動式決策清單（Decision Lists） |
| --- | --- | --- |
| **作答方式** | 只能打勾，無法從多個方案擇一 | 每題自動轉成 **單選選項按鈕群組**＋**補充輸入欄** |
| **推薦方案提示** | 混在純文字中，不易一眼辨識 | 標註 `（推薦）` / `(recommended)` 的選項自動套用 **虛線邊框** |
| **進度追蹤** | 無法一眼確認漏答哪幾題 | 面板標題列與清單底部即時顯示 **`已回答 N / M`** |
| **防漏答保護** | 容易少回一兩題導致來回確認 | 尚有未作答題目時，點擊複製會 **自動高亮標出＋捲動至第一題＋頁內提醒** |
| **回傳給 Agent** | 手動逐條重打「D1 選 A、D2 同意…」 | 一鍵 **「複製逐條回覆」**，自動帶上頁面標題、檔案路徑、面板 ID 與所有答案 |
| **跨裝置與離線** | 僅桌機友善 | 單檔離線 HTML、`localStorage` 自動留存、支援 **深淺色主題** 與 **手機 44px 觸控** |

---

## 運作流程與輸出格式

```mermaid
flowchart LR
    A["AI Agent 撰寫<br/>candidate.archify.md<br/>(D1..D4 編號清單)"] --> B["archify finalize explainer<br/>產出單檔離線 HTML"]
    B --> C["讀者在瀏覽器開啟<br/>逐題點選選項／填寫補充<br/>(自動存於 localStorage)"]
    C --> D{"點擊<br/>「複製逐條回覆」"}
    D -- "仍有未作答項目" --> E["琥珀色高亮未答題目<br/>捲動定位＋頁內確認列<br/>(回去補答 / 照樣複製)"]
    E -- "回去補答" --> C
    E -- "照樣複製" --> F["複製結構化逐條回覆<br/>(含頁面、檔案、面板 ID)"]
    D -- "全部已作答" --> F
    F --> G["貼回給 AI Agent<br/>一次依決定繼續執行"]
```

### 一鍵複製的結構化回覆內容

點擊 **「複製逐條回覆」** 後，剪貼簿會取得格式統一、可直接貼給任何 AI Agent（Claude Code、Codex、Cursor、Antigravity 等）的純文字內容：

```text
頁面：「新版 API 閘道上線前決策清單」
檔案：/path/to/demo-decisions.html
位置：面板 2「請決定」（ID: decisions）
逐條回覆：
- D1 快取架構 → Redis（推薦）
- D2 跨語系錯誤訊息 → 照推薦（沿用提問者的語言回覆（推薦））
- D3 是否先啟用 5% 灰度發布 → 是
- D4 上線核准策略 → 人工覆核；補充：敏感權限異動須先列清單給我確認
請依這些回覆繼續；未回答的項目先不要動，並再問一次。
```

- **保留上下文精準定位**：自動附上頁面標題、HTML 檔案路徑與面板 ID，讓 Agent 清楚對應到該份說明頁與面板。
- **未回答項目保護**：若有漏答項目卻選擇「照樣複製」，該題會明確標記為 `（未回答）`，並在尾端指示 Agent「未回答的項目先不要動，並再問一次」。
- **剪貼簿降級保護**：若在無剪貼簿權限的環境下複製失敗，頁面會自動展開唯讀文字框並全選內容，方便手動複製。

---

## 實機畫面一覽

### 1. 未作答防呆提醒（頁內確認列，不打斷閱讀）

當清單中仍有未選擇也未填寫補充的題目（例如下圖的 `D3`），點擊「複製逐條回覆」**不會**直接送出不完整答案，也不會彈出刺眼的原生 `window.confirm` 視窗，而是：

1. 以琥珀色左側標記線與柔黃底色高亮所有未作答項目；
2. 平滑捲動到第一題未作答的位置；
3. 在面板底部顯示黏性提示列 **`還有 1 題未回答，已標出。`**，提供 **「照樣複製」** 與 **「回去補答」** 兩個動作（點「回去補答」會自動聚焦到第一題漏答的選項）。

<p align="center">
  <img src="docs/assets/decision-list-unanswered.png" alt="未作答項目高亮標示與頁內確認提示列" width="760" />
</p>

### 2. 深色主題高對比 × 行動裝置觸控最佳化

<table>
  <tr>
    <th width="62%">深色模式（Dark Mode）</th>
    <th width="38%">手機／觸控螢幕（&lt; 760px + Coarse Pointer）</th>
  </tr>
  <tr>
    <td align="center" valign="top">
      <img src="docs/assets/decision-list-dark.png" alt="深色模式互動式決策清單" width="540" />
      <br/>
      <sub>選中按鈕採實心強調色與高對比文字（對比度 &gt; 4.5:1），在 <code>clean</code> / <code>editorial</code> / <code>product</code> / <code>swiss</code> 四種樣式與深淺主題下皆清晰可讀。</sub>
    </td>
    <td align="center" valign="top">
      <img src="docs/assets/decision-list-mobile.png" alt="手機觸控螢幕版互動式決策清單" width="280" />
      <br/>
      <sub>窄螢幕（&lt; 760px）自動換行排列計數與複製按鈕，不擠壓面板標題；觸控裝置上選項與按鈕高度至少 <strong>44px</strong>，清單底部同步提供第二組計數與複製鍵。</sub>
    </td>
  </tr>
</table>

---

## 語法與四種題型

<a id="互動式決策清單decision-lists"></a>

### 觸發條件（與一般清單完全相容）

只要某個面板內的 Markdown 任務清單（`- [ ] ...`）符合以下兩個條件，閱讀器就會自動升級為互動式決策清單：

1. 清單中**至少有 2 個項目**；
2. **每一個項目皆以「1～3 個英文字母＋數字＋空白」的編號開頭**（正則 `/^\s*[A-Za-z]{1,3}\d+\s/`，例如 `D1 `、`Q2 `、`OPT3 `）。

> 沒有編號的任務清單（例如「上線前例行檢查」）**完全不會被轉換**，維持原本的核取方塊清單行為。

### 四種支援的寫法與自動渲染結果

| 題型 | Markdown 寫法範例 | 自動生成的按鈕 | 備註 |
| --- | --- | --- | --- |
| **多選題** | `- [ ] D1 快取架構：Redis（推薦） / Memcached / 暫不導入` | `Redis（推薦）`（虛線）、`Memcached`、`暫不導入` | 冒號（`: ` 或 `：`）後以 ` / ` 或 `／` 分隔選項 |
| **單一提案題** | `- [ ] D2 跨語系錯誤訊息：沿用提問者的語言回覆（推薦）` | `照推薦`（虛線）、`不同意` | 冒號後僅 1 項時，內容保留為副標；點選「照推薦」複製時會一併帶入括號內的完整提案 |
| **是非題** | `- [ ] D3 是否先啟用 5% 灰度發布` | `是`、`否` | 無冒號，且題目包含 `是否`、`要不要`，或以 `?` / `？` 結尾 |
| **陳述確認題** | `- [ ] D4 沿用現有告警規則並於一週後檢討` | `照推薦`、`不同意` | 無冒號且非問句時，自動提供同意／不同意按鈕 |

- **推薦樣式標記**：選項或單一提案文字中只要包含 `推薦`、`推荐` 或 `recommended`（不分大小寫），該按鈕即加上 `data-recommended` 虛線邊框提示。
- **反選與純補充**：再次點擊已選中的按鈕可取消選取；即使未點選項，只要在「補充或其他答案」欄位輸入文字，系統即視為已作答。

### 完整 `.archify.md` 範例

下方即為本頁所有實機截圖使用的完整原稿：

````markdown
# 新版 API 閘道上線前決策清單 {#api-gateway-v2-decisions}

建議採 **Redis 集中快取** 搭配 **5% 灰度發布**，在零停機前提下完成切換。

- Redis 命中率達 92%，P99 延遲可從 190 ms 降至 18 ms。
- 5% 灰度可於 10 分鐘內驗證異常率，發現偏差即自動回退。
- 下列四項待定決策請直接在「請決定」面板點選，按「複製逐條回覆」貼回給 AI Agent 即可繼續。

@answer scope="API 閘道 v2 切換前確認"
@meta locale=zh-TW style=clean

## 方案比較 {#compare span=5}

| 項目 | Redis（推薦） | Memcached |
| --- | --- | --- |
| 持久化與叢集 | 原生 RDB/AOF 與哨兵 {good:原生支援} | 重啟後快取全失 {caution:純記憶體} |
| P99 延遲 | 18 ms，命中率 92% {good:低延遲} | 20 ms，僅限純 KV {good:低延遲} |
| 維運成本 | 共用現有實例 {caution:中等} | 須另建叢集與監控 {bad:額外負擔} |

## 請決定 {#decisions span=7}

- [ ] D1 快取架構：Redis（推薦） / Memcached / 暫不導入
- [ ] D2 跨語系錯誤訊息：沿用提問者的語言回覆（推薦）
- [ ] D3 是否先啟用 5% 灰度發布
- [ ] D4 上線核准策略：自動發布 / 人工覆核

## 上線前例行檢查（無編號，維持一般勾選清單） {#routine-checks span=5}

- [ ] 確認正式環境資料庫已完成快照備份
- [ ] 通知值班團隊切換時段與回滾指令
````

### 貼心細節與無障礙設計

- **跨重整持久保存**：每份頁面與面板各自獨立儲存於 `localStorage`（鍵名 `archify-decide:<artifact>:<panelId>`），關閉分頁或重新整理後選項與補充文字依然保留，並同步隱藏核取框的完成狀態。
- **完整 ARIA 語意**：每個題目使用 `role="radiogroup"`、`role="radio"` 與 `aria-checked`，未作答確認列使用 `role="alert"`，支援鍵盤操作與輔助工具朗讀。
- **無腳本與列印友善**：停用 JavaScript 或於不執行腳本的預覽器開啟時，清單上方會顯示 `<noscript>` 提示「這份清單需要在瀏覽器中開啟才能選擇」；列印或轉存 PDF 時自動隱藏複製按鈕、計數、提示列與空白補充欄，僅保留清晰紙本紀錄。

---

## 繁體中文閱讀器支援

原版 Explainer 僅以語系是否開頭為 `zh` 區分中英文，導致 `locale=zh-TW` 頁面仍顯示簡體中文控制項。本專案新增完整的台灣繁體中文詞典（`zhTW`），當頁面設定為 **`zh-TW`、`zh-HK`、`zh-MO` 或 `zh-Hant`** 時自動套用（`zh-CN` 維持簡體，其餘語系維持英文）：

| 控制項 | 英文（`en`） | 簡體中文（`zh-CN`） | 繁體中文（`zh-TW` / `zh-Hant`） |
| --- | --- | --- | --- |
| 結論面板 | Answer | 结论 | **結論** |
| 匯出選單 | Export / Print / Long image | 导出 / 打印 / 长图 | **匯出 / 列印 / 長圖** |
| 追問按鈕 | Ask / Copy question | 追问 / 复制追问 | **追問 / 複製追問** |
| 程式碼差異 | Code changes / Change | 代码改动 / 改动 | **程式碼變更 / 變更** |
| 決策清單 | Copy answers / Follow recommendation | 复制逐条回复 / 按推荐 | **複製逐條回覆 / 照推薦** |
| 未作答提醒 | `{n} unanswered item(s) marked above.` | `还有 {n} 题未回答，已标出。` | **`還有 {n} 題未回答，已標出。`** |

---

## 快速開始與安裝

### 1. 取得本專案並安裝為 Agent Skill

```bash
git clone https://github.com/moregatest/archify.git
```

將倉庫中的 `archify/` 資料夾複製（或建立符號連結）至你使用的 Agent 技能目錄（Node.js `>= 18`）：

```bash
# 例如安裝到 Claude Code / 通用 .agents 技能目錄
rm -rf ~/.agents/skills/archify ~/.claude/skills/archify
cp -R archify/archify ~/.agents/skills/archify
cp -R archify/archify ~/.claude/skills/archify
```

### 2. 產出含互動式決策清單的單頁 Explainer

```bash
node archify/bin/archify.mjs finalize explainer candidate.archify.md answer.html --json
```

或直接在對話中請 AI Agent 依 [Explainer 撰寫規範](archify/references/explainer-authoring.md) 產出繁體中文頁面與決策面板：

```text
請用 Archify 做一頁繁體中文（locale=zh-TW）的 Explainer 比較這三個快取方案，
最後加上一個「請決定」的互動式決策清單（D1~D4），讓我點選後一次複製回覆給你。
```

### 3. 驗證測試

本 Fork 新增的繁中詞典與決策清單互動行為皆附有自動化單元與瀏覽器測試：

```bash
# 渲染器與繁體中文詞典測試
node --test test/explainer-renderer.test.mjs

# 瀏覽器實機互動測試（需本機安裝 Chrome / Chromium）
ARCHIFY_EXPLAINER_BROWSER_TESTS=1 node --test test/explainer-browser.test.mjs
```

### 本 Fork 客製提交紀錄（相較上游基底 `v3.4.0`）

| Commit | 變更說明 |
| --- | --- |
| `53c4f5b7` | `feat(explainer)`: 為 `zh-TW`、`zh-HK`、`zh-MO`、`zh-Hant` 新增繁體中文閱讀器詞典 |
| `86b1a40c` | `feat(explainer)`: 新增互動式決策清單（選項群組、推薦標示、補充欄、`localStorage` 與一鍵複製逐條回覆） |
| `008ae529` | `feat(explainer)`: 行動裝置 44px 觸控按鈕、`< 760px` 響應式排版、高對比選中態、未作答高亮與頁內確認列、`<noscript>` 提示 |
| `366b5a3a` | `fix(explainer)`: 修正未作答提示文案以對應提示列所在位置 |
| `08a5e74f` / `1564d016` | `fix(explainer)`: 提示列、手動複製框出現或選取長選項換行時重新規劃面板版面 |
| `fda017ee` | 修正說明頁決定清單對中文標點的辨識並新增防靜默退化守門 |
| `63abd47d` | `fix(explainer)`: 決策清單有空白分隔符時保留選項內緊連全形斜線 |

---

## 致謝與上游支援

本專案由衷感謝上游原專案 **[tt-a1i/archify](https://github.com/tt-a1i/archify)** 的作者與所有開源貢獻者！

Archify 的核心能力——包含 **10 類原生互動圖表渲染器**（Architecture、Workflow、Sequence、Dataflow、Lifecycle、ERD、Class、Tree、Timeline、Waterfall）、**單檔離線 Explainer 頁面引擎與 4 種視覺樣式**、**Code Analysis 程式碼架構健檢工作台**、**Story 互動導覽與 1080p 影片匯出**，以及 **PR 變更導覽（`archify-pr`）**——全數奠基於上游團隊長期且紮實的開源建置。本 Fork 僅在此優秀基礎上延伸「互動式決策清單」與「繁體中文閱讀器介面」。

如果你想追蹤最新的官方版本、圖表排版引擎改進、新語系與完整功能，請務必前往並支持上游專案：

- **上游 GitHub 倉庫**：[https://github.com/tt-a1i/archify](https://github.com/tt-a1i/archify)（歡迎前往給原專案一顆 ⭐ Star！）
- **官方網站與範例藝廊**：[https://archify.si](https://archify.si) · [Live Gallery](https://archify.si/gallery.html) · [Scenario Guide](https://archify.si/guide.html)
- **上游原始文件**：[English README](./README_EN.md) · [简体中文 README](./README_ZH.md) · [日本語 README](./README_JA.md) · [한국어 README](./README_KO.md)
- **授權條款**：承襲上游採 [Apache License 2.0](./LICENSE) 開源授權，第三方聲明詳見 [NOTICE](./NOTICE) 與 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
