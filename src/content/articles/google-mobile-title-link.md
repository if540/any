---
title: Google 搜尋網站名，為什麼手機版第一筆的標題不是完整的 title？
authors: [kerwin, claude]
description: 在 Google 搜尋自己的網站名稱，電腦版第一筆顯示完整的 title，手機版卻少了一段。依 Google 官方文件整理背後的兩套系統：網站名稱與標題連結，以及能做什麼、不能做什麼。
pubDate: 2026-12-28
tags: [SEO, Google 搜尋]
draft: true
coverTitle: "手機版搜尋結果\n標題少一段？"
coverMotif: target
tldr: "Google 搜尋結果的每一筆有兩個名字：上方的「網站名稱」是整個網站一個，下方可點的「標題連結」是每一頁一個，兩者由不同系統自動產生，title 只是參考來源之一。搜尋網站名時，第一筆通常是首頁，title 裡的網站名稱和上方的網站名稱重複，Google 官方文件說這時可能把網站名稱從標題連結省略；另外標題連結也會依螢幕寬度截斷。這不是錯誤，也無法手動指定；能做的是在首頁用 WebSite 結構化資料講清楚網站名稱，並讓 title、og:site_name、主要標題的寫法一致。"
faq:
  - question: 手機版搜尋結果的標題和我寫的 title 不一樣，是網站出錯了嗎？
    answer: '通常不是。Google 搜尋結果的標題連結是自動產生的，title 只是參考來源之一，還會參考 h1、og:title、頁面上醒目的文字、其他網頁連到這頁的文字等。對網域層級的網站名稱，官方文件寫明：標題連結裡的網站名稱如果和結果上方已顯示的網站名稱重複，Google 可能把它省略。'
  - question: 為什麼電腦版和手機版顯示的標題不一樣？
    answer: Google 官方文件只說明標題連結會依裝置寬度截斷，沒有說明電腦版和手機版有不同的產生規則。第三方觀察確實看過兩邊結果不同，而且方向不固定：2022 年 Search Engine Journal 觀察到手機版搜尋網站名時，首頁只顯示網站名稱；同年 Wix 引用 Semrush 的資料，電腦版從標題連結拿掉品牌名稱的比例反而比手機版高。所以兩邊不一樣是正常現象，但原因沒有官方說明。
  - question: 可以要求 Google 顯示完整的 title 嗎？
    answer: 不行。Google 說明標題連結的產生完全自動化，無法替個別網站手動修改。能做的是讓各個來源一致：title 寫清楚、頁面只有一個明確的主要標題，並在首頁用 WebSite 結構化資料指定網站名稱。修改後 Google 可能要幾天到幾週才會注意到。
  - question: 網站名稱要怎麼指定？
    answer: '在網域或子網域的首頁加上 WebSite 結構化資料，寫 name 和 url，可以再用 alternateName 提供備選名稱。Google 也會參考 og:site_name、首頁的 title 和標題元素，所以這些地方的名稱要一致。注意網站名稱只支援網域和子網域，像 example.com/shop 這種子目錄不能有自己的網站名稱。'
---

在 Google 搜尋自己的網站名稱，電腦版第一筆顯示完整的 title，例如「小島咖啡｜手沖咖啡豆、自家烘焙與咖啡課程」；換成手機搜尋，第一筆的標題卻少了一段，甚至只剩「小島咖啡」。

**這通常不是網站出錯**。這篇依 Google 官方文件，整理這個現象背後的機制，以及網站端能做什麼。（「小島咖啡」是本文虛構的例子。）

## 一筆搜尋結果的完整結構

Google 把搜尋結果裡最常見的這種結果稱為「文字結果」（text result），並在官方的〈Visual Elements gallery〉列出它的組成元素。

![一筆文字結果的完整結構示意圖，以虛構網站「小島咖啡」的手機版結果為例，共標出七個元素：① 網站圖示（favicon）；② 網站名稱，整個網站一個；③ 顯示網址，網域加上路徑階層（breadcrumb），例如 islandcoffee.example › beans；④ 更多選項，三個點的按鈕，打開「關於這個結果」；⑤ 標題連結，每一頁一個，可以點擊，例如「手沖咖啡豆｜每週新鮮烘焙」；⑥ 摘要，可能帶有日期，例如「2026年12月20日 — 本週烘焙的衣索比亞、哥倫比亞單品豆……」；⑦ 子連結（sitelinks），例如「咖啡課程」「門市資訊」「關於我們」，搜尋網站名時常見。下方說明：①～③ 合稱出處（attribution），告訴你這筆結果來自哪個網站；⑤ 標題連結和 ⑥ 摘要才是這一頁的內容；⑦ 子連結不一定出現。實際版面依裝置與搜尋字詞而不同。](../../assets/articles/google-mobile-title-link/result-anatomy.svg)

### 每個元素對應網站的什麼設定

| 元素 | 對應的設定 | 設在哪一頁 | 能不能控制 |
| --- | --- | --- | --- |
| ① 網站圖示 | `<link rel="icon">` | 首頁（網域、子網域層級） | 可以：正方形、Google 抓得到 |
| ② 網站名稱 | WebSite 結構化資料，輔以 `og:site_name`、首頁 `<title>` | 首頁（網域、子網域層級） | 只能提供偏好 |
| ③ 顯示網址 | 網址本身＋BreadcrumbList 結構化資料 | 每一頁 | 部分：路徑階層目前只在電腦版顯示 |
| ④ 更多選項 | 無 | — | 不能，Google 提供 |
| ⑤ 標題連結 | `<title>`，輔以 `<h1>`、`og:title` | 每一頁 | 只能提供偏好 |
| ⑥ 摘要 | 頁面內容、`<meta name="description">`；`nosnippet`、`max-snippet`、`data-nosnippet` | 每一頁 | 只能提供偏好，可以禁止或限制長度 |
| ⑥ 日期 | 頁面上看得到的日期＋`datePublished`、`dateModified` | 每一頁 | 只能提供偏好 |
| ⑦ 子連結 | 無標記可設定，看網站連結結構 | 整個網站 | 不能指定，只能用 `noindex` 移除不想出現的頁面 |

①② 只看首頁，而且都不支援子目錄：`example.com/shop/` 不能有自己的網站圖示和網站名稱。

把這些設定放回 HTML 裡，對應關係是這樣：

```html
<!-- 首頁 https://islandcoffee.example/ 才需要 ①② -->
<head>
  <!-- ① 網站圖示：正方形，Google 建議大於 48×48px -->
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">

  <!-- ② 網站名稱：結構化資料最重要，og:site_name 輔助 -->
  <meta property="og:site_name" content="小島咖啡">
  <script type="application/ld+json">
  { "@context": "https://schema.org", "@type": "WebSite",
    "name": "小島咖啡", "url": "https://islandcoffee.example/" }
  </script>
</head>
```

```html
<!-- 每一頁，例如 https://islandcoffee.example/beans/ -->
<head>
  <!-- ⑤ 標題連結 -->
  <title>手沖咖啡豆｜每週新鮮烘焙 - 小島咖啡</title>
  <meta property="og:title" content="手沖咖啡豆｜每週新鮮烘焙">

  <!-- ⑥ 摘要：Google 可能採用，也可能改用頁面內容 -->
  <meta name="description" content="本週烘焙的衣索比亞、哥倫比亞單品豆，附沖煮建議與風味說明。">

  <!-- ③ 顯示網址的路徑階層；⑥ 日期 -->
  <script type="application/ld+json">
  [
    { "@context": "https://schema.org", "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "首頁", "item": "https://islandcoffee.example/" },
        { "@type": "ListItem", "position": 2, "name": "咖啡豆" }
      ] },
    { "@context": "https://schema.org", "@type": "Article",
      "headline": "手沖咖啡豆｜每週新鮮烘焙",
      "datePublished": "2026-12-20T09:00:00+08:00" }
  ]
  </script>
</head>
<body>
  <h1>手沖咖啡豆｜每週新鮮烘焙</h1>     <!-- ⑤ 和 title 一致 -->
  <p>發布：2026 年 12 月 20 日</p>     <!-- ⑥ 頁面上也要看得到日期 -->
  <p data-nosnippet>滿千免運，限時活動</p>  <!-- ⑥ 這段不要出現在摘要 -->
</body>
```

幾個容易誤會的地方：

- **都只是「提供偏好」**：除了網站圖示，這些設定都不保證 Google 一定照用。
- **日期要真實**：官方要求日期是頁面發布或更新的日期，不能填未來的日期，也不能填頁面裡提到的活動日期。
- **子連結沒有任何標記可以開啟**：Google 分析網站的連結結構，認為有用才顯示。能做的是讓標題清楚、內部連結的文字簡短貼切。
- **摘要的長度**：meta description 沒有長度限制，但摘要會依裝置寬度截斷，和標題連結一樣。

<div class="callout" role="note"><p class="callout-label"><span aria-hidden="true">⚠</span> GEO／AEO 的關係</p><p>Google 的 AI 搜尋指南說，針對生成式 AI 搜尋做優化「仍然是 SEO」，不需要另外的檔案或標記。但有一個設定會直接影響：頁面要出現在 AI 摘要和 AI 模式，必須能在搜尋結果中帶摘要顯示。所以 <code>nosnippet</code> 或 <code>max-snippet:0</code> 會讓這一頁進不了 AI 回答；只想隱藏某一段，改用 <code>data-nosnippet</code>。</p></div>

官方也提醒，同一筆結果會因為裝置、搜尋字詞等因素而顯示得不一樣。這篇要談的是其中的 ② 和 ⑤。

## 先分清楚：一筆結果有兩個名字

![搜尋結果示意圖。電腦版：上方是圓形網站圖示、網站名稱「小島咖啡」和網址 https://islandcoffee.example，下方標題連結是「小島咖啡｜手沖咖啡豆、自家烘焙與咖啡課程」。手機版：上方同樣是網站圖示、網站名稱與網址，下方標題連結只剩「手沖咖啡豆、自家烘焙與咖啡課程」，分成兩行。右側標註：① 網站名稱，整個網站只有一個，和標題連結是兩套系統；② 標題連結，每一頁一個，由 Google 自動產生，「小島咖啡｜」和上方重複，可能被省略。下方說明原始碼是 title 小島咖啡｜手沖咖啡豆、自家烘焙與咖啡課程，手機版還可能只顯示「小島咖啡」，或因螢幕寬度截斷；這是虛構網站的示意圖，不是實際搜尋結果截圖。](../../assets/articles/google-mobile-title-link/serp-anatomy.svg)

| 項目 | 網站名稱（site name） | 標題連結（title link） |
| --- | --- | --- |
| 位置 | 網站圖示旁、網址上方 | 網址下方，可以點的那一行 |
| 數量 | 整個網站一個 | 每一頁一個 |
| 怎麼來的 | 網站名稱系統自動判斷 | 標題連結系統自動產生 |
| 你能影響的主要方式 | 首頁的 WebSite 結構化資料 | 每一頁的 `<title>`、主要標題 |

Google 的網站名稱文件明確區分兩者：標題連結是每一頁各自的，網站名稱則屬於整個網站。

網站名稱是後來才加進搜尋結果的：2022 年 10 月先在手機版推出，2023 年 3 月擴大到電腦版，2023 年 9 月開放所有語言。所以在這之前習慣的「搜尋結果標題 = title」，現在要拆成兩件事來看。

## 原因一：和網站名稱重複，Google 可能省略

Google〈影響搜尋結果中的標題連結〉文件的「常見問題」一節，有一列專門講這件事：

> In the case of domain-level site names, Google may omit the site name from the title link, if it's repetitive with the site name that's already shown in the search result.
>
> 對於網域層級的網站名稱，如果標題連結裡的網站名稱和搜尋結果中已經顯示的網站名稱重複，Google 可能會把它從標題連結省略。

搜尋網站名稱時，第一筆幾乎都是首頁，而首頁的 title 又最常寫成「網站名稱｜一句介紹」。網站名稱已經顯示在上方，標題連結就沒必要再寫一次，於是只剩後半段。

文件說的是「可能」，不是一定會省略。

## 原因二：標題連結本來就不是直接照抄 title

![兩套系統的示意圖。左邊是網站名稱系統，負責整個網站，參考來源依序是：WebSite 結構化資料（最重要）、og:site_name、首頁的 title、首頁的標題元素、首頁其他文字、網路上對這個網站的稱呼，而且只看網域、子網域的首頁。右邊是標題連結系統，負責每一頁，參考來源有：title、頁面上的主要標題與 h1、og:title、其他醒目的大字、頁面上的其他文字與連結文字、其他網頁連到這頁的文字、WebSite 結構化資料。兩個系統各有箭頭指向下方的一筆搜尋結果：網站名稱系統指向上方的「小島咖啡」與網址，標題連結系統指向下方的標題連結。兩者重複時，標題連結可能省略網站名稱。](../../assets/articles/google-mobile-title-link/two-systems.svg)

Google 說明標題連結的產生「完全自動化」，同時參考頁面內容和網路上其他網頁對它的引用。`<title>` 只是其中一個來源。

文件也列出 Google 會改寫標題的幾種常見情況：

| 情況 | 例子 | Google 可能怎麼做 |
| --- | --- | --- |
| title 只有一半 | `<title>｜小島咖啡</title>` | 改用標題或頁面上醒目的文字 |
| title 過時 | 年份還停在去年，頁面已經更新 | 用頁面主要標題上的新日期 |
| title 和內容不符 | title 寫的內容頁面上沒有 | 改寫成符合內容的文字 |
| 很多頁 title 都一樣 | 各季節目頁面共用同一個 title | 從標題補上區別，例如「第 1 季」 |
| 看不出哪個是主要標題 | 好幾個一樣大的標題 | 可能用第一個標題 |
| 語言或文字不一致 | title 是英文，內容是中文 | 改用和內容一致的文字 |
| 網站名稱重複 | 就是原因一 | 省略標題連結裡的網站名稱 |

所以如果手機版顯示的標題不只是「少了網站名稱」，而是換成完全不同的文字，就要回頭檢查首頁的 title、`<h1>` 和 `og:title` 是否一致。

### title、h1、og:title 的比重

Google 沒有公布權重，只有 title 的使用率有官方數字：

| 來源 | 比重 | 依據 |
| --- | --- | --- |
| `<title>` | 約 87% 直接採用 | Google 官方，2021 年 |
| `<h1>` | title 被改寫時，約 3/4 改用 h1 | Wix、Semrush 統計，2021 年 |
| `og:title` | 沒有公開數據 | 官方只列為來源之一 |

Zyppy 分析約 8 萬個 title 也發現，讓 h1 和 title 一致，改寫機率會明顯下降。這些第三方數字大多來自 2021～2022 年，方法各不相同，只能看趨勢。**實務上的結論是三者寫成同一件事**：title 寫完整，h1 和 title 一致，og:title 和 h1 相同或接近。

## 原因三：依螢幕寬度截斷

文件寫明 title 沒有長度限制，但標題連結會「視需要截斷，通常是為了符合裝置的寬度」。

如果手機版看到的是開頭完整、結尾變成「……」，那就是單純被截斷，不是 Google 換了文字。

## 為什麼電腦版和手機版不一樣？

這是最難回答的部分，因為**官方文件沒有說明兩種裝置有不同的產生規則**，唯一提到裝置的就是上面的截斷。

第三方的觀察顯示，兩邊結果確實可能不同，而且方向不固定：

| 來源 | 觀察 |
| --- | --- |
| Search Engine Journal，2022 年 10 月 | 手機版搜尋網站名稱時，首頁結果只顯示網站名稱，不顯示 title；但「網站名稱 + 關鍵字」的搜尋仍顯示 title。同一個網站換個寫法搜尋，結果也可能不同 |
| Wix 引用 Semrush 資料，2022 年 1 月 | 電腦版改寫 65% 的標題、手機版 62%；標題被改寫時，電腦版拿掉品牌名稱的比例約 25%，手機版不到 20% |

第二筆資料的方向和這篇開頭的現象相反：在那份資料裡，反而是電腦版比較常拿掉品牌名稱。作者推測是因為手機版的標題可以換行，空間比較多。

以下是推論，不是官方說法：搜尋結果的版面、可用寬度、網站名稱的顯示方式在兩種裝置上不同，Google 也持續在調整與測試搜尋結果的呈現方式，因此同一頁在兩種裝置上產生不同的標題連結，是可以預期的。**看到兩邊不同，不代表某一邊是錯的**。

## 這是問題嗎？

大多數情況不是：

- 搜尋網站名稱的人，本來就是要找你的網站，上方已經顯示網站名稱和圖示，辨識度沒有降低。
- 省略重複的網站名稱，反而讓標題連結多了空間顯示介紹文字。

要注意的是兩種情況：

- **上方的網站名稱不對**：例如顯示成網域、舊名稱或簡稱。這是網站名稱系統的問題，見下一節。
- **標題連結換成和網站無關的文字**：通常是 title、主要標題、`og:title` 互相矛盾，或 title 只有一半。

## 網站端能做什麼

Google 明確說明無法替個別網站手動修改標題連結，所以能做的只有一件事：**讓 Google 參考的每一個來源都講同一件事**。

### 1. 在首頁用 WebSite 結構化資料指定網站名稱

```html
<!-- 首頁 https://islandcoffee.example/ 的 <head> -->
<title>小島咖啡｜手沖咖啡豆、自家烘焙與咖啡課程</title>
<meta property="og:site_name" content="小島咖啡">
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "小島咖啡",
  "alternateName": ["Island Coffee", "islandcoffee.example"],
  "url": "https://islandcoffee.example/"
}
</script>
```

| 屬性 | 說明 |
| --- | --- |
| `name` | 偏好的網站名稱，必填 |
| `url` | 首頁的正式網址，必填 |
| `alternateName` | 備選名稱，依偏好排序。偏好的名稱沒被採用時，Google 會優先考慮這些 |

幾個規則：

- **只放在首頁**：網域或子網域的根網址，例如 `https://islandcoffee.example/`。
- **子目錄不支援**：`https://example.com/shop/` 不能有自己的網站名稱。部署在子路徑的網站，例如 GitHub Pages 的專案網站 `username.github.io/project/`，網站名稱是跟著 `username.github.io` 走的。
- **名稱要一致**：`og:site_name`、首頁的 title 和標題，都用同一個名稱。
- **最後的備案**：官方建議，偏好名稱和備選名稱都沒被採用時，可以把小寫的網域名稱放進 `alternateName`；真的不行，再把網域名稱當成 `name`。

### 2. 每一頁的 title 都寫完整、寫清楚

- 每一頁都有 `<title>`，而且前半段是這一頁的內容，不要只留「｜網站名稱」。
- 網站名稱放在 title 的開頭或結尾，用連字號、冒號或直線分隔，官方文件就是這樣建議的。
- 頁面上只放一個明顯的主要標題（通常是 `<h1>`），內容和 title 一致。
- title 的語言和頁面內容一致。

### 3. 改完之後

- 用結構化資料測試工具確認 JSON-LD 沒有語法錯誤。
- 在 Search Console 的「網址審查」要求重新檢索首頁。
- 等待：官方說 Google 可能要**幾天到幾週**才會注意到這些來源的變化。

## 怎麼自己比對

1. 用無痕視窗，分別在電腦和手機搜尋網站名稱，排除登入狀態的影響。
2. 在電腦上用 Chrome 開發者工具的裝置模式切成手機，可以在同一台電腦比對兩種版面。
3. 對照首頁原始碼裡的 `<title>`、`<h1>`、`og:title`、`og:site_name` 和 WebSite 結構化資料，判斷手機版的標題是「省略網站名稱」、「被截斷」，還是「換成其他來源的文字」。

搜尋結果會因地區、語言、時間和 Google 的測試而不同，同一個人過幾天再搜尋，結果也可能改變。

## 這次查證了什麼

- 讀了 Google Search Central 的〈Visual Elements gallery〉、網站圖示、摘要、署名日期、子連結、BreadcrumbList 的說明文件、〈影響搜尋結果中的標題連結〉、〈向 Google 搜尋提供網站名稱〉，以及網站名稱推出和更新的三篇官方部落格文章。
- 第三方資料只用來說明「兩種裝置確實可能不同」，並在文中標明來源與年份。

沒有做的：

- **沒有實際比對 Google 搜尋結果**：Google 的 robots.txt 不允許程式抓取搜尋結果頁，這次不繞過；文中的搜尋結果圖都是虛構網站的示意圖。
- 沒有驗證加上 WebSite 結構化資料後，網站名稱或標題連結實際改變需要多久。

## 一句話複習

搜尋結果每一筆有兩個名字：**上方的網站名稱是整個網站一個，下方的標題連結是每一頁一個，都由 Google 自動產生**。手機版搜尋網站名時標題少一段，最常見的原因是和上方的網站名稱重複而被省略，或是被螢幕寬度截斷。這無法手動指定，能做的是用 WebSite 結構化資料講清楚網站名稱，並讓 title、主要標題、`og:site_name` 一致。

參考資料：[Google Search Central：Visual Elements gallery](https://developers.google.com/search/docs/appearance/visual-elements-gallery)、[網站圖示](https://developers.google.com/search/docs/appearance/favicon-in-search)、[摘要](https://developers.google.com/search/docs/appearance/snippet)、[署名日期](https://developers.google.com/search/docs/appearance/publication-dates)、[子連結](https://developers.google.com/search/docs/appearance/sitelinks)、[BreadcrumbList 結構化資料](https://developers.google.com/search/docs/appearance/structured-data/breadcrumb)、[Google Search Central：影響搜尋結果中的標題連結](https://developers.google.com/search/docs/appearance/title-link)、[Google Search Central：向 Google 搜尋提供網站名稱](https://developers.google.com/search/docs/appearance/site-names)、[Introducing site names on Google Search（2022）](https://developers.google.com/search/blog/2022/10/introducing-site-names-on-search)、[An update on site names（2023）](https://developers.google.com/search/blog/2023/07/sitenames)、[Site names now available for all languages（2023）](https://developers.google.com/search/blog/2023/09/site-names-global-rollout)、[Search Engine Journal：Google Replaces Title Tags With Site Names For Homepage Results](https://www.searchenginejournal.com/google-site-names/467892/)、[Wix：Why Google Rewrites So Many Title Tags](https://www.wix.com/seo/learn/resource/google-title-tag-rewrites)、[Optimizing your website for generative AI features on Google Search](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)、[More information on how Google generates titles（2021）](https://developers.google.com/search/blog/2021/09/more-info-about-titles)、[Search Engine Journal：Google Changes More Than 61 Percent Of Title Tags](https://www.searchenginejournal.com/google-changes-more-than-61-percent-of-title-tags/435618/)。延伸閱讀：[弱掃報告「偵測到 Google Sitemap」要修什麼？](/any/articles/sitemap-robots-disallow-noindex/)。
