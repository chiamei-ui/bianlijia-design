# bianlijia-design

台塑便利家（智慧補充站）品牌設計規範的 AI skill，給 Claude Code 等 AI agent 使用。

安裝後，請 AI 製作台塑便利家的機台螢幕廣告、LINE 圖文選單、社群圖卡、簡報、網頁、貼紙或機台貼膜時，AI 會先讀這份規範，照品牌色、字型與 Logo 規則出稿，並在出稿前跑一次檢查清單。

## 包含什麼

- **品牌核心與語氣**：核心價值、品牌個性、Slogan、文案慣例
- **品牌色**：主色藍 `#0057B7`、CTA 橘 `#FFA000`、CTA 藍綠 `#00A0BB`、CTA 綠 `#5CBEB2`、輔助色 `#D4EAED`、`#EFEFED`、`#FFFFFF`，含 Pantone、CMYK、RGB 與文字對比實算
- **字型**：Noto Sans CJK TC（網頁用 Noto Sans TC）
- **Logo 與水精靈標誌**：橫式、直式、直書、Logo｜智慧補充站、水精靈標誌三種版本；藍色版 SVG 與白色版 PNG；使用與禁用規則、最小尺寸
- **版位尺寸**：補充站機台螢幕廣告頁、待機頁下方列、LINE 圖文選單與推播、社群 icon、社群貼文、簡報
- **機台尺寸與貼膜**：v1 洗寶機台外尺寸；機台貼膜（含 v2 水精靈機台各面可改區）、遮擋螢幕板、立牌尺寸
- **角色**：6 個便利家版角色（北極熊、海豹、海龜、亮寶、安哥、洗寶）的去背 PNG、造型與使用規則
- **社群與行銷圖**：藍白分割構圖、標題字、同心弧線與泡泡、節慶圖、雙品牌露出
- **元件**：按鈕配色與文字色規則、機台操作畫面版型
- **出稿檢查清單**

```
bianlijia-design/
├── SKILL.md                         # 入口：核心規則、品牌色、讀檔指引、出稿檢查
├── references/
│   ├── brand-core.md                # 色、字、Logo、語氣、對比
│   ├── components.md                # 按鈕、CTA、網頁元件
│   ├── pending.md                   # 待補資料與暫行做法
│   └── surfaces/
│       ├── platform-sizes.md        # 數位版位、機台外尺寸、貼膜與實體物尺寸
│       └── social.md                # 社群與行銷圖：構圖、標題字、裝飾、節慶、雙品牌
└── assets/
    ├── catalog.md                   # 素材目錄與選用規則
    ├── characters/                  # 6 個便利家版角色去背 PNG（800×800）
    └── logo/
        ├── bianlijia-logo-horizontal.svg
        ├── bianlijia-logo-vertical.svg
        ├── bianlijia-logo-vertical-text.svg
        ├── bianlijia-logo-smart-refill.png
        ├── shuijingling.svg
        ├── shuijingling-with-logo.svg
        ├── shuijingling-badge.svg
        └── white/                   # 白色版 PNG（藍底、深色照片用）
```

## 安裝

本 skill **必須同時安裝 [ecoco-design](https://github.com/chiamei-ui/ecoco-design-skill)**。兩個品牌共用的設計細節（注意力與資訊分層、介面克制與一致性、社群與行銷圖共用做法、對比門檻、鍵盤焦點、游標、減少動態、膠囊按鈕留白、網頁四種寬度檢查、出稿共用檢查）放在 ecoco-design 裡，本 skill 用相對路徑 `../ecoco-design/references/shared/` 讀取。所以：

- 兩個資料夾要放在同一層（例如都在 `~/.claude/skills/` 下）。
- ecoco-design 的資料夾名稱**必須是 `ecoco-design`**（不是 GitHub 上的 repo 名稱 `ecoco-design-skill`）。
- 本 skill 的資料夾名稱建議用 `bianlijia-design`。

> 本 skill 只從 ecoco-design 讀 `references/shared/`，不會套用 ECOCO 的品牌色或 Logo（跟 ECOCO 合辦的雙品牌圖除外）。

### macOS / Linux

直接 clone 到 skills 資料夾：

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/chiamei-ui/bianlijia-design.git ~/.claude/skills/bianlijia-design
git clone https://github.com/chiamei-ui/ecoco-design-skill.git ~/.claude/skills/ecoco-design
```

或 clone 到別處再用 symlink 連過去：

```bash
git clone https://github.com/chiamei-ui/bianlijia-design.git ~/src/bianlijia-design
git clone https://github.com/chiamei-ui/ecoco-design-skill.git ~/src/ecoco-design
ln -s ~/src/bianlijia-design ~/.claude/skills/bianlijia-design
ln -s ~/src/ecoco-design ~/.claude/skills/ecoco-design
```

### Windows

直接 clone（PowerShell）：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
git clone https://github.com/chiamei-ui/bianlijia-design.git "$env:USERPROFILE\.claude\skills\bianlijia-design"
git clone https://github.com/chiamei-ui/ecoco-design-skill.git "$env:USERPROFILE\.claude\skills\ecoco-design"
```

或 clone 到別處再用 junction 連過去（junction 不需要系統管理員權限）：

```powershell
git clone https://github.com/chiamei-ui/bianlijia-design.git "$env:USERPROFILE\src\bianlijia-design"
git clone https://github.com/chiamei-ui/ecoco-design-skill.git "$env:USERPROFILE\src\ecoco-design"
cmd /c mklink /J "$env:USERPROFILE\.claude\skills\bianlijia-design" "$env:USERPROFILE\src\bianlijia-design"
cmd /c mklink /J "$env:USERPROFILE\.claude\skills\ecoco-design" "$env:USERPROFILE\src\ecoco-design"
```

### 確認安裝

開新的 Claude Code session，輸入 `/` 應該看得到 `bianlijia-design` 與 `ecoco-design`。也可以確認這個檔案存在：

```
~/.claude/skills/bianlijia-design/../ecoco-design/references/shared/accessibility.md
```

### 更新

```bash
cd ~/.claude/skills/bianlijia-design && git pull
cd ~/.claude/skills/ecoco-design && git pull
```

## 觸發方式

提到下列字眼時，AI 會自動使用本 skill：

台塑便利家、便利家、智慧補充站、補充站、水精靈、洗寶、洗衣精機台、REFILL TODAY

也可以直接輸入 `/bianlijia-design` 指定使用。

> ECOCO 品牌的設計請用 ecoco-design；兩個品牌的色票與 Logo 不混用（合辦的雙品牌圖除外）。

### 使用範例

```
幫我做一張台塑便利家補充站機台的螢幕廣告，主題是「自備空瓶 5 元就能買」，要符合機台螢幕尺寸。
```

```
做一個便利家 LINE 官方帳號的圖文選單，六格：找補充站、操作教學、商品介紹、成為站長、常見問題、聯絡客服。
```

```
我要做 v2 水精靈機台正面貼膜的新版面，可以改的區域有多大？Logo 要放哪個版本？
```

## 待補資料（部分值是暫定）

本 skill 有些項目還沒有官方資料，完整清單與暫行做法見 [`references/pending.md`](references/pending.md)。重點：

- **品牌手冊版本**：目前依據的 CIS PDF 可能不是最新版，設計部重新匯出後要回頭核對頁碼與色值。
- **還沒有的素材**：純字樣 Logo、「POWERED BY 台塑生醫」背書標誌單獨檔案、正式 3D 角色（製作中，暫無可用檔，**不要用 AI 生成**；先用 `assets/characters/` 的平面版）。
- **暫定的規則**：內文文字色（標題用主色藍，內文暫用取樣的深灰）、焦點色（暫用主色藍）、網頁字型、後台／工具畫面的色彩面積、元件細部規範（按鈕尺寸、圓角、卡片、表單等）。
- **待確認的尺寸**：v1 洗寶機台深度（67cm 與 87cm 兩個數字並列）、印刷物出血與色彩模式。

規範檔中以 **【官方】**、**【慣例】**、**【暫定】** 標示每條規則的依據；標 **【暫定】** 的值在正式資料補上後會修改。

## 授權與使用限制

保留所有權利；Logo、水精靈標誌與品牌素材屬台塑便利家所有，僅限授權的品牌設計用途。
