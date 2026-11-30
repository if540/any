---
title: CSS @layer 實用指南：用圖層結束選擇器權重大戰
authors: [kerwin, claude]
description: 覆寫第三方樣式時不用再拼選擇器權重或 !important。實測整理 @layer 的優先順序規則、!important 反轉、第三方 CSS 怎麼包進圖層，以及搭配 Bootstrap 6、Tailwind v4 的寫法與陷阱。
pubDate: 2026-11-30
tags: [CSS]
draft: false
coverTitle: "CSS @layer\n實用指南"
coverMotif: stack
tldr: "@layer 把 CSS 分成幾個有先後的圖層，後面的圖層一定贏，不管選擇器權重多高。實務上在樣式表第一行寫好順序（例如 @layer reset, base, vendor, components, utilities;），第三方 CSS 用 @import url() layer(vendor) 包進去，自己的元件用簡單的類別就能蓋過它。三個最容易踩的坑：沒放進圖層的樣式會蓋過所有圖層；圖層順序由第一次出現決定，之後再宣告不會改變；加了 !important 時順序反過來。Bootstrap 6 和 Tailwind v4 都已經用圖層，覆寫時要放進對的圖層。"
faq:
  - question: "@layer 和選擇器權重（specificity）哪個優先？"
    answer: '圖層優先。不同圖層之間只看圖層的先後，後面的圖層贏；只有在同一個圖層裡，才比選擇器權重和出現順序。實測 #app .card .title 放在前面的圖層，會輸給後面圖層裡的 .green。'
  - question: '沒有放進任何圖層的 CSS 會怎樣？'
    answer: '一般宣告時，沒有圖層的樣式比所有圖層都優先。所以專案裡只要有一段 CSS 沒包進圖層，它就會蓋過你整理好的圖層。實測在 Bootstrap 6 頁面上，沒包圖層的 .card { padding: 40px } 會蓋過工具類別 .p-3。'
  - question: '為什麼加了 !important 之後，前面的圖層反而贏？'
    answer: '規格刻意把 !important 的順序反過來：越前面的圖層，!important 越強，沒有圖層的 !important 反而最弱。這讓底層（例如 reset）可以用 !important 保護必要的樣式，不被後面的圖層蓋掉。'
  - question: '第三方 CSS（例如 Bootstrap 5）怎麼放進圖層？'
    answer: '用 @import url("bootstrap.css") layer(vendor);，並把 vendor 排在自己的元件圖層前面。實測這樣做之後，自己圖層裡簡單的 .btn 就能蓋過 Bootstrap 5 的 .btn-primary。注意 @import 必須寫在樣式表最前面，只能排在 @charset 和 @layer 順序宣告後面，否則整行會被忽略。'
  - question: '哪些瀏覽器支援 @layer？'
    answer: 'Chrome 與 Edge 99、Firefox 97、Safari 15.4 開始支援，都在 2022 年 3 月左右推出；Can I use 統計的全球支援率約 97%。不支援的瀏覽器會整段忽略 @layer 區塊，所以不是少一點效果，而是那些樣式完全不見。'
---

覆寫別人的 CSS，大家都寫過這種東西：

```css
/* 套件寫的 */
#app .card .title { color: red; }

/* 為了蓋過它，只好越寫越長，或直接 !important */
#app .page .card .title { color: green; }
.title { color: green !important; }
```

這叫「選擇器權重大戰」：每次覆寫都要寫得比對方更長、更具體，最後整個專案充滿 `!important`。

`@layer`（CSS 串接圖層，cascade layers）就是用來解決這個問題的。它在 2022 年 3 月起所有主流瀏覽器都支援，Bootstrap 6 和 Tailwind v4 也都建立在它上面。這篇用 Chromium 153 實測每一條規則，再整理實務上的寫法與陷阱。

## 核心規則：後面的圖層一定贏

```css
@layer base, utilities;   /* 先宣告順序：base 在前、utilities 在後 */

@layer base {
  #app .card .title { color: red; }   /* 權重很高 */
}

@layer utilities {
  .green { color: green; }            /* 權重很低 */
}
```

```html
<div id="app"><div class="card"><p class="title green">結果是綠色</p></div></div>
```

實測結果是**綠色**。不同圖層之間不比選擇器權重，只看圖層的先後；權重只在同一個圖層裡面才有作用。

換句話說，**你決定的是「哪一層的樣式比較重要」，而不是「誰的選擇器寫得比較長」**。

## 語法一覽

| 寫法 | 用途 |
| --- | --- |
| `@layer a, b, c;` | 只宣告順序，不放樣式。通常寫在樣式表第一行 |
| `@layer a { … }` | 把樣式放進圖層 `a`。同名可以寫很多次，樣式會加進同一層 |
| `@layer { … }` | 匿名圖層，之後無法再加樣式進去，較少用 |
| `@layer a { @layer b { … } }` | 巢狀圖層，名稱是 `a.b`，之後可以寫 `@layer a.b { … }` |
| `@import url("x.css") layer(a);` | 把整個外部樣式表放進圖層 `a` |
| `@media (…) { @layer a { … } }` | 可以放在媒體查詢裡，條件成立時才加入該圖層 |

## 完整的優先順序

![CSS 圖層的優先順序圖，以 @layer reset, base, components, utilities; 為例。左欄是一般宣告，由高到低：行內 style、沒有圖層的樣式、utilities、components、base、reset。右欄是加了 !important 的宣告，由高到低：行內 style 加 !important、reset !important、base !important、components !important、utilities !important、沒有圖層的 !important。右欄整欄都比左欄優先；同一個圖層裡，才比選擇器權重和先後。沒有圖層的樣式在一般宣告時最強，加了 !important 反而最弱。](../../assets/articles/css-layer-guide/cascade-order.svg)

下表每一列都是在 Chromium 153 實測的結果：

| 情況 | 結果 |
| --- | --- |
| 前面圖層的 `#app .card .title`，對上後面圖層的 `.green` | 後面圖層贏 |
| 圖層裡的 `#app .card .title`，對上沒有圖層的 `p` | **沒有圖層的 `p` 贏** |
| `base` 的 `!important`，對上 `utilities` 的 `!important` | **前面的 `base` 贏** |
| 圖層裡的 `!important`，對上沒有圖層的 `!important` | 圖層裡的贏 |
| 圖層裡的 `!important`，對上行內 `style`（沒有 `!important`） | 圖層裡的贏 |
| 圖層裡的 `!important`，對上行內 `style` 加 `!important` | 行內的贏 |
| 匿名圖層在前、具名圖層在後 | 後面的具名圖層贏 |
| `framework` 本身的樣式，對上它的子圖層 `framework.theme` | `framework` 本身贏 |
| 同一個父圖層下，先出現 `theme`、後出現 `layout` | `layout` 贏 |

最後兩列說明巢狀圖層的規則和外層一樣：子圖層依出現順序排，而父圖層裡「沒放進子圖層」的樣式，比所有子圖層都優先。

## 三個最容易踩的坑

### 坑一：沒放進圖層的 CSS 會蓋過全部

這是最常見的問題。你把樣式整理成漂亮的圖層，但專案裡某處有一段沒包圖層的舊 CSS，它就會**無視所有圖層、直接蓋過去**，連選擇器權重都不用比。

反過來也成立：如果第三方套件的 CSS 沒有圖層，**你放在圖層裡的樣式永遠贏不了它**。實測：

| 寫法 | 自己圖層裡的 `.btn { background: green }` |
| --- | --- |
| `<link href="bootstrap5.css">`（沒有圖層） | 輸，按鈕還是 Bootstrap 的藍色 |
| `@import url("bootstrap5.css") layer(vendor);` | 贏，按鈕變綠色 |

**原則：一旦開始用圖層，專案裡的每一行 CSS 都要放進圖層。**

### 坑二：順序由「第一次出現」決定

```css
@layer b { p { color: green; } }   /* b 第一次出現 → 排第一 */
@layer a { p { color: red; } }     /* a 第一次出現 → 排第二 */
@layer a, b;                       /* 太晚了，順序不會改變 */
```

實測是**紅色**：`a` 比較晚出現，所以 `a` 贏。最後那行想把順序改成 `a, b`，完全沒有作用。

拆成好幾個 `<style>` 或好幾個檔案時也一樣，看的是瀏覽器讀到的先後。解法只有一個：**把 `@layer` 順序宣告放在最早載入的那個檔案的第一行**。實測把 `@layer a, b;` 單獨放在第一個 `<style>`，後面的檔案不管怎麼排，順序都正確。

### 坑三：`!important` 的順序是反過來的

| 強弱 | 一般宣告 | 加了 `!important` |
| --- | --- | --- |
| 最強 | 沒有圖層的樣式 | 最前面的圖層（例如 `reset`） |
| 最弱 | 最前面的圖層 | 沒有圖層的樣式 |

這不是 bug，是刻意的設計：讓底層可以用 `!important` 保護「絕對不能被蓋掉」的樣式。例如在 `reset` 裡尊重使用者「減少動態效果」的系統設定：

```css
@layer reset {
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: 0.01ms !important;
      transition-duration: 0.01ms !important;
    }
  }
}
```

後面的 `components` 就算也寫了 `!important` 的動畫時間，也蓋不過它。

反過來說，**想在後面的圖層用 `!important` 強制蓋過前面的圖層，是行不通的**。用了圖層，就不需要再靠 `!important` 來覆寫。

## 實戰一：規劃專案的圖層

![專案的圖層規劃。styles.css 的第一行寫 @layer reset, base, vendor, components, utilities;。由高到低：utilities 放 .mt-3、.hidden 這類一定要贏的單一用途類別；components 放 .card、.btn 等自己的元件；vendor 用 @import url("lib.css") layer(vendor) 放第三方 CSS；base 放 body、a、h1 等全站的元素預設樣式；reset 放 normalize、box-sizing。下方提醒：每一行 CSS 都要放進圖層，沒包進圖層的樣式，會蓋過上面全部。](../../assets/articles/css-layer-guide/layer-plan.svg)

```css
/* styles.css —— 第一行就定好順序 */
@layer reset, base, vendor, components, utilities;

@import url("normalize.css") layer(reset);
@import url("datepicker.css") layer(vendor);

@layer base {
  a { color: var(--link); }
}

@layer components {
  .card { padding: 1rem; }
  .card .title { font-size: 1.25rem; }
}

@layer utilities {
  .hidden { display: none; }
}
```

`vendor` 放在 `base` 後面，是因為第三方元件通常需要蓋過 `a`、`button` 這類全站預設樣式；放在 `components` 前面，是讓你自己的元件能用簡單的類別蓋過它。

`utilities` 放最後，`.hidden` 不用加 `!important` 也一定贏。

### 用 `revert-layer` 讓某個元素「退回上一層」

```css
@layer components {
  .btn { color: green; }
}
@layer utilities {
  p { color: red; }
  .keep { color: revert-layer; }   /* 不要用這一層的值，退回前面的圖層 */
}
```

`<p class="btn keep">` 實測是**綠色**：`revert-layer` 讓這個屬性忽略目前圖層的所有規則，改用前面圖層算出來的值。適合處理「這一層的通用規則，某個元素要排除」的情況。

## 實戰二：把第三方 CSS 包進圖層

前面的實測已經看到，沒有圖層的第三方 CSS 會蓋過你所有的圖層，所以第一步是把它包起來：

```css
@layer vendor, components;
@import url("bootstrap5.css") layer(vendor);

@layer components {
  .btn { background-color: green; }   /* 不用再寫 .btn.btn-primary 或 !important */
}
```

兩個細節：

- **`@import` 一定要寫在最前面**：只能排在 `@charset` 和 `@layer` 順序宣告後面。實測把 `@import` 寫在一般規則後面，整行會被靜默忽略，第三方 CSS 根本沒載入，主控台也沒有錯誤訊息。
- **HTML 的 `<link>` 沒有設定圖層的屬性**：要包圖層，就得改用 CSS 的 `@import`。

`@import` 會讓瀏覽器先下載主樣式表、再下載被匯入的檔案，多一次來回。正式環境通常交給打包工具處理，這次沒有測各打包工具對 `@import … layer()` 的處理結果。

## 實戰三：搭配已經使用圖層的框架

越來越多框架自己就用圖層，這時重點變成「我的樣式要放進哪一層」。

| 框架 | 圖層順序（由弱到強） |
| --- | --- |
| Tailwind CSS 4.3.5 | `theme, base, components, utilities` |
| Bootstrap 6.0.0-alpha.2 | `colors, config, root, reboot, layout, content, forms, components, custom, helpers, utilities` |

以上是直接讀兩個套件發布的 CSS 檔得到的。Bootstrap 6 的順序宣告寫在 `scss/_root.scss`，其中 `custom` 是一個**刻意留空的圖層**：Bootstrap 自己沒有放任何樣式進去，位置在 `components` 和工具類別之間。官方文件目前沒有說明這一層，以下是實測行為。

在 Bootstrap 6 頁面上，對 `<div class="card p-3">` 寫不同的覆寫：

| 我的寫法 | `.card` 的 padding | 說明 |
| --- | --- | --- |
| 不覆寫 | 8px | 工具類別 `.p-3` 生效 |
| `.card { padding: 40px; }`（沒有圖層） | **40px** | 蓋過工具類別，`.p-3` 失效 |
| `@layer custom { .card { padding: 40px; } }` | 8px | 蓋過元件，但工具類別照樣贏 |
| `@layer mine { .card { padding: 40px; } }`（新的圖層） | **40px** | 新圖層排在所有 Bootstrap 圖層後面 |

第二列是最常見的陷阱：照以前的習慣寫一段沒有圖層的 CSS，結果 HTML 上的工具類別全部失效。第四列也一樣：新取名的圖層會排在最後面，同樣會蓋過工具類別。

如果你希望「我的元件樣式 < HTML 上的工具類別」，就要放進 `custom` 這類框架預留的位置，或在框架的順序宣告裡安插自己的圖層。

`custom` 原本打算怎麼用？Bootstrap 維護者 julien-deramond 在他個人的測試 repo 裡寫過一句：「root tokens unlayered, component tokens in `custom`, utilities last」，也就是**在 `custom` 層覆寫元件的 CSS 變數**。這不是官方文件，beta 之前也可能調整，但寫法比直接改屬性更乾淨：

```css
@layer custom {
  .card { --bs-card-spacer-x: 40px; }
}
```

實測 `.card-body` 的左右內距從 20px 變成 40px，而加了 `.px-2` 的那張卡片仍然是 6px，工具類別照樣生效。

### Bootstrap 6 的 `!important` 少了很多

| 檔案 | `!important` 出現次數 |
| --- | --- |
| Bootstrap 5.3.9 `bootstrap.css` | 1,716 |
| Bootstrap 6.0.0-alpha.2 `bootstrap.css` | 155 |

v5 的工具類別幾乎都加 `!important` 才能保證贏；v6 把工具類別放在最後一層，大部分就不需要了。這也是圖層最直接的好處。

## 瀏覽器支援

| 瀏覽器 | 開始支援的版本 |
| --- | --- |
| Chrome、Edge | 99 |
| Firefox | 97 |
| Safari（macOS、iOS） | 15.4 |

都在 2022 年 3 月左右推出，Can I use 統計的全球支援率約 97%。

不支援的瀏覽器會把整個 `@layer` 區塊當成看不懂的規則丟掉，所以**不是少一點效果，而是那些樣式完全不見**。如果你的使用者還有 iOS 15.3 以下的裝置，要先確認能不能接受。這次沒有用舊版瀏覽器實測。

## 導入檢查清單

- 樣式表第一行寫 `@layer` 順序宣告，並確認它是最早載入的檔案
- 專案裡每一段 CSS 都放進圖層，包括舊的全域樣式
- 第三方 CSS 用 `@import url() layer(vendor)` 包起來，`@import` 寫在最前面
- 用了 Bootstrap 6、Tailwind v4 這類框架時，先查它的圖層順序，再決定自己的樣式放哪一層
- 搜尋專案裡的 `!important`：大多數可以靠調整圖層拿掉；留下來的要記得順序是反過來的
- 確認目標瀏覽器的最低版本

## 這次實測了什麼

- Chromium 153：上面優先順序表的每一列、順序由第一次出現決定、拆成多個 `<style>` 的情況、`revert-layer`、`@media` 裡的圖層、`@import … layer()` 與寫錯位置被忽略的情況
- Bootstrap 5.3.9 包進圖層前後、Bootstrap 6.0.0-alpha.2 搭配四種覆寫寫法，以及在 `custom` 層覆寫元件 CSS 變數
- 直接讀 Tailwind CSS 4.3.5 與 Bootstrap 6.0.0-alpha.2 發布的 CSS，確認圖層順序與 `!important` 數量

沒有測的：

- Firefox、Safari，以及不支援 `@layer` 的舊瀏覽器
- 打包工具（Vite、webpack、Next.js）與 Sass 處理 `@layer`、`@import … layer()` 的結果
- 開發者工具顯示圖層的方式

## 一句話複習

`@layer` 讓你決定「哪一層的樣式比較重要」，而不是比誰的選擇器寫得長：**後面的圖層一定贏、沒有圖層的樣式最強、`!important` 順序反過來**。第一行寫好順序、每一行 CSS 都放進圖層、第三方 CSS 用 `@import … layer()` 包起來，選擇器權重大戰就結束了。

參考資料：[MDN：@layer](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40layer)、[MDN：Cascade layers 教學](https://developer.mozilla.org/docs/Learn_web_development/Core/Styling_basics/Cascade_layers)、[Can I use：CSS Cascade Layers](https://caniuse.com/css-cascade-layers)、[Chrome for Developers：Cascade layers are coming to your browser](https://developer.chrome.com/blog/cascade-layers)、[Bootstrap v6 Sass 文件](https://getbootstrap.com/docs/6.0/customize/sass/)、[julien-deramond/bootstrap-test-playground #27](https://github.com/julien-deramond/bootstrap-test-playground/issues/27)。延伸閱讀：[Bootstrap 6 進度整理](/any/articles/bootstrap-6-alpha/)。
