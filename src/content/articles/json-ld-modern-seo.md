---
title: JSON-LD 是 Google 推薦的結構化資料格式，在 AI 搜尋時代還有用嗎？
authors: [kerwin, claude]
description: JSON-LD 是 Google 推薦的結構化資料寫法。整理它到底做什麼、2023～2026 年 Google 收掉了哪些 rich results、AI 搜尋還需不需要它，並實測三個實作重點：要在原始 HTML 裡、要跳脫 <、CSP 不會擋。
pubDate: 2026-12-28
tags: [SEO, JSON-LD, Next.js]
draft: true
coverTitle: "JSON-LD\n還有用嗎？"
coverMotif: code
tldr: "JSON-LD 是把頁面資訊寫成 JSON 放在 script 標籤裡的結構化資料格式，Google 支援三種格式但推薦它，因為最好實作和維護。它不是排名因素，主要用途是讓頁面有資格顯示 rich results，以及網站名稱、日期、麵包屑等結果元素。2023～2026 年 Google 陸續收掉 HowTo、FAQ 等多種 rich results，所以很多人覺得它沒用了；但文章、商品、活動、麵包屑、網站名稱等仍然有效。Google 說 AI 搜尋不需要它，Bing 則表示它幫助自家的大型語言模型理解內容。實作上要寫在伺服器輸出的 HTML 裡，因為多數 AI 爬蟲不執行 JavaScript；輸出時要把 < 跳脫，避免 XSS。"
faq:
  - question: JSON-LD、Microdata、RDFa 有什麼差別？Google 推薦哪一種？
    answer: 三種都是寫結構化資料的格式，Google 都支援。JSON-LD 是一段獨立的 JSON，放在 script 標籤裡，不用改動頁面上的 HTML；Microdata 和 RDFa 則是把屬性加在顯示內容的 HTML 標籤上。Google 推薦 JSON-LD，理由是在多數情況下最容易實作和維護，但也說明只要寫法正確，三種格式對 Google 一樣有效。
  - question: 加了 JSON-LD 會讓排名變好嗎？
    answer: 不會。Google 的 John Mueller 在 2025 年明確表示結構化資料不會讓網站排名變好，它的用途是顯示搜尋結果裡的特殊功能。它能讓頁面有資格顯示 rich results，進而可能影響點擊率，但這和排名是兩件事。
  - question: Google 收掉 FAQ rich results 之後，FAQPage 的 JSON-LD 要刪掉嗎？
    answer: 不一定要刪。2026 年 5 月 7 日起 FAQ rich results 不再出現在 Google 搜尋，但留著標記不會造成問題，其他搜尋引擎也可能繼續使用。如果維護成本低，可以保留；如果是為了 rich results 才硬加的 FAQ 區塊，就可以重新評估它對讀者有沒有價值。
  - question: AI 搜尋（AI 摘要、ChatGPT 搜尋）需要 JSON-LD 嗎？
    answer: Google 的 AI 搜尋指南說生成式 AI 搜尋不需要結構化資料，也沒有特殊的標記要加，但它仍有助於取得 rich results 資格。Microsoft Bing 則表示結構化資料有助於自家的大型語言模型理解內容。其他 AI 搜尋沒有官方說明，而且多數 AI 爬蟲不執行 JavaScript，所以 JSON-LD 一定要寫在伺服器輸出的 HTML 裡。
  - question: 在 Next.js 裡要怎麼輸出 JSON-LD？
    answer: Next.js 官方建議在 layout 或 page 元件裡直接渲染一個 script type="application/ld+json" 標籤，內容用 JSON.stringify 產生，並把 < 取代成 \u003c，避免資料裡的 </script> 造成 XSS。因為 JSON-LD 不是要執行的程式碼，所以用原生 script 標籤，不用 next/script。
---

打開 Google 的結構化資料文件，第一個建議就是「用 JSON-LD」。但這幾年 Google 陸續收掉 HowTo、FAQ 等搜尋結果功能，AI 摘要又改變了搜尋結果的樣子，很多人開始問：**JSON-LD 還值得寫嗎？**

這篇整理三件事：JSON-LD 到底做什麼、哪些功能被收掉了，以及在 AI 搜尋時代它的定位。最後用 Chromium 159 實測三個實作重點，並拿本站自己的 JSON-LD 當例子。

## JSON-LD 長什麼樣子

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "手沖咖啡豆的保存方法",
  "datePublished": "2026-12-20T09:00:00+08:00",
  "author": { "@type": "Person", "name": "小島咖啡編輯部" }
}
</script>
```

- **`@context`**：使用的詞彙表，幾乎都是 schema.org。
- **`@type`**：這是什麼東西，例如文章、商品、活動、組織。
- **其他欄位**：這個東西的屬性，例如標題、日期、作者。

它只是一段給機器讀的資料，**不會顯示在頁面上，也不會被瀏覽器當成程式執行**。

### 三種格式，Google 推薦 JSON-LD

| 格式 | 寫法 | 特點 |
| --- | --- | --- |
| **JSON-LD**（推薦） | 獨立的 `<script type="application/ld+json">` | 不動到頁面 HTML，可以放在 `<head>` 或 `<body>`，好維護 |
| Microdata | 在顯示內容的 HTML 標籤加 `itemprop` 等屬性 | 資料和畫面綁在一起，改版時容易一起壞掉 |
| RDFa | 在 HTML 標籤加 `property` 等屬性 | 和 Microdata 類似 |

Google 的說法是：建議用最容易實作和維護的格式，多數情況下就是 JSON-LD；只要寫法正確，三種格式對 Google 一樣有效。Google 的 John Mueller 在 2023 年也解釋過推薦的原因：網站把 Microdata 寫壞的情況比 JSON-LD 多得多。

## 它到底有什麼用

| 用途 | 說明 | 現況 |
| --- | --- | --- |
| 讓頁面有資格顯示 rich results | 例如商品價格與評分、活動日期、食譜 | 有效，但支援的種類變少了 |
| 提供搜尋結果的部分元素 | 網站名稱、文章日期、麵包屑 | 有效 |
| 幫搜尋引擎理解頁面 | 這頁講的是哪個人、哪個組織、哪個商品 | 有效，但不是排名因素 |
| 其他搜尋引擎與 AI 平台 | Bing 等平台也讀 schema.org | 視平台而定 |

最常見的誤會是「加了會提升排名」。Google 的 John Mueller 在 2025 年明確說過：結構化資料不會讓網站排名變好，它的用途是顯示搜尋庫裡列出的那些搜尋功能。

**它影響的是「能不能用比較豐富的樣子出現」，不是「排第幾名」**。

## 為什麼大家覺得它沒用了

![2023 到 2026 年 Google 收掉的結構化資料搜尋功能時間軸。2023 年 8 月：FAQ 只剩政府、衛生網站，HowTo 手機版移除；2023 年 9 月：HowTo 完全移除；2024 年 11 月：子連結搜尋框移除；2025 年 6 月：課程資訊、預估薪資、事實查核等 7 種；2025 年 11 月：練習題等少用功能再收一批；2026 年 5 月：FAQ 全面停止顯示。右側列出仍然有效的例子：文章的日期、作者、大圖，麵包屑（電腦版），網站名稱、組織標誌，商品的價格、庫存、評分，活動、徵才、食譜，影片、論壇討論，在地商家。下方說明：收掉的是搜尋結果的顯示方式，JSON-LD 寫法本身仍是 Google 推薦的格式；完整、最新的清單以 Google 的結構化資料搜尋庫為準。](../../assets/articles/json-ld-modern-seo/timeline.svg)

| 時間 | Google 做了什麼 |
| --- | --- |
| 2023 年 8 月 | FAQ rich results 只保留給知名、具權威的政府和衛生網站；HowTo 手機版移除 |
| 2024 年 11 月 | 移除子連結搜尋框 |
| 2025 年 6 月 | 宣布逐步停止支援 7 種：Book Actions、課程資訊、事實查核、預估薪資、學習影片、特別公告、車輛刊登 |
| 2025 年 11 月 | 再收掉一批較少使用的功能，例如練習題；同時恢復 Book Actions 的文件，因為仍有功能在用 |
| 2026 年 5 月 7 日 | FAQ rich results 對所有網站停止顯示，包括原本保留的政府、衛生網站 |

Google 收掉這些功能的理由很一致：使用率低，對使用者的附加價值不再明顯，要讓搜尋結果頁更簡潔。2025 年的公告也寫明：**這些類型在 Google 搜尋以外的使用不受影響**。

所以要分清楚兩件事：

- 被收掉的是**特定 rich results 的顯示方式**。
- JSON-LD 這個**格式本身**沒有被淘汰，文章、商品、活動、麵包屑、網站名稱等功能仍然在用它。

已經寫在頁面上、但不再產生 rich results 的標記，例如 FAQPage，**留著不會造成問題**，不需要急著刪。

## AI 搜尋時代：還需要嗎？

### Google：不是必要條件

Google 的〈Optimizing your website for generative AI features on Google Search〉說得很直接：

- 生成式 AI 搜尋**不需要結構化資料**，也沒有特殊的 schema.org 標記要加。
- 但結構化資料仍然有助於取得 rich results 資格，可以作為整體 SEO 的一部分。
- 不需要為 AI 另外建立機器可讀檔案或特殊標記，Google 搜尋會忽略 llms.txt 這類檔案。

換句話說，**要出現在 AI 摘要，靠的是頁面本身的內容，不是 JSON-LD**。

### 其他平台：說法不一

| 平台 | 說法 |
| --- | --- |
| Microsoft Bing／Copilot | Bing 的 Fabrice Canel 在 2025 年 3 月的 SMX Munich 表示，schema 標記有助於 Microsoft 的大型語言模型理解內容 |
| ChatGPT、Perplexity 等 | 沒有官方說明。Search Engine Land 引用 2024 年 12 月一份研究，沒有發現 schema 覆蓋率和被 AI 引用的比例有相關性 |

所以合理的期待是：**JSON-LD 不會讓 AI 比較常引用你，但能讓會讀它的系統更準確地理解「這頁是誰、講什麼、什麼時候寫的」**。

### 真正的陷阱：AI 爬蟲不執行 JavaScript

![兩種輸出 JSON-LD 的方式與兩種爬蟲。A：寫在伺服器輸出的 HTML 裡（SSR、SSG），原始碼就有 script type="application/ld+json"。B：瀏覽器執行 JavaScript 後才插入，原始碼裡沒有 JSON-LD，要執行 JS 才會出現在 DOM，例如只在用戶端產生的元件。Googlebot 會執行 JavaScript，A 和 B 都讀得到，官方說明支援動態插入。多數 AI 爬蟲不執行 JavaScript，只讀得到 A，讀不到 B，例如 GPTBot、ClaudeBot。實測在 Chromium 關閉 JavaScript 時，A 讀到 1 個 JSON-LD，B 讀到 0 個。](../../assets/articles/json-ld-modern-seo/crawler.svg)

Google 說明它讀得到用 JavaScript 動態插入的 JSON-LD。但 Vercel 和 MERJ 在 2024 年 12 月分析爬蟲流量，結論是**主要的 AI 爬蟲都不執行 JavaScript**，包括 OpenAI 的 GPTBot、OAI-SearchBot、ChatGPT-User，以及 Anthropic 的 ClaudeBot。

我用 Chromium 模擬「會執行 JavaScript」和「不執行 JavaScript」的讀取方式：

| 寫法 | 開啟 JavaScript | 關閉 JavaScript |
| --- | --- | --- |
| A：寫在 HTML 裡 | 讀到 1 個 | 讀到 1 個 |
| B：用 JavaScript 插入 | 讀到 1 個 | **讀到 0 個** |

**JSON-LD 要寫在伺服器輸出的 HTML 裡**：Next.js 用 Server Component 渲染、Astro 等靜態網站產生器在建置時輸出，都符合這個條件。

## 實作重點（附實測）

### 1. 輸出時把 `<` 跳脫

JSON-LD 的內容常來自 CMS 或使用者輸入，例如文章標題。如果直接用 `JSON.stringify` 塞進 `<script>`，資料裡的 `</script>` 會提早結束標籤：

```js
const data = { headline: '</script><script>window.pwned=1</script>' }

// ✘ 直接輸出
`<script type="application/ld+json">${JSON.stringify(data)}</script>`

// ✔ 把 < 換成 \u003c
`<script type="application/ld+json">${JSON.stringify(data).replace(/</g, '\\u003c')}</script>`
```

實測結果：

| 寫法 | 惡意程式碼有沒有執行 | JSON 能不能解析 |
| --- | --- | --- |
| 直接輸出 | **執行了**（`window.pwned` 被設定） | 不能，字串被截斷 |
| 跳脫 `<` | 沒有 | 能，標題完整還原 |

`\u003c` 是 JSON 裡 `<` 的合法寫法，解析後會還原成原本的字元，所以搜尋引擎讀到的資料完全一樣。Next.js 官方的 JSON-LD 指南也是這樣寫：

```tsx
// app/products/[id]/page.tsx（Next.js 官方範例的寫法）
export default async function Page({ params }) {
  const product = await getProduct((await params).id)
  const jsonLd = {
    '@context': 'https://schema.org',
    '@type': 'Product',
    name: product.name,
    image: product.image,
  }
  return (
    <section>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(jsonLd).replace(/</g, '\\u003c'),
        }}
      />
      {/* … */}
    </section>
  )
}
```

官方也說明：JSON-LD 是資料、不是要執行的程式，所以用原生 `<script>` 標籤，不用 `next/script`。想要型別檢查，可以搭配 `schema-dts` 套件。

### 2. CSP 不會擋 JSON-LD

如果網站有設定 CSP（例如 `script-src 'self'`），會不會擋掉 inline 的 JSON-LD？實測在 Chromium 設定 `script-src 'self'`，頁面上同時放一段 inline JSON-LD 和一段 inline JavaScript：

| 內容 | 結果 |
| --- | --- |
| inline JavaScript | 被擋，主控台出現 CSP 違規 |
| inline JSON-LD | **沒有被擋**，可以正常讀取和解析，沒有 CSP 違規 |

因為 `type="application/ld+json"` 是資料區塊，瀏覽器不會執行它，CSP 管的是「執行」。所以不需要為 JSON-LD 加 nonce 或 `'unsafe-inline'`。CSP 的細節可以參考〈[前端該懂的 CSP](/any/articles/csp-basics/)〉。

### 3. 內容要和頁面一致

Google 的結構化資料指南要求：不要標記讀者在頁面上看不到的內容。例如 JSON-LD 寫了作者，頁面上就要看得到這位作者；寫了價格，頁面上就要有同樣的價格。

### 4. 用 `@id` 把資料串成一張圖

一個頁面可以有好幾段 JSON-LD。用 `@id` 給每個實體一個固定的識別碼，其他地方就能用 `{ "@id": "…" }` 指向它，不必每頁重複描述同一個人或網站。

### 5. 上線前後都要驗證

- **開發時**：用 Google 的 Rich Results Test 或 Schema Markup Validator 檢查。
- **上線後**：看 Search Console 的 rich results 狀態報告。範本改版或伺服器設定改變時，結構化資料可能在上線後才壞掉。

## 本站的實例

本站每篇文章輸出的 JSON-LD 如下，順便對照它們現在的作用：

| 類型 | 內容 | 現在的作用 |
| --- | --- | --- |
| `WebSite` | 網站名稱、網址 | 本站在子目錄 `/any/` 下，Google 的網站名稱只支援網域和子網域，所以**不會用來決定網站名稱**；仍提供網站的識別碼給其他資料引用 |
| `Person` | 作者 | 文章作者資訊 |
| `BlogPosting` | 標題、發布與更新日期、作者 | 協助判斷文章日期與作者 |
| `BreadcrumbList` | 首頁 › 文章 › 本篇 | 電腦版搜尋結果的路徑階層 |
| `FAQPage` | 文末的常見問題 | **2026 年 5 月起不再產生 rich results**；留著不會造成問題 |

輸出元件也有把 `<` 跳脫，避免文章內容裡的 `</script>` 破壞頁面：

```astro
---
// src/components/JsonLd.astro
const json = JSON.stringify(Astro.props.data).replace(/</g, '\\u003c');
---
<script type="application/ld+json" set:html={json} />
```

## 結論：還有用，但期待要調整

| 該做 | 不用做 |
| --- | --- |
| 為網站名稱、文章、麵包屑、商品、活動等仍有效的功能寫 JSON-LD | 期待它提升排名 |
| 寫在伺服器輸出的 HTML 裡 | 為了 AI 搜尋另外加特殊標記或 llms.txt（Google 會忽略） |
| 輸出時跳脫 `<` | 為了 rich results 硬加讀者用不到的 FAQ 區塊 |
| 內容和頁面一致，上線後持續驗證 | 急著刪除已經不產生 rich results 的標記 |

JSON-LD 從「拿 rich results 的工具」，變回它原本的角色：**用標準格式告訴機器「這頁是什麼」**。Google 怎麼顯示會一直變，但把資料寫清楚、寫正確，成本低，也不會白費。

## 這次實測了什麼

- Chromium 159：
  - 關閉 JavaScript 時，寫在 HTML 裡和用 JavaScript 插入的 JSON-LD 各讀到幾個。
  - 未跳脫與跳脫 `<` 的 JSON-LD 遇到 `</script>` 時的結果。
  - `script-src 'self'` 的 CSP 下，inline JSON-LD 與 inline JavaScript 的差異（meta 標籤與 HTTP 標頭兩種設定方式）。
- 解析本站建置後的 HTML，確認輸出的 JSON-LD 類型和內容。

沒有測的：

- Google、Bing 實際怎麼使用這些 JSON-LD：無法從外部驗證，文中以官方文件和公開說法為準。
- 真實的 AI 爬蟲：文中「AI 爬蟲不執行 JavaScript」引用 Vercel 與 MERJ 的研究，這裡只用關閉 JavaScript 的瀏覽器模擬。
- Rich Results Test：這個環境連不到，請在上線前自行用它檢查。

## 一句話複習

JSON-LD 是 Google 推薦的結構化資料格式，**不影響排名，影響的是能不能用比較豐富的樣子出現**。FAQ、HowTo 等 rich results 被收掉，不代表它沒用了；AI 搜尋不需要它，但會讀它的系統能更準確地理解你的頁面。寫在伺服器輸出的 HTML 裡、跳脫 `<`、內容和頁面一致，就是全部的重點。

參考資料：[Google：Introduction to structured data markup](https://developers.google.com/structured-data/)、[Google：General structured data guidelines](https://developers.google.com/search/docs/guides/sd-policies)、[Google：Structured data markup that Google Search supports](https://developers.google.com/structured-data/gallery/)、[Google：Simplifying the search results page（2025-06）](https://developers.google.com/search/blog/2025/06/simplifying-search-results)、[Google：An update on our efforts to simplify the search results page（2025-11）](https://developers.google.com/search/blog/2025/11/update-on-our-efforts)、[Google：Optimizing your website for generative AI features](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)、[Next.js：JSON-LD](https://nextjs.org/docs/app/guides/json-ld)、[Search Engine Roundtable：JSON-LD, Microdata & RDFa Are All Equally Fine](https://www.seroundtable.com/google-json-ld-microdata-rdfa-structured-data-34860.html)、[Search Engine Roundtable：Structured Data Does Not Make Your Site Rank Better](https://www.seroundtable.com/google-structured-data-ranking-39232.html)、[Search Engine Journal：Google Drops FAQ Rich Results](https://www.searchenginejournal.com/google-drops-faq-rich-results/574429/)、[Search Engine Land：Microsoft Bing/Copilot use schema for its LLMs](https://searchengineland.com/microsoft-bing-copilot-use-schema-for-its-llms-453455)、[Search Engine Land：How schema markup fits into AI search](https://searchengineland.com/schema-markup-2025)、[Vercel：The rise of the AI crawler](https://vercel.com/blog/the-rise-of-the-ai-crawler)。
