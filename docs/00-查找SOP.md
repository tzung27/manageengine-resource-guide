# ManageEngine 產品技術資源導覽 — 查找 SOP

| | |
| --- | --- |
| **版本** | 1.0（整理日期 2026-09-07） |
| **連結驗證日** | 2026-09-02 |
| **適用對象** | 新加入的技術同仁 |
| **文件範圍** | 只教怎麼找，不重複產品功能細節 |

> 每個產品的實際連結請開對應的產品文件（共 50 份）。

## 0. 三分鐘上手

1. 先把下面「萬用入口」加進書籤。
2. 記住一條心法：**官網資源＝產品前綴＋固定檔名**。
3. 要查特定產品時，直接開該產品的專屬文件。

## 1. 核心心法：產品前綴 ＋ 固定檔名

ManageEngine 官網不是用選單組織的，而是用固定檔名。只要知道產品的路徑前綴，接上下列檔名就能直接跳到目標頁，不必在網站上點來點去。

| 想找什麼 | 接哪個檔名 | 實測覆蓋率 | 404 時的備援 |
| --- | --- | --- | --- |
| 功能介紹 | {前綴}/features.html | 45 / 48 | 回產品頁看側邊選單 |
| 技術支援與提問表單 | {前綴}/support.html | 47 / 48 | 走支援入口網開案 |
| 索取報價 | {前綴}/get-quote.html | 44 / 48 | 走 Store 或原廠業務 |
| 系統需求 | {前綴}/system-requirements.html | 35 / 48 | 查說明文件的 System Requirements 章節 |
| 安裝程式下載 | {前綴}/download.html | 多數 | 改試 free-trial.html，或查下載中心 |
| 資源中心 | {前綴}/resources.html | 17 / 48 | 用全站白皮書與影音中心 |
| 架構圖 | {前綴}/architecture.html | 5 / 48 | 查說明文件的 Architecture 章節 |

> 覆蓋率是 2026-09-02 對 48 個主要產品路徑逐一發送請求的實測結果。覆蓋率低的檔名（資源中心、架構圖）不要當標準路徑用，先查產品文件確認有沒有。

## 1.1 陷阱一：產品改名，路徑不改

這是最常見的找不到原因。

| 現在的產品名 | 官網路徑仍是 |
| --- | --- |
| Endpoint Central | `/products/desktop-central` |
| Log360 | `/log-management` |
| OpManager | `/network-monitoring` |
| OpManager Nexus | `/it-operations-management` |
| PAM360 | `/privileged-access-management` |
| Access Manager Plus | `/privileged-session-management` |
| ADSelfService Plus | `/products/self-service-password` |
| Identity360 | `/identity-management` |

## 1.2 陷阱二：新舊產品掛在不同層級

早期產品在 `/products/` 底下，後來的產品直接掛根目錄。同一個功能族群也可能分屬兩種，例如 `/products/eventlog`（舊）與 `/log-management`（新）。拿不準就查產品文件的前綴欄位。

## 2. 萬用入口

| 入口 | 連結 | 什麼時候用 |
| --- | --- | --- |
| 全產品總覽 | https://www.manageengine.com/products.html | 產品頁 URL 的權威來源，也是確認產品前綴最快的方法 |
| 下載中心 | https://www.manageengine.com/download.html | 全部產品的安裝程式與試用註冊連結 |
| 產品文件中心 | https://www.manageengine.com/productdocument.html | 全部產品的說明文件與管理員手冊入口 |
| 技術支援總覽 | https://www.manageengine.com/support.html | Classic／Premium 差異與各產品支援信箱 |
| 線上商店 | https://store.manageengine.com/ | 方案、價格與線上下單；沒有版本比較頁的產品從這裡看 |
| Pitstop 社群與 KB | https://pitstop.manageengine.com/portal/en/kb | 開案前先搜這裡，多數安裝與升級問題已有官方 KB |
| 支援入口網（開案） | https://support.manageengine.com/portal/en/newticket | 建立技術支援案件，需先登入 ManageEngine 帳號 |
| 雲端服務狀態 | https://status.manageengine.com/ | SaaS 版異常時先確認是否為全球性事故 |

## 3. 八類資源的用途與查找邏輯

### 3.1　功能架構

**用途**　確認產品能做什麼、部署拓樸長什麼樣、適合什麼情境。提案與 POC 前的第一站。

**去哪找**

- 功能介紹：`{前綴}/features.html`
- 架構圖只有 5 個產品有獨立頁：ServiceDesk Plus、EventLog Analyzer、ADAudit Plus、Firewall Analyzer、Patch Connect Plus
- Log360 的架構圖檔名特殊：`/log-management/log360-architecture.html`
- OpManager 與 PAM360 的架構圖在說明文件內

**注意**

- 其餘產品沒有架構圖行銷頁，要進說明文件的 Architecture 或 Getting Started 章節，別在行銷頁繞。

### 3.2　安裝文件

**用途**　從下載、安裝到安裝後設定的完整實作依據。

**去哪找**

- 安裝程式：`{前綴}/download.html`，部分產品改叫 `free-trial.html`
- ServiceDesk Plus 與 AssetExplorer 要先在 sdpondemand 註冊帳號才拿到安裝檔
- Patch Manager Plus 與 Remote Access Plus 走各自的獨立子網域
- 安裝與安裝後設定教學一律在說明文件，總表在產品文件中心
- 系統需求：`{前綴}/system-requirements.html`

**注意**

- 官網只放最新版。要指定舊版本，走 Pitstop 開案或請原廠支援提供。
- 八成安裝失敗來自規格或作業系統版本不符，動手前先對一次系統需求。

### 3.3　授權版本說明

**用途**　報價前確認版本差異、計價單位與授權模式。

**去哪找**

- 版本比較頁沒有統一命名，實測只有 7 個產品有：OpManager、OpManager Nexus、Applications Manager、OpUtils（兩份）、ServiceDesk Plus Cloud，以及 Log360 的更新記錄
- 沒有比較頁的產品：一律從 Store 的產品頁看方案差異
- 索取報價：`{前綴}/get-quote.html`
- OpManager 的授權方式說明寫得最完整，可當理解其他產品的範本

**注意**

- 授權模式為年度訂閱，或永久授權加 AMS（年度維護），兩種都要問清楚。
- 計價單位隨產品不同：裝置數、技術員數、使用者數、Log 量。
- 支援等級（Classic 或 Premium）會直接影響報價，提案時先確認客戶要哪一種。

### 3.4　免費測試授權

**用途**　讓客戶自己試，是推進案子最有效的一步。

**去哪找**

- 試用下載：與安裝程式同一個連結
- 免費工具（不需授權）：https://www.manageengine.com/free-tools.html

**注意**

- 標準試用期 30 天。Endpoint Central 與 OpManager 的下載頁明載 30-day free trial，其他產品以各自下載頁標示為準。
- 試用期間功能通常不設限，例如 Endpoint Central 試用可管理不限數量的端點。
- **免費版的限制不寫在下載頁**，要查該產品的版本比較頁或 Store。例如 OpManager 免費版限 3 台裝置。
- 官網未公告試用延長規則；實務上透過原廠業務或代理商申請。

### 3.5　Demo Site

**用途**　客戶不想裝、或內部要快速熟悉介面時最省時間。

**去哪找**

- 26 個 `demo.*` 網域可直接開，多數用 guest 或預設帳號登入
- 命名規則大致是 `demo.{產品名去空格小寫}.com`，但有例外：Applications Manager 是 `demo.appmanager.com`
- 沒有 Demo 網域的產品：走產品頁的 Request Demo 表單，或請原廠與代理商安排
- 已知預約表單：ServiceDesk Plus、Log360、ADManager Plus、Applications Manager 用 `{前綴}/demo.html`；OpManager 用 `demo-form.html`

**注意**

- Demo 是原廠共用環境，**不要在裡面改設定或留客戶資料**。
- 要展示客戶自己的資料，請改用試用環境。

### 3.6　原廠線上技術客服

**用途**　客戶或自己卡住時的正式求援管道。

**去哪找**

- 建立案件：https://support.manageengine.com/portal/en/newticket
- 案件清單與狀態追蹤：https://support.manageengine.com/portal/en/home
- 產品層級提問表單：`{前綴}/support.html`（全線只有 AppCreator 與 Endpoint Central EDR 沒有）

**注意**

- **Classic 支援**：Email 與線上對話，區域營業時間，8 小時內回覆確認。
- **Premium 支援**：加上電話、專屬聯絡人、升級管道；週一至週五 24 小時，3 小時內回覆確認；關鍵事件 24/7；另含客戶入口網、健康檢查、4 小時訓練與客製開發。
- 產品頁的對話窗多為售前諮詢。技術問題請開案，才有案號可追。
- 開案前先搜 Pitstop KB；SaaS 版異常先看服務狀態頁，確認不是全球性事故。

### 3.7　Support 信箱查詢

**用途**　寄信比開案快，但信箱格式不規則，猜錯會退信。

**去哪找**

- 官網全站支援頁列出全部產品信箱：https://www.manageengine.com/support.html
- 各產品的支援頁 `{前綴}/support.html` 也會列出自己的信箱
- 業務詢價：`sales@manageengine.com`

**注意**

- **兩種格式並存，不要猜。**
- 格式一 `support@{產品}.com`：`support@admanagerplus.com`、`support@adauditplus.com`、`support@servicedeskplus.com`、`support@log360.com`、`support@eventloganalyzer.com`
- 格式二 `{縮寫}-support@manageengine.com`：`opmanager-support@`、`endpointcentral-support@`、`pam360-support@`
- 格式二的縮寫**不可預測**：Applications Manager 是 `appmanager-`、Firewall Analyzer 是 `fwanalyzer-`、Network Configuration Manager 是 `ncm-`。
- 雲端版多半有獨立信箱（`endpointcentralcloud-`、`mdmcloud-`、`patchcloud-`、`vmpcloud-` 等），寄錯會被轉單而拖慢時間。
- 每個產品的正確信箱已寫在對應的產品文件裡，直接查那份就好。

### 3.8　其他資源

**用途**　簡報素材、白皮書、影片、訓練與社群。

**去哪找**

- 產品資源中心：`{前綴}/resources.html`（僅 17 個產品有），內含白皮書、影片、Datasheet、案例
- 全站白皮書：https://www.manageengine.com/products/white-papers.html
- 影音中心：https://www.manageengine.com/video-lounge.html
- 客戶案例：https://www.manageengine.com/case-studies.html
- 分析師報告：https://www.manageengine.com/analyst-reports.html
- 獎項與認證：https://www.manageengine.com/awards.html
- 教育訓練：https://www.manageengine.com/training.html
- 原廠認證：https://www.manageengine.com/training/certification.html
- 原廠學習平台 Academy：https://www.manageengine.com/academy/
- 整合外掛市集：https://marketplace.manageengine.com/
- 社群與 KB：https://pitstop.manageengine.com/portal/en/community

**注意**

- **官網沒有可公開下載的 PPT 簡報檔。** 簡報素材的優先順序：產品 Datasheet → 資源中心的 Solution Brief → 白皮書 → 研討會錄影。正式簡報檔請走原廠或代理商索取。
- 目前只有 Endpoint Central 有獨立 datasheet 頁，其他產品的 Datasheet 藏在資源中心裡。
- **注意**：宣傳資料上的 `learn.manageengine.com` 目前無法解析，原廠學習平台請用 https://www.manageengine.com/academy/。
- 非官網管道（PeerSpot、Reddit r/sysadmin、Spiceworks）在查實務踩雷點時常比官方 KB 更快命中。

## 4. 查找流程（照這三步走）

1. **定位產品前綴**　查該產品的專屬文件，或打開全產品總覽點進去看網址。
2. **接上目標檔名**　依第 1 節的表格決定檔名。
3. **404 就走備援**　文件類回產品文件中心，商務類回 Store；都找不到就用網站地圖，或 Google 搜 `site:manageengine.com 關鍵字`。

## 5. 常見卡關與解法

| 症狀 | 原因 | 解法 |
| --- | --- | --- |
| 產品改名後找不到頁面 | 路徑仍用舊名 | 查「改名對照表」 |
| 自己拼的網址 404 | 該產品沒有這個檔名 | 對一次覆蓋率欄，改走備援路徑 |
| 目錄型網址回 403 | 官網擋目錄索引（如 `/kb/`、`/how-to/`） | 從產品頁側邊選單點進去 |
| 說明文件在主站 404 | 部分頁面只存在特定語系 | 換語系前綴試 `/in/`、`/uk/`、`/au/`；Browser Security Plus 的文件就只在 `/in/` |
| 找不到免費版限制 | 下載頁不寫這件事 | 查版本比較頁或 Store |
| 寄 support 信被退 | 信箱格式與縮寫不規則 | 查產品文件的信箱欄位，或官網全站支援頁 |
| 客戶說 SaaS 服務壞了 | 可能是全球性事故 | 先看雲端服務狀態頁再決定要不要開案 |

## 6. 新人第一週上手清單

- **第 1 天**　讀完本文件；把萬用入口加書籤；打開全產品總覽認 8 大方案分類。
- **第 2 天**　確認自己負責的方案別（ITOM／IAM＋SIEM／PAM／UEMS／USM），把該組產品的前綴抄一遍。
- **第 3 天**　實際開 3 個 Demo Site 點過一輪，熟悉介面用語。
- **第 4 天**　下載一套產品裝起來（建議 OpManager 或 Endpoint Central），走完安裝到基本設定。
- **第 5 天**　註冊 Pitstop 與原廠學習平台 Academy 帳號；熟悉支援入口網介面（先不要開測試案件，避免佔用原廠資源）。

## 7. 文件維護

- 官網改版頻繁，建議**每季**重跑一次連結檢查，並更新覆蓋率數字與驗證日期。
- 產品改名或新產品上市時，更新改名對照表與對應的產品文件。
- 產品文件的「本產品特別注意」是實戰累積的欄位，踩到新的坑就補進去。

## 附註：資料來源與已知限制

- 產品清單與安裝程式連結取自官網自維護的全產品總覽與下載中心，屬官方權威來源。
- 說明文件連結、Demo 網域、架構圖、系統需求、資源中心、版本比較頁與各全站入口，皆於 2026-09-02 逐一發送請求確認回應 200。
- 本套文件中出現的 407 條連結已於 2026-09-07 全部重新實測，回應皆為 200。
- 各產品 support 信箱於 2026-09-07 自各產品支援頁逐一擷取；Applications Manager 與 Analytics Plus 取自官網全站支援頁。
- DEX Manager Plus、Endpoint Central EDR、AppCreator 三項官網未列出專屬信箱，已在各自文件中註明改走支援入口網。
- 覆蓋率數字為 48 個主要產品路徑的實測結果，不含 MSP 版與 Site24x7 系列。
- 試用延長規則、多數產品免費版的具體限制，官網未公告，需洽原廠或代理商確認。
- 未收錄：MSP／MSSP 專用版、Site24x7 系列（獨立網域）、AlarmsOne／CloudDNS／CloudSpend（純 SaaS 小型產品）。
