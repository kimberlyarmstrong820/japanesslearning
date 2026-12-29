# 日本語練習（Japanese daily practice）

每日日文練習嘅網頁版，可以**朗讀短文**。

## 功能

- 📅 **首頁係月曆**（星期一至五），有 🌸 嘅日子撳入去就係嗰日嘅練習；下面仲有全部練習清單
- 每日頁有「← 月曆」同前一日／後一日
- 櫻花＋日本城背景（深色模式會變夜景）
- 🔊 **讀全篇**：用瀏覽器內置嘅日文語音（Web Speech API）朗讀短文，讀緊嗰句會 highlight
- 撳任何一句 → 由嗰句開始讀
- 速度調校（0.5×–1.3×）
- 詞彙、文法例句、答案都有 🔊 掣
- 振假名開／關
- 🔁 **今日動詞**：每課揀一個動詞，列晒 8 個基本形（普通／丁寧 × 肯定／否定 × 現在／過去）加て形同ている，有測驗模式
- 📒 **動詞表**：首頁有個掣（網址 `#verbs`），列晒以前每課學過嘅「今日動詞」；可以按五段／一段／不規則篩選，撳個動詞睇晒 10 個形，或者揀一個形（例如た形）一次過睇晒全部動詞，都有測驗模式同 🔊
- 📘 **JLPT N3 文法**：首頁有 N3 文法清單（`data/n3.js`，#106–150）同進度；每日練習會順序教一個，嗰日嘅文法會標「N3 #編號」同埋顯示文法表原本嘅例句
- 🇬🇧 **英式英文版**：每日同一個題材有英文版（日文標題下面有英文標題），撳「🇬🇧 English」就轉，用英式英文語音（en-GB）朗讀，預設揀英國女聲；英文頁有「聲音」選單可以自己揀，會記住
- 🇭🇰 **中文版**：每日同一個故事有中文（書面語）版，撳「🇭🇰 中文」就轉，用粵語語音（zh-HK）朗讀；中文頁有「聲音」選單，會記住。要部機有粵語語音：iPhone／Mac 下載 Sinji，Windows 用 Edge（HiuMaan／WanLung Natural），Chrome 有 Google 粵語（香港）
- 🗣 **跟讀模式（shadowing）**：開咗之後每句讀完會停一停，等你跟住講，日文英文都用得
- 網址加 `#2026-11-02` 可以直接開嗰日，`#2026-11-02/en` 開嗰日嘅英文版（`/zh` 開中文版），`#m-2026-10` 開嗰個月

朗讀用括號入面嘅讀音代替漢字，所以就算語音引擎讀錯漢字，都會照住課文嘅讀音讀。

## 點樣開

- **本機**：直接雙擊 `index.html`（唔使 server）
- **GitHub Pages**：Settings → Pages → Branch 揀 `main`、資料夾 `/ (root)` → Save，之後喺 `https://<username>.github.io/japanesslearning/` 打開

> 語音要有日文同英文 voice（英文會優先揀英國女聲）。最自然嘅英國女聲：Edge 嘅 Sonia／Libby（Natural）、Chrome 嘅 Google UK English Female、iPhone／Mac 下載 Serena 或 Martha（Enhanced）。Chrome / Edge / Safari（iPhone、Mac）一般都有；Windows 冇嘅話：設定 → 時間與語言 → 語音 → 加日文。

## 新增一日

喺 `data/lessons.js` 嘅陣列最頂加一個物件（同現有嗰日一樣嘅格式）。漢字讀音用全形括號寫，例如 `花火（はなび）`。

英文版喺同一個物件加 `en`：

```js
"en": {
  "title": "First Snow in Sapporo",
  "intro": "（廣東話簡介）",
  "passage": "同一個故事嘅英式英文版，一句對一句，方便跟讀。",
  "vocab": [["slippery", "跣、滑"]],
  "phrase": { "point": "When / If + 現在式", "explain": ["…"], "examples": [["When it snows, …", "一落雪…"]] },
  "questions": [["When does Sapporo get its first snow?", "Around the end of October."]]
}
```

冇 `en` 嘅日子就只有日文版。

中文版喺同一個物件加 `zh`（書面語、繁體字，一句對一句跟日文）：

```js
"zh": {
  "passage": "我把聖誕節剩下的免治批放在廚房的桌子上。可是今天早上一看，一個也沒有了。",
  "vocab": [["剩下", "剩低"], ["可是", "但係"]],
  "phrase": { "point": "一定是……", "explain": ["對應日文「〜に違いない」…"], "examples": [["犯人一定是弟弟。", "犯人實係細佬。"]] }
}
```

網址加 `/zh` 開中文版，例如 `#2026-11-02/zh`。

N3 文法：喺 `data/n3.js` 加／改清單；某一課教咗邊個，就喺嗰課加 `"n3": 編號`。

## 🏮 生活場面（data/scenes.js）

日常對話練習（買嘢、酒店、車站……），喺 `#s` 列出，每個場面 `#s-YYYY-MM-DD`，另有 `/en`（英式英文）同 `/zh`（中文書面語，廣東話朗讀）。
`window.SCENES` 最新喺最上面，每個場面：date, weekday, title, intro, vocab [[日文, 讀音, 意思]], grammar {point, explain, examples}, sokki {point, body[], answer}, lines [[講嘢嘅人, 對白]], questions [[問, 答]], exercises [[題, 答]], tip（可選）, challenge,
en {title, intro, lines, vocab [[English, 意思]], questions}, zh {lines, vocab [[書面語, 口語]]}。

## 🎯 小測驗

每日頁喺「今日動詞」下面有 8 條選擇題，由當日資料自動出題（唔使另外寫內容）：
句子填空（喺短文、文法例句搵今日動詞，挖空揀啱嘅形，有中文提示）、動詞變化題、詞彙意思題。撳「再做一次」會換題目同次序。
🇬🇧 English 頁：Reading／Phrase 例句挖空詞彙、Phrase 意思、閱讀理解、英文 ↔ 廣東話詞彙。🇭🇰 中文頁：書面語挖空、口語 → 書面語句式、書面語 ↔ 口語詞彙。
