# Kanban 待辦清單（kanban-app）

一款極簡、暖色調、零相依套件的網頁版看板待辦清單應用，使用純 HTML、CSS 與 JavaScript（Vanilla JS）打造，支援拖曳狀態管理、分類篩選、優先程度自動排序與 `localStorage` 本地自動儲存。

## 線上預覽

- **GitHub Pages**：https://justina-1015.github.io/kanban-app/
- **GitHub Repository**：https://github.com/justina-1015/kanban-app

---

## 功能特色

- **三欄式看板流程**：提供 `To-do`、`Process`、`Done` 三個狀態欄位，並即時顯示各欄任務數量與上方總覽統計。
- **拖曳切換狀態**：使用原生 HTML5 Drag and Drop API，將卡片拖曳至目標欄位即可更新狀態；目標欄位會顯示虛線高亮提示，移至 `Done` 的任務會自動加上刪除線並降低文字對比度。
- **新增任務資訊**：
  - 任務內容（必填，自動去除前後空白）
  - 分類：`工作`（work）/ `生活`（life）
  - 優先程度：`High` / `Medium` / `Low`（預設 `Medium`）
  - 負責人（選填）
- **分類篩選**：上方提供「全部 / 工作 / 生活」篩選膠囊按鈕，同步顯示各分類的任務總數。
- **智慧自動排序**：每個欄位內的卡片依**優先程度（High → Medium → Low）**排序，相同優先程度則以**最新建立時間**排在最上方。
- **刪除任務**：點擊卡片右上角的 `×` 按鈕即可移除任務（行動裝置上保持常駐顯示，方便觸控操作）。
- **本地自動儲存**：資料自動儲存於瀏覽器的 `localStorage`，重新整理頁面後任務仍會保留，並內建資料格式驗證與例外防護（容錯無痕模式或空間限制）。
- **RWD 響應式設計**：桌面版為三欄並排看板（最大寬度 `1080px`），螢幕寬度 `≤ 768px` 時自動切換為單欄垂直排列。
- **安全性與無障礙設計**：使用 `textContent` 與 DOM API 建立卡片，避免 XSS 注入；搭配 `aria-label`、`aria-pressed` 與 `:focus-visible` 焦點環提升鍵盤與輔助工具體驗。

---

## 檔案結構

```text
kanban-app/
├── index.html   # 頁面結構（標題列、新增表單、分類篩選列、三欄看板）
├── styles.css   # 視覺樣式（暖色調 CSS 變數、卡片狀態、拖曳高亮、RWD）
├── app.js       # 應用邏輯（狀態管理、localStorage 讀寫、排序、篩選、拖曳事件）
└── README.md    # 專案說明文件
```

---

## 快速開始

本專案不需要安裝 Node.js、npm 或任何建置工具，下載後即可直接開啟使用：

```bash
git clone https://github.com/justina-1015/kanban-app.git
cd kanban-app
```

接著直接用瀏覽器雙擊開啟 `index.html`，或透過 VS Code 的 Live Server 擴充套件啟動本地預覽。

---

## 操作說明

1. **新增任務**：在上方輸入框填入待辦事項，選擇分類、優先程度，需要時填入負責人，按下「新增」或 `Enter` 鍵。任務會自動加入 `To-do` 欄位。
2. **移動任務**：按住任一張任務卡片，拖曳到 `To-do`、`Process` 或 `Done` 欄位後放開。
3. **篩選分類**：點擊「全部」、「工作」或「生活」按鈕，即時篩選三個欄位內顯示的任務（總覽文字仍保留全部任務統計）。
4. **刪除任務**：將滑鼠移到卡片上（或於觸控裝置直接點擊），點選右上角的 `×` 即可刪除。

---

## 資料結構與儲存機制

任務資料以 JSON 陣列格式儲存在瀏覽器 `localStorage` 中：

- **Storage Key**：`minimal_kanban_tasks_v1`

單筆任務物件格式如下：

```json
{
  "id": "1766713000000-a1b2c",
  "text": "完成專案 README 文件",
  "category": "work",
  "priority": "high",
  "assignee": "王小明",
  "status": "todo",
  "createdAt": 1766713000000
}
```

| 欄位 | 型別 | 說明 |
| --- | --- | --- |
| `id` | `string` | 以時間戳與隨機字串組成的唯一識別碼 |
| `text` | `string` | 任務內容（必填，自動去除前後空白） |
| `category` | `"work" \| "life"` | 任務分類，預設 `"work"` |
| `priority` | `"high" \| "medium" \| "low"` | 優先程度，預設 `"medium"` |
| `assignee` | `string` | 負責人名稱，可為空字串 |
| `status` | `"todo" \| "process" \| "done"` | 所在欄位狀態，預設 `"todo"` |
| `createdAt` | `number` | 建立時間（Unix Timestamp，毫秒） |

> **注意**：資料僅儲存在你目前使用的瀏覽器本機端，不會上傳至任何伺服器；若清除瀏覽器網站資料或更換裝置，任務清單不會自動同步。

---

## 技術棧

- **HTML5**：語意化標籤與原生 Drag and Drop API
- **CSS3**：CSS Custom Properties（設計變數）、Grid / Flexbox 排版、Media Queries RWD
- **JavaScript (ES6+)**：IIFE 模組封裝、無框架 DOM 操作、`localStorage` 持久化

---

## 已知限制與未來可擴充方向

- 目前拖曳採用 HTML5 原生 Drag and Drop API，在部分行動裝置瀏覽器上的觸控拖曳體驗有限，未來可加入欄位切換選單或 Touch/Pointer 事件支援。
- 尚未支援直接編輯既有任務內容、優先程度或負責人。
- 可進一步擴充任務搜尋框、到期日提醒、批次清除已完成任務或匯出／匯入 JSON 備份功能。
- 可串接後端資料庫（如 Firebase / Supabase）以實現跨裝置同步與多人協作。
