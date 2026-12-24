# 課堂表現（teach-class-score）

> 跨 Agent 的專案藍圖（AGENTS.md 開放標準），每個 session 都會讀。Claude Code 由 `CLAUDE.md` 的 `@AGENTS.md` 載入本檔。

## 專案簡介

課堂大螢幕的觸控加減分系統，課堂上正在使用。前端是純靜態檔（GitHub Pages，沒有建置流程），後端是單一 Google Apps Script Web App（`gas/Code.js`，用 clasp 管理），資料存在 Google 試算表 `ClassScoreDB`，每班一個分頁。登入可用手機掃碼（密碼不出現在大螢幕）或在大螢幕直接輸入。登入後另有操作紀錄、CSV 匯出、幸運抽籤、課堂資訊圖表與考卷檢討（原 `exam-review` 專案併入，該專案已退場）。

## 待辦

- [ ] 驗逾時自動登出：`_Settings` 的 `SessionDurationMinutes` 暫改 `1`，開著抽籤或考卷檢討視窗等它歸零，確認視窗被關掉、回到 QR 登入畫面，驗完改回 `45`
- [ ] PWA manifest（192／512／maskable 圖示可由 `assets/class-score-logo.svg` 輸出）

## 專案專屬規則

違反會壞掉、測不出來或悄悄失效的約束。成因與實測經過在 Obsidian 筆記。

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

- 試算表 `ClassScoreDB` 與 GAS 專案 `ClassScoreBackend` 都放在雲端硬碟的本專案資料夾。它們的 ID 不寫進文件，要用時看本機的捷徑檔 `ClassScoreDB.gsheet`／`ClassScoreBackend.gscript`
- 兩個捷徑檔內容是 doc id 與 script id，已 gitignore。日後再把雲端檔搬進專案資料夾，要同步補 gitignore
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

**資料結構與寫入**

- 班級分頁欄位固定 `座號 / 姓名 / 分數`（A/B/C 欄）。加欄位前先確認 `handleGetClassData` 與 `handleUpdateScore` 的欄位索引
- `_` 開頭的分頁是系統保留，不出現在班級清單：`_Settings`（`Password`／`SessionDurationMinutes`／`ExamFolderId`，key 比對不分大小寫）、`_Log`（操作紀錄）
- `_Log` 欄位：`時間 / 班級 / 座號 / 姓名 / 動作 / 變動 / 變動後分數 / 操作裝置`；動作目前只有「加減分」與「建立班級」
- `_Log` 的裁切在 `appendLog` 內（超過 5000 筆刪最舊 500 筆）。新增寫紀錄的路徑不必另外處理；改成批次寫入就要自行補上裁切
- 「操作裝置」只存 session token 前 8 碼，用來區分登入裝置。系統是單一共用密碼，無法識別個別教師
- 先讀後寫的試算表操作（`handleUpdateScore`、`handleCreateClass`）必須以 `LockService` 加鎖，否則連點時併發請求互相覆蓋、漏算分數
- `update_score` 單次變動量限 ±10 分
- 班級名稱不可以 `_` 或 `'` 開頭，不可含 `: \ / ? * [ ]`；前後端都要驗

**CSV 匯出**

- CSV 開頭必須補 UTF-8 BOM，否則 Excel 開啟中文變亂碼
- 防 Excel 公式注入的前置單引號必須放行純數字：`= + - @` 開頭要中和，但 `-3` 這種負分加了單引號會變文字、無法加總。判斷式在 `csvEscapeCell`
- 匯出只用畫面上已載入的資料（`state.students`／`state.currentLogs`），不另打 API；紀錄匯出的範圍與筆數跟著紀錄視窗當下的設定

**介面**

- 深色系介面。學生卡片調分採樂觀更新，配放大縮小與綠／紅變色
- 頁首寬度有預算：`.tabs-container` 的 `max-width` 是 `clamp(160px, calc(100vw - 920px), 40vw)`，`920px` 是左側 logo、右側按鈕列、內距與留白的總和，右側加寬多少這個常數就加多少。往頁首加東西前，先在 1920 與 1366 兩種寬度、8 個班級下量過不會擠掉登出鈕
- 頁首右側是「幸運抽籤」＋「課堂資訊 ▾」選單＋「考卷檢討」＋計時器＋登出。資訊圖表一律加進 `#infographic-menu` 當選單項目，不拆回獨立按鈕
- 選單以觸控為主：項目高約 45px；點選單外、按 Esc、點項目都會收起；手機版（≤768px）改成往右展開，否則超出畫面左緣
- 學生卡片寬度只由 `.student-grid` 的 `minmax(140px, 1fr)` 決定，不加 media query 覆寫。再調窄前先確認 5 字姓名不溢出（`scrollWidth > clientWidth`）、加減分鈕仍好按（目前各約 61px）
- 加減分的回饋刻意不對稱：加分播完整鼓勵動畫（`playPraiseAnimation`，分數用 `score-pulse-up`），扣分只留低調的 `score-pulse`，不慶祝
- 鼓勵動畫圖層的 `z-index` 必須高於 `.updating` 的載入遮罩（2）與轉圈（3）
- `.student-card` 用 `overflow: visible` 讓特效衝出卡片，所以載入遮罩 `.updating::after` 必須自帶 `border-radius: inherit`
- 每次加分建立獨立的 `.praise-layer`，1.4 秒後自行移除，連點互不打斷；`.card-praise` 於 `animationend` 移除，監聽器要過濾 `animationName`（子元素動畫會冒泡）
- 動畫一律尊重 `prefers-reduced-motion: reduce`
- 超出畫面的裝飾元素要自己裁掉水平溢出，不能靠 `body { overflow-x: hidden }`（手機瀏覽器照樣撐大整頁）。背景光暈包在 `.bg-glow-layer`（`overflow-x: clip`），不可改成 `overflow: hidden`：垂直也被裁，桌機捲軸消失、版面位移 8px。手機版的 flex 列一律允許換行。改版面後在 400px 寬量 `document.documentElement.scrollWidth` 等於 `clientWidth`

**音效**

- 加分音效用 Web Audio API 即時合成（`playPraiseSound`），不放音檔、不引外部資源；扣分不出聲
- 音符定義在 `PRAISE_CHIME_NOTES`（頻率／延遲／衰減／相對音量各自獨立），總長約 1.5 秒，與鼓勵動畫等長
- 包封必須是兩段式（快速落到延音位準，再拉長尾音）。單段指數衰減在前 0.3 秒就幾乎聽不見，把衰減時長調大不會讓聲音變長
- 改音效長度後必須重測連點疊音的峰值確認不削波，並同步拉寬 `PRAISE_SOUND_MIN_GAP_MS`
- `AudioContext` 延遲建立，只在點擊中 `resume()`；沒有 Web Audio 的瀏覽器靜靜不播，不影響加分
- 介面刻意不放靜音開關，要關就改 `PRAISE_SOUND_ENABLED`

**前端相依**

- QR Code 函式庫在登入關鍵路徑，必須本地載入（`vendor/qrcode.min.js`），不可改回 CDN
- FontAwesome 維持 CDN，但必須帶 `integrity` 與 `crossorigin`；升級時同步更新 SRI hash（`https://api.cdnjs.com/libraries/font-awesome/<版本>?fields=sri`）。Google Fonts 的 CSS 是動態產生的，無法用 SRI
- 不引入第三方檔案或外部請求來做特效：中籤慶祝沿用 `.praise-star`，不用 `canvas-confetti`

**品牌標誌**

- Logo 與 favicon 一律手寫 SVG，不用生圖技能（同一張圖要撐住 16px 分頁圖標與登入畫面的大尺寸）。發光用 `radialGradient` 疊底，不用 `feGaussianBlur`；鏤空用 `<mask>` 做成真的挖空，這張圖是透明底，拿底色方塊假裝會在淺色分頁列上現形
- logo 與互相的連結是和 `teach-math-web`、`teach-math-games`、`teach-math-exam`、`teach-class-tools` 一組的，不單方面改

**資訊圖表（`infographics/`）**

- 整個 `infographics/` 不進版控：spec 與提示詞含教師個人資料，而這個 repo 是公開的。目錄只靠雲端硬碟保存，沒有版本保護，誤刪誤改無法用 git 復原，動之前想清楚
- 個資進了公開 repo 就回不來：事後清除（2026-08-29 做過，刪除重建 repo）追不回已被 clone、抓取或快取的副本。評估新的個資風險時把這點算進去
- 供圖的是 `infographics/private/`，經雲端硬碟同步成 Drive 私有資料夾（權限只有擁有者）。前端要圖一律走 `get_infographic`，後端驗過 session 才回 base64
- 圖表資料夾的 ID 不寫進 repo 的任何檔案，存在 GAS 的指令碼屬性 `INFOGRAPHIC_FOLDER_ID`。屬性沒設（或那個資料夾已失效、已丟垃圾桶）時，後端從 `ClassScoreDB` 所在的資料夾往下找 `infographics/private` 並自動記下來（`getInfographicFolder`）。所以 `infographics/private/` 不可改名或搬走；同一層也不要留第二個叫 `private` 的資料夾
- `get_infographic` 的 key 必須走 `INFOGRAPHIC_FILES` 白名單，並用 `hasOwnProperty` 檢查。絕不可把前端傳來的字串當檔名，否則登入者能讀出該資料夾的任意檔案
- alt 文字放 `infographics/private/meta.json`，隨圖從 Drive 取回，絕不可寫進前端或 repo（教師簡歷的 alt 本身就是個資）。`app.js` 的 `INFOGRAPHICS` 只准放標題
- `meta.json` 讀不到或壞掉只會少 alt，不可讓圖開不起來（`readInfographicAlt` 一律回空字串，前端退回用標題）
- 換圖或加圖四處同步，key 必須一致：Drive 資料夾放檔、`meta.json` 補 alt、`gas/Code.js` 的 `INFOGRAPHIC_FILES`、`app.js` 的 `INFOGRAPHICS`
- 圖檔先壓成 WebP q85 再放進 Drive（約 1.5 MB → 80–95 KB），直接送 PNG 每次開圖要等好幾秒
- 圖顯示在 `#modal-infographic`，沒有獨立檢視頁。`.infographic-image` 必須同時被 `max-width` 與 `max-height: calc(88vh - 190px)` 夾住，否則 1366×768 上 modal 超出畫面
- 同一次登入內圖只抓一次（`state.infographicCache`，登出時由 `clearLocalSession` 清掉）。連點不同項目時用 `state.infographicPending` 丟棄較早的回應
- 重生用 `yaml-infographic` 技能，風格固定 `global:paper_warm@1.2.0`，`baked` 模式，畫布固定 1:1 1024×1024（文字生在圖上，事後裁切會切到字）。生圖走 `draw` 技能的 `draw.py`，`--quality high`；提示詞長且含引號，用小腳本讀檔送進去，不從 shell 展開
- `baked` 的字與數字由生圖模型畫，沒有防呆：重生後逐字核對整張圖、點名每個必要字串都在，並回頭確認 `meta.json` 與 spec 的 alt 仍屬實
- 圖示的語意也要逐個審（曾把「舉出錯誤」畫成紅勾，台灣課堂紅勾是正確）。brief 要正面指定符號的形狀與它該被讀成什麼
- brief 的固定寫法：圖示要明講「完全留白、不得有任何字母、數字或符號」；要鮮豔時限定「只有圖示本體上色，卡片與底板維持奶白」；標題的 title 與 note 兩行明講「同留在底板上」
- spec 的 `output.final_path` 寫真實路徑 `source/final-png/<key>.png`。前三張 spec 寫成根目錄檔名，`verify_output.py` 對它們會報 `E_OUTPUT_MISSING`，重生時順手修
- `paper_warm` 偏好的字型（jf open 粉圓／GenSenRounded TW）本機沒裝。`baked` 不受影響；改回 `plate` 模式字型會退回微軟正黑體

**考卷檢討**

考卷 PPT／PDF 放在 Drive 的 `考卷檢討` 資料夾，分享設定是「知道連結的人可檢視」（教室電視不登入 Google）。所以連結本身就是秘密：

- 考卷資料夾 ID 絕不可寫進本 repo 的任何檔案，只放 `_Settings` 的 `ExamFolderId`；後端錯誤訊息也不可帶出它
- `ClassScoreDB` 與它所在的資料夾都不可分享（Drive 權限往下繼承，子項目無法移除繼承來的權限）。試算表一旦可被他人讀取，密碼與考卷資料夾 ID 同時外流
- 密碼、登入時長、考卷資料夾 ID 一律以 `ClassScoreDB` 的 `_Settings` 為準。`exam-review` 的舊後台與舊設定試算表已刪，不要去找
- 考卷資料夾本身仍在使用，不可刪
- `list_exam_files` 只回檔名與一次性 handle，不回 `fileId` 與網址。handle 對 fileId 的對應表以 `exam_files_<session>` 存在 `CacheService`，登出時刪除；Drive 網址只在點下檔案時由 `get_exam_file_url` 發出
- `get_exam_file_url` 查 handle 必須用 `hasOwnProperty`（防 `constructor` 這類原型屬性）
- 清單上限 300 個檔案、深度 4 層：對應表要塞進單一 cache 值（上限 100 KB），放寬前先算容量
- 點檔案時要在點擊當下先 `window.open("about:blank")` 再導向，並設 `opener = null`；等 fetch 回來才開分頁會被彈出視窗封鎖擋掉
- 關閉考卷視窗就清掉畫面上的檔名（`clearExamTreeView`），清單只留在 `state.examTree` 供同一次登入重開，登出時兩者都清。開關視窗、重新整理、登出都讓 `state.examEpoch` +1，作廢飛行中的回應
- 擋不住的殘留風險：教師開檔後網址列被人抄走。這是當初接受的取捨

**幸運抽籤（`raffle.js`）**

移植自 `teach-class-tools`，兩邊已經分岔，各自維護，不互相同步程式碼。

- 名單一律取 `state.students`，不另打 API。開視窗前確認 `state.studentsClass === state.currentClass`，否則切換分頁到資料回來之前會抽到上一班
- 加分一律走 `changeScore`（回傳 `Promise<boolean>`，後端確認才是 `true`），不在 `raffle.js` 另寫 `update_score`：樂觀更新、`_Log`、失敗復原、動畫與音效都在那條路上，中籤畫面的「已加 N」靠它在失敗時扣回
- 名單、紀錄與設定存 `localStorage`（key `class_score_raffle_v1`），只存座號與時間戳，絕不存姓名；姓名登入後由 `state.students` 組字。存的是「已抽出的座號」而非剩餘名單。每次開視窗都重讀（`loadRaffleStore`），讀不到或壞掉就當沒紀錄
- 登出時 `clearRaffleState` 只清記憶體與畫面（含 canvas 上的姓名），不刪 `localStorage`
- `raffle.byClass` 必須是 `Object.create(null)`（班級名稱可以叫 `constructor`）
- 「一次抽 N 位」N 位都必須是動畫抽出來的：轉盤停下後指針逐格往前掃、拉霸依序停在每位、翻牌翻滿 N 張。不退回「抽一位再隨機補齊」
- 計時器與動畫幀一律走 `raffleLater`／`raffleFrame`，不直接 `setTimeout`／`requestAnimationFrame`：關視窗時 `abortRaffle` 以 `raffle.epoch` 作廢排隊中的回呼
- 動畫一律以時間計算，不可寫成「每幀乘一次摩擦係數」（教室電視常低於 30fps，以幀計算會轉兩倍久）。轉盤約 3 秒停下，看 `RAFFLE_WHEEL_FRICTION`；拉霸看 `RAFFLE_SLOT_SPIN_MS`
- 中籤畫面開著時 `raffle.isDrawing` 維持 `true`（鎖住開始、重置、模式、人數），按「完成」才解鎖
- `RAFFLE_SLOT_ITEM_PX` 必須與 `.raffle-slot`／`.raffle-slot-item` 的 CSS 高度一致，否則拉霸停在兩格之間
- 轉盤 canvas 以 800×800 繪製、邏輯尺寸 400；長姓名靠 `fillText` 的 `maxWidth` 壓扁

**本機測試**

- 靜態伺服器用 `.claude/launch.json`（不進 git，port 8777）。直接開 `file://` 或預覽窗格常拿到舊的 `app.js`
- 繞過登入：在 Console 覆寫 `window.fetch` 當假後端（依 `action` 回假資料，回應形狀 `{ ok: true, status: 200, json: async () => … }`），再呼叫 `storeSession("假token", 45)` 與 `enterSystem()`。不要手動拆 `#desktop-view` 的 `hidden`，路由會把它加回去，幾何量測全變 0
- session 只存記憶體，整頁 reload 就登出。改了 CSS 要重載，就替換 `<link>` 的 `href` 加 `?v=`
- 窗格未顯示時頁面被節流：CSS 動畫時間軸不前進、`animationend` 不派送、`setTimeout` 與 rAF 不觸發、截圖 timeout。量測腳本寫成同步（用 `img.complete`／`naturalWidth`）；驗幾何用 `document.getAnimations()` 手動設 `currentTime`；驗事件用合成 `AnimationEvent`。音訊不受此限
- `card.getAnimations()` 不含子元素動畫，要加 `{subtree: true}`
- 測抽籤：暫時把 `raffleLater = fn => fn()`、`let t = performance.now(); raffleFrame = fn => fn(t += 1e5)`，整段同步跑完，測完換回。假時間戳必須遞增，否則轉盤停不下來、堆疊爆掉
- 不用 Bash heredoc 寫含反斜線的程式碼（`\\t`、`\\r\\n`、`\\u` 會被吃掉一層，正規表示式靜靜壞掉）。用 Edit／Write，或在 Python 裡用 `chr(92)`

**版本控制**

- `.clasp.json`（在專案根目錄，含 scriptId）與 `app.js` 的 `/exec` 網址可以進 git。個人認證檔 `~/.clasprc.json` 留在家目錄，絕不可進專案目錄；OAuth token 與金鑰不進 git
- commit 身分用 GitHub noreply（`252014858+changyiwu@users.noreply.github.com`）。設定在 repo 層級的 `git config`，新電腦 clone 後要重設一次
- 2026-08-29 之前 clone 的副本一律作廢（當天改寫歷史並刪除重建 GitHub repo）。在別台電腦接手先 `git fetch`，`git rev-list HEAD..origin/main` 與反向都沒有分歧才繼續；有分歧就重新 clone，不在舊 clone 上 pull 或 push
- PowerShell 下的多行 commit 訊息先寫進暫存檔，再 `git commit -F <檔案>`。不用 `git commit -F - @'...'@`：here-string 會被當成 pathspec，commit 失敗，後面的 `git push` 還回「Everything up-to-date」
- `handoff.md` 不進 git，跨電腦只靠雲端硬碟同步：換電腦前確認雲端硬碟同步完成，光看 `git log` 不夠

## 工作約定

- 同步：GitHub `changyiwu/teach-class-score`（公開）；Obsidian 筆記 `teach-class-score/專案工作流程.md`。
- 開工先讀 `handoff.md`，收工整份重寫。它不進 git，只放下一個 session 要用的事。
- 本檔只放長期有效的規則。歷史、決策理由、踩坑經過寫 Obsidian 筆記，或看 `git log`。
- 回應與文件用繁體中文。產出放 `output/`，不進 git。
