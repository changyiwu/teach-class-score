# 課堂表現（teach-class-score）

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

課堂大螢幕的觸控加減分系統，課堂上正在使用。前端是純靜態檔（GitHub Pages，沒有建置流程），後端是單一 Google Apps Script Web App（`gas/Code.js`，用 clasp 管理），資料存在 Google 試算表 `ClassScoreDB`，每班一個分頁。登入可用手機掃碼（密碼不出現在大螢幕）或在大螢幕直接輸入。登入後另有操作紀錄、CSV 匯出、幸運抽籤、課堂資訊圖表與考卷檢討（原 `exam-review` 專案併入，該專案已退場）。

## 待辦

- [ ] 驗逾時自動登出：`_Settings` 的 `SessionDurationMinutes` 暫改 `1`，開著抽籤或考卷檢討視窗等它歸零，確認視窗被關掉、回到 QR 登入畫面，驗完改回 `45`
- [ ] PWA manifest（192／512／maskable 圖示可由 `assets/class-score-logo.svg` 輸出）

## 專案專屬規則

違反會壞掉、測不出來或悄悄失效的約束。成因與實測經過在 Obsidian 筆記。

**動手前先讀**

以下細節不在本檔，做到哪一塊才讀哪一份。新增規則時也照這個分法放。

| 要做的事 | 先讀 |
|---|---|
| 改試算表欄位、後端讀寫、操作紀錄、CSV 匯出 | `docs/資料與匯出.md` |
| 改版面、樣式、動畫、音效、Logo | `docs/介面與音效.md` |
| 換圖、加圖、重生資訊圖表，或改圖表視窗 | `docs/資訊圖表.md` |
| 改考卷清單或開檔流程 | `docs/考卷檢討.md` |
| 改幸運抽籤（`raffle.js`） | `docs/幸運抽籤.md` |
| 在本機開頁面、繞過登入、量版面、測動畫 | `docs/本機測試.md` |

**範圍**

- 功能面是刻意縮減的，不是還沒做完。班級改名與刪除、分數重設、姓名與座號的編輯一律在試算表手動做，介面不提供。這些曾實作後移除，要取回翻 commit `0ac5807`（編輯姓名、重設分數、刪除班級）與 `aea2c04`（編輯座號）

**部署與驗證**

- 更新 GAS 只用 `clasp redeploy <既有部署 ID>`，不可用 `clasp deploy`（會產生新網址）。部署 ID 是 `app.js` 的 `GAS_API_URL` 裡 `/s/` 與 `/exec` 之間那一段；clasp 是 3.x，`redeploy` 即 `update-deployment`
- 前後端協定綁在一起：改動 action 時，`clasp push`＋`redeploy` 與 `git push` 要一起做
- 驗線上版本直接抓檔案比對，不信 GitHub Pages 的 builds API（會延遲數分鐘仍回報舊 commit）
- 用 curl 測 GAS `/exec`：`curl -sL -H "Content-Type: text/plain" -d '<json>' <網址>`。一定要 `-L`，而且不可加 `--post301`／`--post302`／`--post303`：Google 會 302 轉到 `script.googleusercontent.com`，那一段要用 GET 取，硬用 POST 會回 411 或「找不到網頁」。這樣只測得到不需登入的 action（`create_pairing`、`login`）
- 需登入的 action 無法從外部驗證：未帶 session 一律回 401，分不出「沒權限」與「action 不存在」
- 前端上線後，教室大螢幕第一次開啟先按 `Ctrl + Shift + R`：`index.html` 引用的 `app.js`／`raffle.js`／`style.css` 沒有版本參數，會吃到舊快取

**雲端資產**

- 試算表 `ClassScoreDB` 與 GAS 專案 `ClassScoreBackend` 都放在雲端硬碟本專案資料夾的 `cloud/`。它們的 ID 不寫進文件，要用時看本機的捷徑檔 `cloud/ClassScoreDB.gsheet`／`cloud/ClassScoreBackend.gscript`
- 捷徑檔內容是 doc id 與 script id，`cloud/` 整個已 gitignore。日後再把雲端檔搬進專案，一律放 `cloud/`；`.gsheet`／`.gscript` 以外的類型不可放在別處，gitignore 擋不到
- 搬動這兩個檔案不影響運作，不必 redeploy：clasp 認 `scriptId`，後端取試算表走 `openById`（找不到才用檔名全 Drive 搜尋）
- GAS 專案是獨立式的，不是綁在試算表裡；它與試算表是兩個 Drive 檔案，搬動要分別處理

**登入與安全**

- 密碼放 `_Settings` 分頁；讀不到（那一列被刪或留空）就拒絕登入，不設任何退回值。session 由後端以 `CacheService` 管理，時長看 `_Settings` 的 `SessionDurationMinutes`（預設 45 分鐘），前端從登入回應取得，不可硬編碼
- 登入採配對通道：大螢幕向後端申請 `pairId`（放進 QR Code，視為公開）與 `pollKey`（只留在大螢幕）。手機只送密碼、拿不到 token；token 只交付給握有 `pollKey` 的大螢幕，且只交付一次
- session token 一律由後端產生（`Utilities.getUuid()`），前端不得自行產生
- session token 只存記憶體，不進 `localStorage`／`sessionStorage`（後者會被「重新開啟已關閉的分頁」帶回來）。重新整理或關分頁即登出。啟動時 `clearLocalSession` 會清掉舊版留在 `localStorage` 的 `session_token`／`session_expiry`
- 登出（含逾時與 401）必須關閉所有 modal（`z-index` 高過登入畫面，會蓋住 QR Code），並清掉教師簡歷圖的 `<img src>`（含個資）
- 防暴力破解：單一配對通道密碼錯 5 次即作廢；全域 10 分鐘內失敗超過 15 次啟動 2 秒節流
- 後端不提供查詢 session 是否有效的端點，避免被用來探測
- 前端 API 請求一律用 `text/plain` 的 POST，避免 CORS preflight

**資料寫入**

- 先讀後寫的試算表操作（`handleUpdateScore`、`handleCreateClass`）必須以 `LockService` 加鎖，否則連點時併發請求互相覆蓋、漏算分數

**前端相依**

- QR Code 函式庫在登入關鍵路徑，必須本地載入（`vendor/qrcode.min.js`），不可改回 CDN
- FontAwesome 維持 CDN，但必須帶 `integrity` 與 `crossorigin`；升級時同步更新 SRI hash（`https://api.cdnjs.com/libraries/font-awesome/<版本>?fields=sri`）。Google Fonts 的 CSS 是動態產生的，無法用 SRI
- 不引入第三方檔案或外部請求來做特效：中籤慶祝沿用 `.praise-star`，不用 `canvas-confetti`

**資訊圖表的個資**

- 整個 `infographics/` 不進版控：spec 與提示詞含教師個人資料，而這個 repo 是公開的。目錄只靠雲端硬碟保存，沒有版本保護，誤刪誤改無法用 git 復原，動之前想清楚
- 個資進了公開 repo 就回不來：事後清除（2026-08-29 做過，刪除重建 repo）追不回已被 clone、抓取或快取的副本。評估新的個資風險時把這點算進去
- 供圖的是 `infographics/private/`，經雲端硬碟同步成 Drive 私有資料夾（權限只有擁有者）。前端要圖一律走 `get_infographic`，後端驗過 session 才回 base64
- 圖表資料夾的 ID 不寫進 repo 的任何檔案，存在 GAS 的指令碼屬性 `INFOGRAPHIC_FOLDER_ID`。屬性沒設（或那個資料夾已失效、已丟垃圾桶）時，後端從 `ClassScoreDB` 所在的資料夾往下找 `infographics/private` 並自動記下來（`getInfographicFolder`）。但 `ClassScoreDB` 現在在 `cloud/`，這條自動尋找已找不到圖表，線上全靠已記下的屬性：屬性遺失或圖表資料夾換新時，要手動把新 ID 填進指令碼屬性。`infographics/private/` 不可刪除重建；同一層也不要留第二個叫 `private` 的資料夾
- `get_infographic` 的 key 必須走 `INFOGRAPHIC_FILES` 白名單，並用 `hasOwnProperty` 檢查。絕不可把前端傳來的字串當檔名，否則登入者能讀出該資料夾的任意檔案
- alt 文字放 `infographics/private/meta.json`，隨圖從 Drive 取回，絕不可寫進前端或 repo（教師簡歷的 alt 本身就是個資）。`app.js` 的 `INFOGRAPHICS` 只准放標題

**考卷檢討的保密**

考卷 PPT／PDF 放在 Drive 的 `考卷檢討` 資料夾，分享設定是「知道連結的人可檢視」（教室電視不登入 Google）。所以連結本身就是秘密：

- 考卷資料夾 ID 絕不可寫進本 repo 的任何檔案，只放 `_Settings` 的 `ExamFolderId`；後端錯誤訊息也不可帶出它
- `ClassScoreDB` 與它所在的資料夾都不可分享（Drive 權限往下繼承，子項目無法移除繼承來的權限）。試算表一旦可被他人讀取，密碼與考卷資料夾 ID 同時外流
- 密碼、登入時長、考卷資料夾 ID 一律以 `ClassScoreDB` 的 `_Settings` 為準。`exam-review` 的舊後台與舊設定試算表已刪，不要去找
- 考卷資料夾本身仍在使用，不可刪
- `list_exam_files` 只回檔名與一次性 handle，不回 `fileId` 與網址。handle 對 fileId 的對應表以 `exam_files_<session>` 存在 `CacheService`，登出時刪除；Drive 網址只在點下檔案時由 `get_exam_file_url` 發出
- `get_exam_file_url` 查 handle 必須用 `hasOwnProperty`（防 `constructor` 這類原型屬性）
- 關閉考卷視窗就清掉畫面上的檔名（`clearExamTreeView`），清單只留在 `state.examTree` 供同一次登入重開，登出時兩者都清。開關視窗、重新整理、登出都讓 `state.examEpoch` +1，作廢飛行中的回應

**幸運抽籤的資料**

- 加分一律走 `changeScore`（回傳 `Promise<boolean>`，後端確認才是 `true`），不在 `raffle.js` 另寫 `update_score`：樂觀更新、`_Log`、失敗復原、動畫與音效都在那條路上，中籤畫面的「已加 N」靠它在失敗時扣回
- 名單、紀錄與設定存 `localStorage`（key `class_score_raffle_v1`），只存座號與時間戳，絕不存姓名；姓名登入後由 `state.students` 組字。存的是「已抽出的座號」而非剩餘名單。每次開視窗都重讀（`loadRaffleStore`），讀不到或壞掉就當沒紀錄
- 登出時 `clearRaffleState` 只清記憶體與畫面（含 canvas 上的姓名），不刪 `localStorage`

**版本控制與改檔**

- `.clasp.json`（在專案根目錄，含 scriptId）與 `app.js` 的 `/exec` 網址可以進 git。個人認證檔 `~/.clasprc.json` 留在家目錄，絕不可進專案目錄；OAuth token 與金鑰不進 git
- commit 身分用 GitHub noreply（`252014858+changyiwu@users.noreply.github.com`）。設定在 repo 層級的 `git config`，新電腦 clone 後要重設一次
- 2026-08-29 之前 clone 的副本一律作廢（當天改寫歷史並刪除重建 GitHub repo）。在別台電腦接手先 `git fetch`，`git rev-list HEAD..origin/main` 與反向都沒有分歧才繼續；有分歧就重新 clone，不在舊 clone 上 pull 或 push
- PowerShell 下的多行 commit 訊息先寫進暫存檔，再 `git commit -F <檔案>`。不用 `git commit -F - @'...'@`：here-string 會被當成 pathspec，commit 失敗，後面的 `git push` 還回「Everything up-to-date」
- `handoff.md` 不進 git，跨電腦只靠雲端硬碟同步：換電腦前確認雲端硬碟同步完成，光看 `git log` 不夠
- 不用 Bash heredoc 寫含反斜線的程式碼（`\\t`、`\\r\\n`、`\\u` 會被吃掉一層，正規表示式靜靜壞掉）。用 Edit／Write，或在 Python 裡用 `chr(92)`

## 工作約定

- 同步：GitHub `changyiwu/teach-class-score`（公開）；Obsidian 筆記 `teach-class-score/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
