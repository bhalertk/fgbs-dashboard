# FGBS 通知信箱 Dashboard

把 FGBS 外部 Gmail 通知信箱（`nf5100fs@gmail.com`）裡的批次、備份通知，整理成手機可看的狀態看板，並自動清理過期信件。

- **使用者**：FGBS 維運同仁，下班後用手機查看各海外分行的批次狀態
- **看板網址**：`https://<GitHub 帳號>.github.io/<repo>/`（GitHub Pages，公開網址）
- **資料來源**：Google Apps Script 網頁應用程式
  `https://script.google.com/macros/s/AKfycbw1YAV1I7VZtNeOQyl_ayg2vOz3KMuCwa-KmszV_45WeRPsnhBJa2cHIUZXXIiJLeZY/exec`
- **信件內容**：皆為批次／備份通知，不含個資。月計表內有分行科目餘額（內部財務資料），看板不顯示

---

## 1. 架構

```
FGBS 各系統 ──通知信──▶ Gmail（nf5100fs@gmail.com）
                              │
                 Apps Script（Gmail 帳號本身的專案）
                  ├─ scan()   每 1 分鐘：讀新信主旨 → 更新狀態（只讀）
                  ├─ purge()  每 1 小時：過期信移到垃圾桶
                  └─ doGet()  ?format=json 回傳看板資料
                              │
              GitHub Pages（index.html）每 60 秒 fetch JSON
                              │
                          同仁手機瀏覽器
```

**為什麼看板放在 GitHub Pages、不直接用 Apps Script 網頁？**
手機瀏覽器登入多個 Google 帳號時，`script.google.com` 會被自動導到 `/macros/u/2/...` 而打不開（Google 已知問題）。看板放在其他網域、用 `fetch(..., {credentials:'omit'})` 讀資料，就不會帶到 Google 帳號。Apps Script 的 HTML 網頁（`Dashboard.html`）仍保留，可在電腦上使用。

---

## 2. 檔案

| 檔案 | 放在哪裡 | 用途 |
|---|---|---|
| `Code.gs` | Apps Script 專案「FGBS Mail Dashboard」 | 全部後端邏輯：解析、狀態、清理、JSON API |
| `Dashboard.html` | Apps Script 專案（檔名 `Dashboard`） | Apps Script 版網頁（備用） |
| `appsscript.json` | Apps Script 專案 | 時區 Asia/Taipei、啟用 Gmail API 進階服務、網頁權限 |
| `index.html` | GitHub Pages repo | 手機看板（主要入口） |
| `README.md` | 本文件 | |

---

## 3. 看板規則

### 3.1 顯示範圍
- **列**：13 家分行 901 LA、902 NY、903 LD、905 HK、907 SG、909 CN、910 HCM、913 MO、914 SYD、915、916、917、918 MNL
- **欄**：EDW、CD、DB 備份、Actimize、Transfer Doc
- **格子內容**：大字是營業日，小字是收信時間；點格子顯示明細，包含原始主旨
- **顏色**：綠＝正常、黃＝只收到部分（僅 Actimize）、紅＝異常、—＝無資料

### 3.2 判斷原則
- **同一分行、同一欄、同一營業日，只要曾收到 OK 就算 OK。** 通知服務會定時重寄，檔案被後續系統接走後，會變成「有檔案沒到位」之類的訊息，這屬於正常狀況，不能只看最新一封。換到新的營業日才重新判斷。
- 營業日只會往新的走，舊營業日的信不會覆蓋新資料。
- 不做「該到沒到」的逾時判斷，看板只呈現最新收到的資料。

### 3.3 各欄解析（全部看主旨）

| 欄 | 主旨範例 | OK 條件 |
|---|---|---|
| EDW | `FGBS BRANCH:903㊣,TX_DATE:20261208,put EDW OK,put VAR OK,...` | 除下列略過項目外，沒有任何含 Error/Fail 的項目 |
| CD | `FGBS BRANCH:915㊣,TX_DATE:20261208CD 檔案傳送狀況(順利到位)` | 括號內為「順利到位」 |
| DB 備份 | 見 3.4 | `ERROR_CODE:0000` |
| Actimize | `Actimize AML V10_Backup:9050_TX_DATE20261208_JOB Succeeded` | 見 3.5 |
| Transfer Doc | `FGBS BRANCH:9180,DATE:20261207,Transfer Doc to FTP Status:SUCCESSFUL` | Status 為 SUCCESS 開頭 |

- **EDW 略過項目**（視為 OK，使用者已確認）：`put EFS Error`、`Send NBC Error`。設定在 `CFG.IGNORE_ERRORS`。
- 分行代碼：4 碼的（如 9050）取前 3 碼。

### 3.4 DB 備份（SC520A）：兩種信

| 類型 | 寄件者 | 主旨分隔符號 | 內文 |
|---|---|---|---|
| HD | `FGBS@hncb.com.tw` | `JOB:SC520A ERROR_CODE`（空格） | Backup DB to HD Success |
| Tape | `service@ms3.hncb.com.tw`（顯示名稱「華南銀行」） | `JOB:SC520A,ERROR_CODE`（逗號） | Backup DB to Tape Success |

- **905 看 Tape，其他分行看 HD**（使用者決定）。原因是 905 的 HD 信 DATE 會比實際營業日多一天。設定在 `CFG.DB_TAPE_BRANCHES`。
- 2026-12 調查時：Tape 只有 905、907、909、910、913 有寄；915、916、917 兩種都沒寄，DB 欄會一直是「—」。

### 3.5 Actimize
- 看板只看 **Backup（備份）** 和 **Summary（批次結果）**。
- **Urgent** 是異常通知，不列入看板，信件依保留規則保留（Failed 保留 90 天）。
- 兩個都收到且 Succeeded → 綠；只收到其中一個 → 黃，明細寫「尚未收到 Backup」；任一個 Failed → 紅。
- 寄送時間不同：901 的 Summary 約 13:15 寄、Backup 約 17:15 寄，下午會先黃後綠，屬正常。
- 目前只有 901、902、905 有 Actimize 信。

### 3.6 不在看板範圍（只依保留天數清理）
月計表、GL_CODE Set Not Match、Network Bank Summary Report、NBPXXX ERRORs in CMTNBLOG、ALL_Monitor、ECHO、DT_OUTPUT、HA1/HB1_DB_Backup_OK、AML Data quality Check、BATCH JOB MONITOR INFO、紐約分行關機通知、FTPS Upload、MF Import、會計科目檢檔案更新、Google 安全性快訊。

---

## 4. 保留天數與清理

| 類型 | 保留天數 |
|---|---|
| EDW、CD、ALL_Monitor、Transfer Doc 的 OK 信 | 30 |
| 紐約分行關機通知 | 30 |
| 月計表 | 60 |
| 其他 | 60 |
| 含 Error/Failed 的信（`ERROR_CODE:0000` 不算錯誤） | 90 |
| Facebook、Gemini 通知（雜訊） | 立即 |
| **加星號的信** | **永不刪除** |

- 清理方式是**移到垃圾桶**，Gmail 30 天後才永久刪除，期間都能救回。
- `purge()` 的處理順序：
  1. 超過 90 天的信全部移除
  2. 用 Gmail 搜尋就能判斷的類型（`CFG.QUERY_RULES`）
  3. 已標記 `Retention/60d` 且過期的信
  4. 其餘超過 30 天的信逐封判斷：30 天類型直接刪；60、90 天類型加上 `Retention/60d` 或 `Retention/90d` 標籤，之後到期再刪
- `CFG.DRY_RUN = true` 時只統計數量、不動信箱。**目前已設為 false**。
- 2026-12-09 上線時約有 7–8 萬封超過 90 天的舊信，需要幾天才會清完。

---

## 5. 配額限制（重要）

這是免費 Gmail 帳號，設計時受以下限制：

| 限制 | 對策 |
|---|---|
| 排程每天合計執行 **90 分鐘** | `scan` 用 Gmail history API，沒有新信時約 1 秒就結束；`purge` 每次最多 1.5 分鐘（`TIME_BUDGET_MS`） |
| Gmail API「每使用者每分鐘查詢成本」 | 翻頁間隔 1.5 秒（`PAGE_PAUSE_MS`），逐封讀信間隔 0.3 秒（`GET_PAUSE_MS`）；碰到配額錯誤會等待後重試（`withRetry_`） |
| 單次執行上限 6 分鐘 | 長任務都有時間預算，時間到就停，下次排程接續 |

- 看板最後更新時間超過 10 分鐘，會顯示「⚠ 更新已停止」，通常代表當天配額已用完，隔天會自動恢復。
- 手動執行測試函式時，兩次之間請間隔 1 分鐘以上，避免撞到每分鐘配額。

---

## 6. 函式一覽（Apps Script）

| 函式 | 執行方式 | 會不會改信箱 | 說明 |
|---|---|---|---|
| `scan` | 排程，每 1 分鐘 | 否 | 增量讀新信，更新狀態 |
| `purge` | 排程，每 1 小時 | **是**（`DRY_RUN=false` 時） | 依保留天數清理 |
| `doGet` | 網頁請求 | 否 | 加 `?format=json` 回傳 JSON，不加回傳 HTML |
| `setupTriggers` | 手動，一次 | 否 | 重建上面兩個排程 |
| `dryRunReport` | 手動 | 否 | 試算各類要刪的數量，附範例主旨 |
| `backfillState` | 手動 | 否 | 清空 DB、Actimize、Transfer Doc 三欄後，用近 3 天的信重建；EDW、CD 以對話串為單位重讀，補齊主旨。**改了解析規則後要執行一次** |
| `testParser` | 手動 | 否 | 抽樣 150 封最近的信，統計解析結果 |

狀態存在 **Script Properties**：`R|分行|欄位` 一格一筆、`LAST_SCAN`、`HISTORY_ID`。

---

## 7. 常見維護作業

**修改 `Code.gs` 後**
- 只改判斷規則：存檔即可。必要時執行 `backfillState` 重建資料。
- 改到 `getView()` 或 `doGet()`（看板資料的格式）：需要重新部署。步驟是「部署 → 管理部署作業 → 鉛筆 → 版本選『新版本』→ 部署」，這樣**網址不變**。不要用「新增部署作業」，那會產生新網址，`index.html` 裡寫死的 API 網址就失效了。

**修改 `index.html` 後**
- 推到 GitHub 即可，1～2 分鐘後生效。手機端會先顯示上次的快取資料，再背景更新。

**新增一家分行**
- 在 `CFG.BRANCHES` 和 `index.html` 的 `BRANCHES`（骨架畫面用）各加一筆。

**某家分行的 DB 改看 Tape**
- 在 `CFG.DB_TAPE_BRANCHES` 加上分行代碼，然後執行 `backfillState`。

**某格一直顯示「—」**
1. 先用 Gmail 搜尋確認那家分行是否真的有寄這類信。
2. 有寄的話，執行 `testParser`，看主旨是否出現在「（未解析）」清單裡，代表格式和解析規則不同。

---

## 8. 疑難排解

| 現象 | 原因／處理 |
|---|---|
| 手機開 `script.google.com` 網址出現「無法開啟這個檔案」，網址變成 `/u/2/` | 多個 Google 帳號的問題，請改用 GitHub Pages 網址 |
| 執行記錄出現 `Quota exceeded ... Total Query Cost` | 每分鐘配額用完，等 1～2 分鐘再試；排程會自動重試 |
| 看板顯示「⚠ 更新已停止」 | 當天 90 分鐘排程配額用完，或觸發條件被刪除；到 Apps Script 左側「觸發條件」確認 |
| 明細顯示「主旨會在下一封通知進來後顯示」 | 舊資料沒有存主旨，執行 `backfillState` 即可補上 |
| 營業日看起來不對 | 看板顯示的是主旨裡的 DATE／TX_DATE；先點開明細核對原始主旨 |

---

## 9. 已知狀況（2026-12-09）

- **902 Actimize Backup**：12/06 之後沒有再收到（最後一封是營業日 12/05）。12/07 上午有多封 Urgent Failed，已建議請 Actimize 負責同仁確認。
- 909 沒有 Transfer Doc 信；915、916、917 沒有 DB 備份信；Actimize 只有 901、902、905。這幾格顯示「—」是正常的。
- `test` 標籤是舊的 Gmail 篩選器加上的，901 的正式信也會被貼這個標籤，**不要用它來排除信件**。
- Gmail 裡既有的標籤／篩選器（EDW_Monitor、CD_Monitor 等）有歸類錯誤，例如 915～917 被歸到 909-CN。本系統直接解析主旨，不依賴這些標籤。

---

## 10. 決策紀錄

| 日期 | 決策 | 理由 |
|---|---|---|
| 2026-12-09 | 用 Apps Script，不自架主機 | 免維運；信件不離開 Google |
| 2026-12-09 | 看板放 GitHub Pages | 避開手機多帳號導向問題 |
| 2026-12-09 | 同營業日曾 OK 即 OK | 通知會定時重寄，檔案被接走後的「沒到位」屬正常 |
| 2026-12-09 | 略過 `put EFS Error`、`Send NBC Error` | 已知且可接受，不在這次範圍 |
| 2026-12-09 | 不做「該到沒到」偵測 | 使用者只需要知道最新是哪家分行、哪個營業日 |
| 2026-12-09 | DB 備份：905 看 Tape，其他看 HD | 905 的 HD 信 DATE 會多一天 |
| 2026-12-09 | Actimize 只看 Backup、Summary；缺一個顯示黃色 | Urgent 是異常通知；避免只收到 Summary 就顯示綠色 |
| 2026-12-09 | 看板網址公開 | 使用者確認內容不是機密 |
