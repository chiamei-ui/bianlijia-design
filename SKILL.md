---
name: bianlijia-design
description: 台塑便利家（智慧補充站）品牌設計規範：品牌色、字型、Logo 與水精靈標誌、便利家版角色、社群圖構圖、補充站機台螢幕與操作畫面、社群與 LINE 版位尺寸、機台貼膜尺寸。製作台塑便利家的機台螢幕廣告、LINE 圖文選單、社群圖卡、簡報、網頁、貼紙或機台貼膜時使用；查詢便利家版位尺寸時也使用。觸發詞：台塑便利家、便利家、智慧補充站、補充站、水精靈、洗寶、洗衣精機台、REFILL TODAY。
---

# 台塑便利家 Design Skill

> 本檔是台塑便利家設計工作的**唯一入口**。先讀本檔，再依要做的東西讀 `references/`。
>
> **本 skill 需要同時安裝 `ecoco-design`**：品牌無關的共用細節（注意力與資訊分層、介面克制與一致性、社群與行銷圖共用做法、對比門檻、鍵盤焦點、游標、減少動態、膠囊按鈕留白、四種寬度、既有專案流程、出稿共用檢查）放在 `ecoco-design/references/shared/`，本 skill 用相對路徑 `../ecoco-design/references/shared/` 引用，兩個資料夾要並排放在同一層（例如都在 `~/.claude/skills/` 下）。
>
> **只用本 skill 的色票與 Logo。** 不要套 ECOCO 的品牌色、元件配色或 Logo；`ecoco-design` 只讀 `references/shared/` 這個資料夾。唯一例外是跟 ECOCO 合辦的雙品牌圖，照 `references/surfaces/social.md`「雙品牌露出」。

---

## 品牌是什麼

台塑便利家是洗劑補充站品牌，副品名「智慧補充站」，機台上標示「POWERED BY 台塑生醫」（CIS p.13）。使用者自備空瓶，在機台補充洗衣精、洗潔精（`10_上機圖\v1_20251021_brand_01.jpg`）。

- 品牌核心價值：科技感、親民感、永續價值（CIS p.2）
- 品牌個性：理性、親切、可靠、永續感（CIS p.3）
- Slogan：`REFILL TODAY RENEW TOMORROW`／今天補充。為明天留住美好（CIS p.4）

完整說明與語氣見 `references/brand-core.md`。

> 「CIS p.N」指 CIS 手冊（台塑便利家-CIS_20260119.pdf）第 N 頁（指 PDF 頁序；頁面右下角印的頁碼是 N−5，例如 p.7 印「2」，對照時以 PDF 頁序為準）。
> 其他沒寫出處的檔案路徑（例如 `10_上機圖\`）是品牌素材資料夾（台塑便利家行銷素材，向設計部索取）內的相對位置。
> 目前以這份 PDF 為準；`.ai` 檔比 PDF 新，設計部重新匯出 PDF 後要回頭核對本 skill（見 `references/pending.md`）。

---

## 核心規則

1. **主色是藍 `#0057B7`**（Pantone 2935 C，CIS p.8）。機台螢幕、LINE、行銷圖可以大面積用主色藍當底。**【暫定】** 若做便利家的後台或工具畫面，改成中性淺色為主、主色藍只點在重點上（CIS 沒有後台規範，見 `references/pending.md`）。
2. **橘色按鈕留給主行動**：最重要的行動用橘 `#FFA000`，其他行動用藍綠 `#00A0BB` 或綠 `#5CBEB2`。
   - 網頁、LINE 選單、一般畫面：橘色按鈕一畫面一顆。
   - 機台操作畫面：兩個選項同等重要、使用者必須二選一時（例如「會員補充／非會員補充」），可以兩顆橘色並排。
   - 社群與行銷圖：橘色另外可用在標題關鍵字與 STEP 標籤，行動按鈕仍只有一顆。
3. **橘色按鈕一律白字**（品牌決定，優先於共用檢查的對比門檻）：白字在 `#FFA000` 上只有 2.04:1，所以一定要粗體大字，小字說明不放在橘底上。藍綠、綠底優先用深色字（規則見 `references/components.md`）。
4. **Logo 只放白、主色藍、淺色底；黑白應用限純黑／純白，黑底只用白色版**（CIS p.9）。禁止放在橘、藍綠、綠等飽和色底（CIS p.9）。主色藍與節慶深藍底用白色版 Logo。
5. **字型只用 Noto Sans CJK TC**，中英文同一套（CIS p.11）。
6. **不用漸層**：一般圖卡、機台螢幕、LINE 一律純色，也不加光暈；只有節慶形象圖（例如聖誕賀圖）可以用漸層和光暈。
7. **淺色背景用 CIS 輔助色** `#EFEFED`、`#D4EAED` 或白，不混用其他品牌的背景色。
8. **便利家有 6 個正式角色**：北極熊、海豹、海龜、亮寶、安哥、洗寶，都穿白 T 加藍色水滴 e。只用 `assets/characters/` 的檔案，AI 不要自己畫、生成或改衣服（見 `assets/catalog.md`）。
9. **節慶也維持藍色系**：底色用主色藍、夜空深藍或淺藍，不換成紅、橘大色塊（見 `references/surfaces/social.md`）。
10. **沒有依據的規範不要編**：`references/pending.md` 列的項目還沒有官方資料，遇到時照該檔的暫行做法，並在回報裡註明。

---

## 品牌色（不可更動）

```
主色    #0057B7  Pantone 2935 C   → Logo、主視覺、主色藍底
CTA 橘  #FFA000  Pantone 1375 C   → 主行動按鈕；社群圖的標題關鍵字、STEP 標籤（白色粗體大字）
CTA 藍綠 #00A0BB  Pantone 632 C    → 次要行動、強調
CTA 綠  #5CBEB2  Pantone 7472 C   → 次要行動、強調
輔助    #D4EAED  Pantone 628 C    → 背景、區塊鋪陳
輔助    #EFEFED  Pantone Cool Gray C → 背景、區塊鋪陳
輔助    #FFFFFF  Pantone White    → 背景
```
出處：CIS p.8。CMYK、RGB 與對比實算表見 `references/brand-core.md`。

---

## 依要做的東西讀哪個檔

| 要做的東西 | 讀 |
|---|---|
| 任何便利家設計（必讀） | `references/brand-core.md`（色、字、Logo、語氣、對比） |
| 按鈕、CTA、網頁元件 | `references/components.md` |
| 社群圖、行銷圖、節慶圖、雙品牌圖（構圖、標題字、弧線泡泡） | `references/surfaces/social.md` |
| 機台操作畫面（站點頁、選擇、付款、補充） | `references/components.md`「機台操作畫面」 |
| 機台螢幕廣告、LINE 圖文選單、社群圖、簡報、機台貼膜、貼紙的尺寸 | `references/surfaces/platform-sizes.md` |
| Logo 檔、水精靈標誌、輔助圖形、角色 | `assets/catalog.md` |
| 遇到沒有規範的地方 | `references/pending.md` |
| 任何便利家設計（必讀）：注意力上限、資訊分層、工作流 | [`../ecoco-design/references/shared/attention-hierarchy.md`](../ecoco-design/references/shared/attention-hierarchy.md) |
| 任何便利家設計（必讀）：少框少粗字、裝飾克制、圖示素材來源、引導提示與遮罩排版、一致性、有草稿就照草稿、避免 AI 味 | [`../ecoco-design/references/shared/ui-restraint.md`](../ecoco-design/references/shared/ui-restraint.md) |
| 做社群圖、行銷圖、LINE 選單（必讀）：姊妹版、教學圖、輪播、角色位置、照片不壓字、入口選版 | [`../ecoco-design/references/shared/social-design.md`](../ecoco-design/references/shared/social-design.md) |
| 共用細節：對比算法、焦點、游標、減少動態 | [`../ecoco-design/references/shared/accessibility.md`](../ecoco-design/references/shared/accessibility.md) |
| 共用細節：膠囊按鈕留白 | [`../ecoco-design/references/shared/pill-padding.md`](../ecoco-design/references/shared/pill-padding.md) |
| 共用細節：網頁四種寬度檢查 | [`../ecoco-design/references/shared/responsive-check.md`](../ecoco-design/references/shared/responsive-check.md) |
| 改既有專案（不是從零做） | [`../ecoco-design/references/shared/existing-project.md`](../ecoco-design/references/shared/existing-project.md)；品牌 token 檔＝`references/brand-core.md`，對比表＝`references/brand-core.md`「對比」 |

---

## 工作流程

1. 使用者有給草稿 → 照草稿做成可編輯版，不重新設計（共用檔 `ui-restraint.md` 第 7 節）。確認要做的東西與尺寸 → 讀 `references/surfaces/platform-sizes.md`
2. 讀 `references/brand-core.md`，套色、字型、Logo
3. 有按鈕或網頁元件 → 讀 `references/components.md`
4. 需要 Logo、水精靈標誌或角色 → 從 `assets/` 取檔，照 `assets/catalog.md` 選版本
5. 做出稿檢查（下方兩份都要勾）；能截圖就截圖自己看一次

---

## 出稿檢查

### 便利家專屬
- [ ] 色碼只用本檔「品牌色」7 個與 `references/brand-core.md` 列出的文字色，沒有其他品牌色（例外：雙品牌圖照 `references/surfaces/social.md` 第 5 節；節慶夜景的深藍照第 4 節）
- [ ] 橘色按鈕一畫面一顆；機台上同等重要的二選一才可以兩顆
- [ ] 橘色按鈕是白色粗體大字，橘底上沒有小字；藍綠底用白字時要 ≥ 24px 或 ≥ 18.67px 粗體；綠底不用白字（2.22:1）
- [ ] Logo 沒有放在橘、藍綠、綠底上；藍底、黑底用白色版；沒有改比例、改色、加框、加透明度（CIS p.10）
- [ ] Logo 四周有明顯留白，沒有比最小尺寸小（直式 46px／25mm、橫式 21px／52mm，CIS p.7）
- [ ] 字型是 Noto Sans CJK TC（網頁用 Noto Sans TC，見 `references/brand-core.md`）
- [ ] 一般圖卡、機台螢幕、LINE 沒有漸層與光暈（只有節慶形象圖可以用）
- [ ] 「POWERED BY 台塑生醫」只出現在機台上（CIS p.13）
- [ ] 機台螢幕廣告底部留給黑底操作提示列（見 `references/surfaces/platform-sizes.md`）
- [ ] 角色是便利家版（白 T 加藍色水滴 e；不是 ECOCO 的白 T 新版亮寶〔胸前橘色 e〕，也不是黃手套、紅吊帶褲的經典版），用 `assets/characters/` 或設計部提供的檔案，沒有 AI 生成或改衣服；雙品牌圖照設計部提供的組合
- [ ] 社群圖：底色是藍色系（ECOCO 主辦的雙品牌圖除外）；有用弧線時從角落出血；標題照 `references/surfaces/social.md`；節慶圖沒有換成紅、橘大色塊
- [ ] 淺底上的標題用主色藍，內文用深灰，沒有用純黑

### 共用項目
- [ ] 逐項勾 [`../ecoco-design/references/shared/pre-ship-checklist.md`](../ecoco-design/references/shared/pre-ship-checklist.md)（注意力與工作流、克制與一致性、對比門檻、鍵盤焦點、四種寬度、游標、減少動態、Hover 回饋、膠囊按鈕留白、瞇眼與灰階測試）。焦點色用 `references/components.md` 寫的值。
