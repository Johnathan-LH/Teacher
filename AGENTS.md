# AGENTS.md — 給 AI 助手的網站維護說明

本倉庫是一個教師課件網站。任何 AI 助手（Claude、ChatGPT、Gemini、Copilot 等）在修改本倉庫前，請先讀完這份文件。
語言：網站內容和說明以繁體中文為主（香港用語），數學用語依照 DSE 中文教學用語。

## 1. 網站架構

```
Google Sites 頁面
   └─ 以「按網址嵌入」方式顯示 → https://johnathan-lh.github.io/Teacher/   （本倉庫的 index.html，GitHub Pages）
          └─ index.html 讀取 Google 試算表（已發佈為 CSV）得到課件清單
                 └─ 每個課件的「連結」指向本倉庫內的 HTML 檔案
```

- **課件清單的唯一資料來源是 Google 試算表**，不是資料夾結構。index.html 不會自動掃描倉庫。
- 本倉庫只負責：存放課件 HTML 檔案，以及提供 index.html（目錄頁）。
- GitHub Pages 從 `main` 分支根目錄發佈，推送後約 1 分鐘生效。

### Google 試算表

- 名稱：課件清單（工作表「課件清單」，已轉換為 Google 表格 Table）
- 編輯連結：https://docs.google.com/spreadsheets/d/1c7X0HlruRnKKocgCmOLiSIa-8K0DjMMbvR1yspZ6vxk/edit
- 已「發佈到網路」為 CSV，連結寫在 index.html 的 `CONFIG.SHEET_CSV_URL`。發佈內容約每 5 分鐘更新一次。
- 第一行欄名固定，**不可更改或調換次序以外的名稱**：

| 欄名 | 說明 |
|---|---|
| 科目 | `數學` 或 `ICT`（下拉選單）。新科目會自動在網站多一個分頁。考試類課件照填數學或 ICT（見下方「考試測驗」分頁） |
| 年級 | `中一`–`中六`（下拉選單） |
| 課題 | 自由輸入；同一課題的課件在網站上自動歸為一組 |
| 課件名稱 | 留空＝該課題顯示「課件準備中」 |
| 連結 | 倉庫內的相對路徑，例如 `Math/F2/畢氏定理.html`；也可填完整 https 網址 |
| 簡介 | 可留空 |
| 標籤 | 可留空；多個用逗號分隔，例如 `互動,練習` |

### 「考試測驗」分頁

- index.html 把考試類課件另放在「考試測驗」分頁（`CONFIG.EXAM_TAB`），不在數學／ICT 分頁出現，避免課件堆積。
- 判斷規則（`CONFIG.EXAM_RULE`）：「課題」含 `考試`、`測驗`、`小測`、`統測` 或 `測考`，或「標籤」有 `考試`、`測驗` 或 `對答案`。
- 在該分頁，課題前會加原本科目，例如「ICT・考試溫習」「數學・考試溫習」。
- 上架考試溫習、對答案、模擬測驗等課件時，課題用「考試溫習」「考試對答案」之類的名稱即可，科目欄照填。

## 2. 資料夾規則

```
Math/F1/ … Math/F6/   數學 中一至中六
ICT/F1/  … ICT/F6/    ICT 中一至中六
index.html            課件目錄頁（勿刪）
info-day.html         資訊日 Demo 頁（臨時；由 index.html 的臨時按鈕開啟，不在試算表內，活動後可刪）
AGENTS.md             本說明
CLAUDE.md             指向本說明
CHANGELOG.md          更新記錄
README.md             給人看的簡短說明
```

- 年級資料夾用 `F1`–`F6`（英文），檔案名稱可以用中文。
- 課件必須是獨立可開啟的 HTML 檔案（外部資源只用 CDN）。

## 3. 常見工作

### 上架新課件
1. 把 HTML 放到 `科目/年級/`，例如 `Math/F2/畢氏定理.html`。
2. 提交並推送到 `main`。
3. 在試算表加一行：科目、年級、課題、課件名稱、連結（相對路徑）、簡介、標籤。
   - 課件名稱預設用該 HTML 的 `<title>`，沒有 `<title>` 就用第一個標題或檔名，並可請教師確認。
4. 在 `CHANGELOG.md` 記錄（見第 4 節）。

### 下架課件
- 只需在試算表刪除該行（或清空「課件名稱」）。HTML 檔案可以保留在倉庫。
- 只有教師明確要求時，才從倉庫刪除 HTML 檔案。刪除前確認試算表已沒有指向它的連結。

### 移動或改名 HTML
- 移動後必須同步更新試算表「連結」欄，否則網站按鈕會失效。

### 修改網站外觀或設定
- 只改 `index.html`。設定集中在檔案內的 `CONFIG`（學校名稱、標題、CSV 連結、BASE_URL、科目次序、年級）。
- 設計風格：明亮、圓潤、可愛，吸引學生，有電腦和數學元素。
- 改完後保持：讀取 CSV、按科目 → 年級 → 課題分組、搜尋、相對路徑連結轉換（`fullUrl()`）等功能正常。

### ICT 課件同步（Teacher ⇄ Maryknoll-ICT-Courseware，必須）

ICT 課件同時放在兩個網站，**內容必須保持一致**：
- 個人網站：本倉庫 Teacher（`ICT/F1/`…`ICT/F6/`，試算表「課件清單」，科目＝ICT）
- 學校網站：https://github.com/Johnathan-LH/Maryknoll-ICT-Courseware （`F1/`…`F6/`，試算表「ICT課件清單」）

檔案對照表在 Maryknoll-ICT-Courseware 倉庫的 `ict-sync.tsv`（兩邊檔名可以不同，以此表為準）。完整步驟見該倉庫 AGENTS.md 第 4 節，這裏只列要點。

**每次新增或修改任何一個 ICT 課件時（不論先改哪一邊）：**
1. 把同一份 HTML 寫到兩個倉庫的對應路徑，兩邊檔案必須完全相同。
2. 新課件：在 `ict-sync.tsv` 加一行；兩個試算表各加一行（ICT課件清單另有「單元」「上傳者」「更新日期」三欄，上傳者填 `Johnathan`，更新日期用香港時間）。
3. 改名或移動：同時更新兩邊檔案、兩個試算表的「連結」及 `ict-sync.tsv`。
4. 兩個倉庫的 `CHANGELOG.md` 都要記錄（註明「已同步」）。
5. 完成後在 Maryknoll-ICT-Courseware 倉庫執行 `bash tools/check-ict-sync.sh <Teacher 路徑> .`，全部顯示 ✓ 才算完成。
6. 下架或刪除只在教師明確要求時做，並問清楚是兩邊一起還是只處理一邊。

數學課件只放在 Teacher，不用同步。同事經學校網站「上傳課件」上載的檔案不會自動出現在 Teacher；檢查腳本列出「Maryknoll 有、對照表沒有」的課件時，先問教師是否要複製到 Teacher。

### 不要做的事
- **不要重新加入自動產生 index.html 的腳本或 GitHub Actions**（舊的 `generate_index.py` 已於 2026-09-30 移除，因為它會覆蓋 index.html）。
- 不要把課件清單寫死在 index.html 裡。
- 不要更改試算表第一行欄名。

## 4. 更新記錄（必須）

每次改動倉庫或試算表後，都要在 `CHANGELOG.md` **最上方**加一條記錄，格式：

```
## YYYY-MM-DD
- 上架：數學 中二「畢氏定理」— 畢氏定理的面積證明（Math/F2/畢氏定理.html）
- 下架：…
- 修改：…
```

- 日期用香港時間。
- 上架／下架要寫明科目、年級、課題、課件名稱、檔案路徑。
- 同一天的多項改動寫在同一個日期標題下。
