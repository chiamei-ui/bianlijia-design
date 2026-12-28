# 待補資料與暫行做法

> 這些項目還沒有官方資料。**不要自己編規範**；遇到時照「暫行做法」，並在回報裡註明用了暫行做法。
> 資料補上後，更新對應檔案並從本表移除。

| # | 待補項目 | 由誰補 | 暫行做法 | 影響的檔案 |
|---|---|---|---|---|
| 1 | CIS PDF 重新匯出：PDF 修改時間 2025-07-18，`.ai` 是 2026-01-19，PDF 可能不是最新版 | 設計部 | 以現有 PDF 為準 | 全部（頁碼、色值） |
| 2 | 原始 Logo SVG 重新匯出成 `#0057B7`（原檔是 `#0066B5`） | 設計部 | 用本 skill `assets/logo/` 已改色的 SVG | `assets/` |
| 3 | 純字樣 Logo（只有「台塑便利家」五個字，CIS p.6 有出現）的藍、白 SVG＋PNG | 設計部 | 不使用純字樣版，改用橫式 Logo | `assets/catalog.md` |
| 4 | 「POWERED BY 台塑生醫」背書標誌單獨檔案 | 設計部 | 需要時向設計部要檔，不要自己拼字 | `assets/catalog.md` |
| 5 | Logo 淨空「1X」的 X 定義 | 設計部 | 四周保留明顯空白，不讓文字或圖形貼近 Logo | `brand-core.md` 第 5 節 |
| 6 | 便利家版角色的檔案：平面版與 3D 版去背檔、各角色名稱與個性設定 | 設計部 | 造型與構圖規則已定（`assets/catalog.md`）；檔案向設計部索取，拿不到就不放角色，不要生成 | `assets/catalog.md` |
| 7 | 元件規範（按鈕尺寸、圓角、卡片、表單、導覽、表格、badge） | 設計部；機台 UI 可從 XD 稿整理 | 機台操作畫面照 `components.md` 的版型；其他只用品牌色，結構照共用檔；回報列出自訂了哪些樣式 | `components.md` |
| 8 | 內文文字色、次要文字色的正式色值 | 設計部 | 標題用主色藍，小標 `#4D4D4D`、內文 `#666666`（從作品取樣） | `brand-core.md` 2.2 節 |
| 9 | 焦點色 | 設計部 | 暫用主色 `#0057B7`，藍底區用白色 | `components.md` |
| 10 | 網頁字型 | 設計部確認 | 網頁用 Google Fonts `Noto Sans TC` | `brand-core.md` 第 4 節 |
| 11 | 輔助圖形的精確規格（圓點間距、弧線粗細） | 設計部 | 弧線、泡泡的位置與配色照 `surfaces/social.md`；粗細照既有作品目測 | `assets/catalog.md`、`surfaces/social.md` |
| 12 | v1 洗寶機台深度：資料夾寫 D67cm，貼膜檔名寫 87cm | 工程或設計部 | 兩個數字都列出，不擇一 | `surfaces/platform-sizes.md` |
| 13 | 主標展示字的字型名稱 | 設計部 | 先用 Noto Sans CJK TC 最粗字重 Black，描邊照 `surfaces/social.md` 第 2 節 | `surfaces/social.md` |
| 14 | 印刷物出血、色彩模式、解析度 | 設計部 | 照印刷廠規格 | `surfaces/platform-sizes.md` |
| 15 | 機台 UI、LINE 開發頁的 XD 稿整理 | 有 XD 權限的人匯出或截圖 | 機台版型先照 `components.md`「機台操作畫面」；LINE 開發頁未納入 | `components.md` |
| 16 | 後台／工具畫面的色彩面積規則（CIS 只有行銷應用範例） | 設計部或品牌負責人確認 | 中性淺色（白、`#EFEFED`）為主，主色藍只點在標題關鍵字、選中項的圖示、單一次要按鈕；選中項用 `#D4EAED` 實心底加粗字 | `SKILL.md` 核心規則 1、`brand-core.md` 2.3 節 |
| 17 | 節慶夜景深藍的正式色值 | 設計部 | 用取樣值約 `#004482`（從已發布的中秋賀圖取樣，非官方色票）；設計部有提供底圖時照底圖 | `surfaces/social.md` 第 4 節 |
