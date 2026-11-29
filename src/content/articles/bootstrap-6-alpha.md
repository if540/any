---
title: Bootstrap 6 進度整理：alpha 1 到 alpha 2 改了什麼，路線往哪走
authors: [kerwin, claude]
description: Bootstrap 6 在 2026 年 10 月發布 alpha 1、11 月發布 alpha 2。實測三個版本：v5 的寫法套上 v6 會壞成什麼樣子、alpha 2 又改了哪些重大設計，以及官方路線圖與現在該怎麼準備。
pubDate: 2026-11-29
tags: [CSS, Bootstrap]
draft: false
coverTitle: "Bootstrap 6\nalpha 進度"
coverMotif: grid
tldr: "Bootstrap 6 是一次全面改寫：用瀏覽器原生的 dialog、details、light-dark()、oklch()、gap、CSS 圖層取代自己寫的實作，JavaScript 只剩 ESM，原始碼改成 TypeScript，工具類別改成 md:d-none 這種前綴寫法，Modal、Dropdown、Offcanvas 也改名成 Dialog、Menu、Drawer。實測 v5 的 HTML 直接套上 v6，按鈕、顏色、響應式顯示、對話框全部壞掉。alpha 2 只隔六週，就把瀏覽器門檻從 Safari 18 拉到 26、格線改用 gap、用 Combobox 取代 Chip input，並修了兩個 XSS。官方還沒有 beta 與穩定版的日期，正式專案請繼續用 5.3.9。"
faq:
  - question: Bootstrap 6 什麼時候正式發布？
    answer: 官方沒有公布日期。alpha 1 的發布文章說之後還有更多 alpha，接著是 beta、RC，然後才是穩定版；Bootstrap 官方的版本支援表把 v6 和 v5.4.0 都標為「待定」，也提醒日期可能有很大的變動。
  - question: 現有的 Bootstrap 5 專案可以直接升級到 v6 嗎？
    answer: 不行。v6 改了大部分的類別名稱與元件。實測把一段 v5 的 HTML 只換成 v6 的 CSS 與 JS，主要按鈕從藍色變成淺灰、text-danger 不再是紅字、d-md-block 在寬螢幕不顯示、Modal 的內容直接攤在頁面上、下拉選單一直展開。升級需要照遷移指南改寫 HTML、Sass 與 JavaScript。
  - question: alpha 1 到 alpha 2 最重要的變化是什麼？
    answer: 三個。第一，瀏覽器最低版本從 Chrome 130、Firefox 132、Safari 18，提高到 Chrome 138、Firefox 147、Safari 26。第二，格線改用 CSS gap 做間距，欄位不再有內距、列不再有負邊距。第三，Chip input 被 Combobox 取代，多選的值改成同名的多個欄位送出。另外修了 Datepicker 與 Toggler 兩個中度風險的 XSS。
  - question: 為什麼 npm audit 沒有提醒 alpha 1 的兩個 XSS？
    answer: 實測對 bootstrap@6.0.0-alpha.1 執行 npm audit，沒有回報任何漏洞，但官方的 alpha 2 發布文章明列了兩個影響 alpha 1 的中度風險 XSS（GHSA-hhp5-vh47-5858、GHSA-pj28-6c95-2682）。原因這次沒有查證。試用預覽版時，要直接看官方的發布文章，不能只靠 npm audit。
  - question: v6 的 JavaScript 為什麼不能用了？
    answer: v6 只提供 ES 模組，沒有 UMD 版本，也沒有 window.bootstrap。script 標籤要加上 type="module"；沒加的話，實測瀏覽器會出現 Unexpected token 'export' 的錯誤，對話框打不開。程式裡用到 window.bootstrap 的地方，要改成 import。
---

Bootstrap 6 在 2026 年 10 月 8 日發布第一個 alpha，11 月 23 日發布 alpha 2。這是 Bootstrap 5 之後五年來的第一個大版本，而且不是小修小補，是幾乎全面改寫。

這篇整理三件事：v6 改了什麼、alpha 1 到 alpha 2 又變了什麼，以及官方的開發路線。內容以官方的發布文章與遷移指南為準，再實際安裝三個版本比較：

- **5.3.9**：目前的穩定版，2026-11-11 發布
- **6.0.0-alpha.1**：2026-10-08
- **6.0.0-alpha.2**：2026-11-23，npm 的 `next` 標籤

瀏覽器測試用 Chromium 153。

## 時間軸

![Bootstrap 6 的時間軸。已發生的部分：2024 年 12 月，維護者表示 v6 還沒開始開發，不會很快推出；2026 年 10 月 8 日發布 alpha 1，全面改寫，最低需要 Safari 18；2026 年 11 月 11 日發布 5.3.9，v5 仍在發布修正；2026 年 11 月 23 日發布 alpha 2，修了兩個 XSS，最低需要 Safari 26。還沒有日期的部分：更多 alpha，然後 beta、RC、穩定版；v5.4.0 官方說會盡快發布；v5 停止維護的日期未公布；v7 會比以往的大版本更快推出。下方說明：alpha 的意思是官方明說 beta 之前還可能有重大改變；alpha 1 到 alpha 2 只隔六週，就改了格線、拿掉一個元件、把瀏覽器門檻往上拉。](../../assets/articles/bootstrap-6-alpha/timeline.svg)

2024 年 12 月，維護者在 GitHub 討論區回覆「v6 還沒開始開發，不會很快推出」，當時的重點是 5.3 的修正與 5.4。不到兩年，alpha 1 就出來了，而且改動幅度遠超過 v4 到 v5。

## v6 的方向：交給瀏覽器做

v6 的核心思路，是把過去 Bootstrap 自己用 CSS 技巧或 JavaScript 實作的功能，換成瀏覽器原生的功能。代價是不再支援舊瀏覽器，而且門檻相當高。

| 功能 | v5 的做法 | v6 的做法 |
| --- | --- | --- |
| 對話框 | 自己寫的 Modal：焦點鎖定、背景遮罩、捲軸處理 | 原生 `<dialog>` |
| 手風琴 | JavaScript 控制展開收合 | 原生 `<details>`、`<summary>`，不需要 JavaScript |
| 暗色模式 | 每種配色各寫一份樣式 | `light-dark()`，一份樣式兩種配色 |
| 顏色 | 預先算好的色票、`rgba()` | `oklch()` 與 `color-mix()`，改基底色就整組重算 |
| 格線間距 | 負邊距加內距 | CSS `gap`（alpha 2） |
| 樣式優先權 | 靠選擇器權重與 `!important` | CSS 圖層（`@layer`），工具類別在最上層 |
| 元件跟著容器變 | 只能看視窗寬度 | 容器查詢（container queries） |
| 浮動定位 | Popper | Floating UI |

實測 alpha 2 編譯好的 CSS 裡，`@layer` 出現 65 次、`oklch(` 262 次、`light-dark(` 85 次，v5.3.9 都是 0 次。

### 開發工具也全換了

| 項目 | v5 | v6 |
| --- | --- | --- |
| JavaScript 格式 | UMD 與 ESM | **只有 ESM**，沒有 `window.bootstrap` |
| 原始碼 | JavaScript | TypeScript，內附型別宣告 |
| Sass | `@import` | `@use`、`@forward` 模組 |
| 自訂樣式 | 編譯前改 Sass 變數 | 每個元件一組 CSS 變數（token），執行時也能改 |
| 打包 | Rollup 加 Babel | Rolldown |
| 測試 | Karma | Vitest 在真實的 Chromium 裡跑 |
| jQuery | 可選擇性整合 | 完全移除 |

### 給 AI 工具用的設計

alpha 1 的發布文章說，v6 要做「給任何人用的設計系統，不論是人還是 AI」。這不是在框架裡加 AI 功能（v6 沒有 AI 元件，也不會呼叫任何 AI 服務），而是**讓 AI 寫程式工具能寫出正確的 v6 寫法**。

這很實際：v6 幾乎所有類別都改名了，而 AI 工具學過的大多是 v5 的寫法，不給它新資料，它很容易寫出 `.btn-primary`、`.d-md-block` 這種在 v6 會壞掉的程式。

官方準備了三樣東西：

| 項目 | 內容 |
| --- | --- |
| [`llms.txt`](https://getbootstrap.com/llms.txt) | 文件的目錄，每一頁的連結加一句說明，讓 AI 先找到該讀哪一頁 |
| [`llms-full.txt`](https://getbootstrap.com/llms-full.txt) | 整套文件合併成一個檔，一次全部讀進去 |
| Agent Skills | repo 的 `skills/` 目錄，共 11 個 `SKILL.md`，每個是一項任務的步驟說明 |

`llms.txt` 是一個社群提出的慣例：在網站根目錄放一個給 AI 讀的 Markdown 檔。Skills 則是給 AI 寫程式工具的「任務說明書」，每個 `SKILL.md` 開頭寫明什麼時候適用，AI 遇到相符的任務就照著做。

| 分類 | Skills |
| --- | --- |
| 遷移 | `bootstrap-v5-v6-migration`、`bootstrap-v4-v6-migration` |
| 安裝與建置 | `bootstrap-v6-install`、`bootstrap-npm`、`bootstrap-vite`、`bootstrap-webpack`、`bootstrap-parcel` |
| 擴充元件 | `bootstrap-component`（CSS 與 HTML）、`bootstrap-component-js`（TypeScript、Floating UI） |
| 客製化 | `bootstrap-color-system`、`bootstrap-utility-api` |

一次安裝全部的 skills：

```shell
npx skills add twbs/bootstrap
```

不想裝的話，也可以直接把對應的 `SKILL.md` 網址給 AI 工具，再描述要做的事。

對現有專案最有用的是 `bootstrap-v5-v6-migration`。不過官方也提醒：**AI 改完的東西，一定要對照文件檢查**。下一節的截圖，就是 v5 寫法沒改乾淨時會出現的樣子，可以拿來當驗收清單。

官方文件沒有提供 MCP 伺服器，也沒有說 v6 本身是不是用 AI 開發的。這次也沒有實際安裝或試用這些 skills。

## 寫法幾乎全改：v5 的 HTML 直接套 v6 會怎樣

我寫了一段很普通的 v5 HTML：藍色主要按鈕開對話框、紅字、只在寬螢幕顯示的段落、一個下拉選單。HTML 一個字都不改，只把 CSS 與 JavaScript 換成 v6：

![左右兩欄比較。左邊是 Bootstrap 5.3.9：藍色的「開啟對話框」按鈕、紅色的「紅字」、灰色的「選單」下拉按鈕，對話框和選單項目都收起來沒有顯示。右邊是同一段 v5 的 HTML 只換掉 CSS 與 JS 的 Bootstrap 6.0.0-alpha.2：按鈕變成淺灰色、「對話框內容」直接顯示在頁面上、「紅字」變成黑色、「選單」按鈕的箭頭不見了，選單項目以一般清單的樣子一直顯示著。](../../assets/articles/bootstrap-6-alpha/v5-markup-on-v6.png)

| 項目 | v5.3.9 | 同一段 HTML 套 v6 alpha 2 |
| --- | --- | --- |
| `.btn-primary` | 藍色 | 淺灰色 |
| `.text-danger` | 紅字 | 一般的深色文字 |
| `.d-none .d-md-block`（寬螢幕） | 顯示 | **不顯示** |
| `.modal` | 點了才開 | 內容一直攤在頁面上 |
| `.dropdown-menu` | 點了才開 | 一直展開 |
| `window.bootstrap` | 有 | 沒有 |

對應的 v6 寫法：

| v5 | v6 |
| --- | --- |
| `.btn.btn-primary` | `.btn-solid.theme-primary` |
| `.text-danger` | `.fg-danger` |
| `.d-md-block` | `.md:d-block` |
| `.modal`、`data-bs-toggle="modal"` | `<dialog class="dialog">`、`data-bs-toggle="dialog"` |
| `.dropdown-menu`、`.dropdown-item` | `.menu`、`.menu-item` |
| `.offcanvas` | `<dialog class="drawer">` |
| `.form-select` | `<select class="form-control">` |
| `.fs-1`～`.fs-6`、`.display-*` | `.fs-xs`～`.fs-6xl`，`.display-*` 移除 |
| `.mw-*`、`.mh-*` | `.max-w-*`、`.max-h-*` |
| `.was-validated` | `<form data-bs-validate>`，改用 `:user-invalid` |

改成 v6 寫法後，實測按鈕是主色、紅字恢復、寬螢幕才顯示的段落正常、對話框點了才開。手風琴用 `<details>`，連 JavaScript 都不用載入就能展開。

兩個特別容易出錯的地方：

- **響應式類別改成前綴**：`.d-md-none` 變成 `.md:d-none`，類別名稱裡有冒號。HTML 直接寫 `class="md:d-none"`，但在 CSS 或 `querySelector` 裡要跳脫成 `.md\:d-none`。
- **間距與圓角的數字意思變了**：間距從 6 階擴充成 13 階，`3` 現在是 `0.5rem`；`.rounded-3` 現在是 `0.25rem`。**類別名稱沒變、數值卻變了**，搜尋取代找不到，只能靠畫面比對。

### JavaScript 只剩 ES 模組

```html
<!-- v5 -->
<script src="bootstrap.bundle.min.js"></script>

<!-- v6：一定要 type="module" -->
<script type="module" src="bootstrap.bundle.min.js"></script>
```

實測沒加 `type="module"` 時，瀏覽器丟出 `Unexpected token 'export'`，對話框打不開；但用 `<details>` 做的手風琴照樣可以用，因為它根本不需要 JavaScript。

程式裡直接呼叫 API 的地方也要改：

```js
// v5
const modal = new bootstrap.Modal('#m')

// v6
import { Dialog } from 'bootstrap'
const dialog = new Dialog('#m')
await dialog.show() // show()、hide() 現在回傳 Promise
```

## alpha 1 → alpha 2 的重大變化

alpha 2 的發布文章開頭就請 alpha 1 的使用者「盡快更新」，主要原因是資安修正，但同時也改了幾個基礎設計。

### 瀏覽器門檻再提高

| 瀏覽器 | v5 | v6 alpha 1 | v6 alpha 2 |
| --- | --- | --- | --- |
| Chrome、Edge | 60 | 130 | **138** |
| Firefox | 60 | 132 | **147** |
| Safari（macOS、iOS） | 12 | 18 | **26** |

這是對專案影響最大的一項。Safari 26 是 2025 年秋天才推出的版本，alpha 2 等於要求 iPhone 必須更新到 iOS 26。官方遷移指南寫明 v6 不提供任何替代方案、前綴或 polyfill，**舊瀏覽器不是少一點效果，而是畫面會壞掉**。

如果你的網站要照顧還沒更新系統的手機，或是公家機關、企業內部有固定版本的瀏覽器，這一點就決定了現在還不能考慮 v6。

### 格線改用 gap

![格線間距的兩種做法。左邊是 v5 與 alpha 1：.row 用負邊距往外推出容器，每一欄左右各有內距（橘色），用負邊距把最外側的內距抵銷。右邊是 alpha 2：.row 不再超出容器，間距用 gap 放在欄與欄之間，欄本身沒有內距。下方說明：.g-3、.gx-*、.gy-* 照用，不要換成 .gap-*；但如果有自訂樣式依賴「欄有內距」或「.row 有負邊距」，畫面會跑掉。](../../assets/articles/bootstrap-6-alpha/grid.svg)

實測編譯好的 CSS：

```css
/* v5.3.9 與 v6 alpha 1：負邊距加內距 */
.row { margin-inline: calc(-0.5 * var(--bs-gutter-x)); /* … */ }
.row > * { padding-inline: calc(var(--bs-gutter-x) * 0.5); /* … */ }

/* v6 alpha 2：gap */
.row { gap: var(--bs-gutter-y) var(--bs-gutter-x); /* … */ }
.row > * { box-sizing: border-box; /* 沒有內距 */ }
```

用 Bootstrap 十幾年的老問題「`.row` 會超出容器、造成水平捲軸」從此消失。但 alpha 1 時期依賴欄位內距寫的自訂樣式（例如欄位加背景色、靠內距留白），升到 alpha 2 會跑版。

### Chip input 換成 Combobox

alpha 1 才新增的 Chip input，alpha 2 就整個拿掉，改成功能更完整的 Combobox：搜尋、單選、多選、自訂值都在同一個元件裡。

| 項目 | alpha 1 | alpha 2 |
| --- | --- | --- |
| 啟用方式 | `data-bs-chips` | `data-bs-toggle="combobox"` |
| 類別 | `.chip-input` | `.combobox-control` |
| 數量上限 | `maxChips` | `maxItems` |
| 事件 | `change.bs.chips` | `change.bs.combobox`，值在 `event.value` |
| 多選送出 | — | **同名的多個欄位**，後端要用 `FormData.getAll(name)` 這類方式讀 |

實測 alpha 2 的 CSS 裡已經找不到任何 `.chip-input`。最後一列要特別注意：這不只是前端改名，後端接收表單的程式也要跟著改。

### 其他變化

- **Datepicker**：依語系顯示日期，但送出的值一律是 ISO 格式（例如 `2026-11-29`）。
- **Dialog 與 Drawer**：鎖住頁面捲動時，會補上捲軸的寬度，避免畫面跳動；新增 `.dialog-2xl`。
- **Menu**：窄螢幕上子選單改成原地展開，並有「返回」項目。
- **Tabs 與 Collapse**：加上 `data-bs-hash`，可以從網址的 `#` 直接打開對應的分頁。
- **強制色彩模式**：在 Windows 高對比主題下，更多控制項、邊框與焦點框保持可見。

### 兩個 XSS，而且 npm audit 沒有提醒

alpha 2 修了兩個影響 alpha 1 的中度風險 XSS：

| 編號 | 元件 | 修正方式 |
| --- | --- | --- |
| GHSA-hhp5-vh47-5858 | Datepicker | 限制哪些日曆選項可以從 HTML 屬性設定 |
| GHSA-pj28-6c95-2682 | Toggler | 擋下不安全的 HTML 屬性更新 |

我對 `bootstrap@6.0.0-alpha.1` 執行 `npm audit`，結果是**沒有任何漏洞**，原因這次沒有查證。如果你在試用預覽版，**不能只靠 `npm audit`**，要直接看官方的發布文章。

## 檔案大小

| 檔案（壓縮後，gzip） | 5.3.9 | alpha 1 | alpha 2 |
| --- | --- | --- | --- |
| `bootstrap.min.css` | 31 KB | 52 KB | 56 KB |
| `bootstrap.bundle.min.js` | 24 KB | 60 KB | 72 KB |

CSS 大了約 80%，完整的 JavaScript 套件包大了約三倍。

這跟「交給瀏覽器做」的印象相反，原因是 v6 多了很多元件：Datepicker（內含 Vanilla Calendar Pro）、Combobox、OTP 輸入、密碼強度、Stepper、Avatar 等，套件包也改用 Floating UI。

所以 v6 更適合用打包工具「只匯入需要的元件」，而不是整包從 CDN 載入：

```js
import { Dialog, Tooltip } from 'bootstrap' // 打包工具會剔除沒用到的程式
```

這次只量了檔案大小，沒有測只匯入部分元件後的實際大小。

## 開發路線與對未來的期待

### 官方說了什麼

| 項目 | 官方說法 |
| --- | --- |
| v6 穩定版 | 之後還有更多 alpha，接著是 beta、RC，然後才穩定；沒有日期 |
| beta 之前 | 「還可能有重大改變」 |
| v5.4.0 | 會「盡快」發布，之後才會公布 v5 的停止維護日期 |
| v5 | 版本支援表標示為「Active LTS」，持續維護中 |
| v7 | 會比以往的大版本更快推出 |

v7 目前只有方向，沒有路線圖。alpha 1 的文章提到，有些想用的 CSS 功能 Safari 還不支援，例如讓提示框、選單直接貼著按鈕定位的 Anchor Positioning，所以等瀏覽器跟上，就在 v7 導入，而不是像過去那樣隔好幾年才出下一個大版本。

官方的版本支援表把 v6 和 v5.4.0 都標成「待定」，並註明「日期可能有很大的變動」。

### 我的觀察

以下是依目前資料的推論，不是官方說法：

1. **API 還會再變**。alpha 1 到 alpha 2 只隔六週，就改了格線、拿掉一個剛加入的元件、提高瀏覽器門檻。現在照 alpha 改寫專案，很可能 beta 時還要再改一次。
2. **瀏覽器門檻會是最大的變數**。alpha 2 已經要求 Safari 26，官方又說 v7 要用到 Safari 目前還不支援的 Anchor Positioning。v6 可能會一直貼著「最新版瀏覽器」走，這對要照顧舊裝置的網站不太友善。
3. **v6 與 v7 的間隔會縮短**。官方明說 v7 會比以往更快推出，代表 Bootstrap 可能從「五年一個大版本」改成更頻繁的節奏，升級成本會變成常態。
4. **設計系統的方向很明確**。執行時可以改的 CSS 變數、`oklch()` 自動計算色階、CSS 圖層讓自訂樣式不必跟選擇器權重硬拚，這些對做主題與品牌客製都是實質的進步，也是值得期待的部分。

### 現在該怎麼做

| 你的情況 | 建議 |
| --- | --- |
| 正式上線的專案 | 繼續用 **5.3.9**，等 v5.4.0 與 v6 beta |
| 要支援舊手機或固定版本的瀏覽器 | 至少在 v6 穩定、而且瀏覽器門檻確定之前，不要考慮 |
| 新的實驗性專案、內部工具 | 可以試用 alpha 2，但要預期 beta 前還會改 |
| 想先為 v6 做準備 | 見下方清單，這些在 v5 上就能先做 |

**現在就能在 v5 做、將來升級會輕鬆很多的事**：

- **拿掉 jQuery 的依賴**：v6 完全不支援。
- **JavaScript 改成 ES 模組、用 `import` 匯入 Bootstrap**：不要依賴 `window.bootstrap`。
- **Sass 從 `@import` 改成 `@use`**：v5 已經有警告，v6 不再支援 `@import`。
- **自訂樣式盡量用 CSS 變數**，少覆寫 Bootstrap 的內部選擇器，例如 `.row` 的邊距、`.modal-dialog` 的結構。
- **列出專案用到的元件與類別**，對照遷移指南，估計改寫的範圍。

## 這次實測了什麼

- npm 的版本與發布日期：5.3.9、6.0.0-alpha.1、6.0.0-alpha.2
- 三個版本的檔案結構、CSS 與 JavaScript 大小
- 編譯後 CSS 的格線寫法、`@layer`、`oklch()`、`light-dark()`、`.chip-input` 與 `.combobox`
- `npm audit`：alpha 1 與 alpha 2 都沒有回報漏洞
- Chromium 153：v5 的 HTML 分別套 v5 與 v6、v6 的寫法、沒加 `type="module"` 的情況

沒有測的：

- Safari、Firefox，以及低於門檻的瀏覽器實際壞成什麼樣子
- Sass 編譯與自訂主題
- Combobox、Datepicker 等新元件的實際操作
- 只匯入部分元件時的檔案大小
- 官方 skills 的安裝與實際使用
- 兩個 XSS 的觸發條件，以及 npm audit 沒有回報的原因

## 一句話複習

Bootstrap 6 把大部分工作交給瀏覽器，代價是**寫法幾乎全改、瀏覽器門檻很高、而且還在變**。alpha 2 已經把門檻拉到 Safari 26，也證明了 beta 之前還會有大改動。正式專案留在 5.3.9，現在能做的是在 v5 上先拿掉 jQuery、改用 ES 模組與 `@use`。

參考資料：[Bootstrap 6 Alpha](https://blog.getbootstrap.com/2026/10/08/bootstrap-6-alpha/)、[Bootstrap 6 Alpha 2](https://blog.getbootstrap.com/2026/11/23/bootstrap-6-alpha-2/)、[v6 遷移指南](https://getbootstrap.com/docs/6.0/guides/migration/)、[v6 安裝](https://getbootstrap.com/docs/6.0/getting-started/install/)、[v6 文件：AI](https://getbootstrap.com/docs/6.0/getting-started/ai/)、[官方 skills 目錄](https://github.com/twbs/bootstrap/tree/main/skills)、[Bootstrap 版本支援表](https://github.com/twbs/release)、[GitHub 討論：Bootstrap 6 什麼時候推出](https://github.com/orgs/twbs/discussions/41078)。
