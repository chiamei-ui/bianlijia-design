# 台塑便利家 元件規則

> CIS 只定義到色票與 Logo，**沒有元件規範**（按鈕尺寸、圓角、表單、卡片、導覽都沒有）。
> 本檔只寫有依據或品牌負責人已決定的部分；其餘照 `pending.md` 的暫行做法，並在回報裡註明「元件規範待補」。
> 品牌無關的細節（焦點、游標、減少動態、膠囊留白）照 `ecoco-design` 的共用檔：
> [`../../ecoco-design/references/shared/accessibility.md`](../../ecoco-design/references/shared/accessibility.md)、
> [`../../ecoco-design/references/shared/pill-padding.md`](../../ecoco-design/references/shared/pill-padding.md)。

---

## 按鈕與 CTA

**形狀【慣例】：** 膠囊形（兩端全圓）。依據：CIS p.15、p.16 的「HERE」按鈕；CIS p.3 品牌個性標籤；`10_上機圖\水精靈補充站廣告頁_1080x1920.jpg` 的橘色標籤。
膠囊按鈕有圖示時，留白照 [`pill-padding.md`](../../ecoco-design/references/shared/pill-padding.md) 的公式算，文字包在 `<span class="label">` 裡。

**配色【官方色＋品牌負責人決定】：**

| 按鈕 | 底色 | 文字 | 對比 | 規則 |
|---|---|---|---|---|
| 主行動 | 橘 `#FFA000` | 深色 `#000000` | 10.28 | 一畫面只有一個；**一律深色字**，不用白字（2.04） |
| 次要行動 | 藍綠 `#00A0BB` | 深色 `#000000` | 6.75 | 白字 3.11 只限 ≥ 24px 或 ≥ 18.67px 粗體 |
| 次要行動 | 綠 `#5CBEB2` | 深色 `#000000` | 9.46 | 不用白字（2.22） |
| 主色按鈕（藍底區以外） | 主色 `#0057B7` | 白 `#FFFFFF` | 6.89 | 可用；CIS 沒有把主色列為 CTA 色，用前想一下是否該用 CTA 色 |

- **【暫定】** hover 不加深底色、也不換色（CIS 沒有 hover 色，自己調深淺等於新增色碼）；改用陰影加深或上移 2px，並照共用檔加 `motion-reduce:` 版本。
- 深色字 `#000000` 是暫定值（`brand-core.md` 第 2.2 節）。

---

## 焦點色 **【暫定】**

CIS 沒有定義焦點色。暫用主色 `#0057B7`：

```
focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[#0057B7] focus-visible:ring-offset-2
```
| 焦點框 | 底色 | 對比（非文字 ≥ 3:1） |
|---|---|---|
| `#0057B7` | 白 `#FFFFFF` | 6.89 |
| `#0057B7` | `#EFEFED` | 5.99 |
| `#0057B7` | `#D4EAED` | 5.51 |
| 白 `#FFFFFF` | 主色 `#0057B7`（藍底區） | 6.89 |

藍底區改白色 ring：`focus-visible:ring-white focus-visible:ring-offset-[#0057B7]`。
膠囊按鈕 CSS 的 `--focus` 用 `#0057B7`，藍底區用 `#FFFFFF`。

---

## 其他元件 **【待補】**

卡片、表單、導覽、表格、badge、toast、圓角大小、陰影、間距：CIS 沒有規範，設計部尚未提供。
暫行做法（照 `pending.md`）：
- 只用本 skill 的 7 個品牌色與 `brand-core.md` 2.2 節的文字色，不新增色碼。
- 結構與互動照共用檔（焦點、游標、減少動態）。
- 做完在回報裡列出「這次自訂了哪些元件樣式」，給設計部收斂成正式規範。

機台 UI 的實際稿在 Adobe XD（需要時向設計部索取），本 skill 尚未整理。
