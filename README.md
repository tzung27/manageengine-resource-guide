# ManageEngine 產品技術資源導覽

ManageEngine 官網資源的查找 SOP 與 50 份產品文件，給新加入的技術同仁快速入門用。
**只教怎麼找，不重複產品功能細節。**

**線上版：https://tzung27.github.io/manageengine-resource-guide/**

---

## 三個入口

| 入口 | 用途 | 連結 |
| --- | --- | --- |
| 查找 SOP | 先讀這份。查找邏輯、八類資源用途、命名陷阱、新人第一週清單 | [線上閱讀](https://tzung27.github.io/manageengine-resource-guide/#sop)／[Markdown](docs/00-查找SOP.md) |
| 50 份產品文件 | 查特定產品的取得路徑，可搜尋、可單份列印 | [線上閱讀](https://tzung27.github.io/manageengine-resource-guide/#catalog)／[Markdown](docs/00-文件索引.md) |
| 官網資源索引 | 依資源類型分頁的完整連結索引，中英文可切換 | [線上閱讀](https://tzung27.github.io/manageengine-resource-guide/#hub) |

教學簡報：[PDF](slides/ManageEngine-資源導覽簡報.pdf)（15 頁）／[PPTX](slides/ManageEngine-資源導覽簡報.pptx)（含講者備忘稿）

## 核心心法

官網不是用選單組織的，而是用固定檔名。**官網資源的網址 ＝ 產品網址 ＋ 固定檔名。**

```
https://www.manageengine.com/network-monitoring/        + features.html
https://www.manageengine.com/products/desktop-central/  + features.html
```

| 想找什麼 | 接哪個檔名 | 實測覆蓋率 |
| --- | --- | --- |
| 功能介紹 | `features.html` | 45 / 48 |
| 技術支援與提問表單 | `support.html` | 47 / 48 |
| 索取報價 | `get-quote.html` | 44 / 48 |
| 系統需求 | `system-requirements.html` | 35 / 48 |
| 資源中心 | `resources.html` | 17 / 48 |
| 架構圖 | `architecture.html` | 5 / 48 |

兩個最常踩的陷阱：**產品改名但網址沒改**（Endpoint Central 仍是 `/products/desktop-central`、Log360 是 `/log-management`），以及**新舊產品掛在不同層級**（早期產品在 `/products/` 底下，後期直接掛根目錄）。

## 產品文件（50 份）

每份固定九個章節：功能架構、安裝文件、授權版本說明、免費測試授權、Demo Site、原廠線上技術客服、Support 信箱、其他資源、本產品特別注意。

| 方案別 | 數量 | 說明 |
| --- | --- | --- |
| ITOM | 8 | IT 營運管理 |
| IAM | 8 | 身分與存取管理 |
| SIEM | 8 | 資安監控 |
| PAM | 4 | 特權帳號管理 |
| UEMS | 16 | 統一端點管理與安全 |
| USM | 3 | 統一服務管理 |
| ANA | 2 | IT 分析 |
| LOW | 1 | 低程式碼開發 |

完整清單見 [docs/00-文件索引.md](docs/00-文件索引.md)。

## 資料怎麼來的、有什麼限制

- 產品清單與安裝程式連結取自官網自維護的全產品總覽與下載中心，屬官方權威來源。
- 說明文件、Demo 網域、架構圖、系統需求、資源中心、版本比較頁與各全站入口，皆逐一發送請求確認回應 200。文件中出現的 **407 條連結已全部重新實測通過**。
- 各產品 support 信箱自各產品支援頁逐一擷取，未自行拼湊。信箱有 `support@{產品}.com` 與 `{縮寫}-support@manageengine.com` 兩種格式，且縮寫不可預測。
- 覆蓋率數字為 48 個主要產品路徑的實測結果，不含 MSP 版與 Site24x7 系列。
- 未收錄：MSP／MSSP 專用版、Site24x7 系列（獨立網域）、AlarmsOne／CloudDNS／CloudSpend。
- 試用延長規則與多數產品免費版的具體限制，官網未公告，需洽原廠或代理商確認。
- 原廠學習平台請用 `https://www.manageengine.com/academy/`；宣傳資料上的 `learn.manageengine.com` 目前無法解析。

## 維護

官網改版頻繁，建議**每季**重跑一次連結檢查，並更新覆蓋率數字與驗證日期。產品改名或新產品上市時，更新改名對照表與對應的產品文件。

網站是**單一頁面**：查找 SOP、50 份產品文件與官網資源索引全部在 `index.html`，用左側選單切換，右上角可切中英文與深淺配色，每個區段都能單獨複製 Markdown 或列印。

本倉庫是發佈用的副本；修改內容請同步更新 `docs/` 下的 Markdown 與 `index.html`。

---

版本 1.0　·　整理日期 2026-09-07　·　連結驗證日 2026-09-02 與 2026-09-07

本倉庫僅彙整 ManageEngine 官方網站的公開資源取得路徑。ManageEngine 為 Zoho Corporation 之商標，本倉庫與原廠無隸屬關係。
