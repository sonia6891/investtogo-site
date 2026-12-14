# 存股獸 官網

存股獸（原名投資袋著走、ETF 袋著走；App 與商店名稱現在是「存股獸」）的介紹網頁。這是 Pocket Joy Studio 的產品，預計用 GitHub Pages 公開在 https://investtogo.pocketjoystudio.com/ （`CNAME` 檔不要刪）。這個 repo 只放網頁檔案（HTML、CSS、圖片），沒有 App 的程式。

| 網址 | 內容 |
|---|---|
| `/` | 首頁（只有繁體中文，App 只有 zh-Hant） |
| `/privacy/` | 隱私權政策（原本在 `https://sonia6891.github.io/etftogo/privacy`） |
| `/support/` | 支援與常見問題（原本在 `https://sonia6891.github.io/etftogo/support/`） |

- 首頁和功能總覽用 `assets/v2.css`（2026-12 改版，版面同「喵的，又要上班了」官網，顏色照黑金主題）；隱私、支援和三篇存股文章仍用 `assets/style.css`。`assets/style.css` 的顏色取自 App 的「黑金」外觀主題（`PocketCore/Sources/PocketCore/Resources/skins.json`）；沒有外部字型、沒有追蹤碼、不需要 build。
- 截圖是 App repo `marketing/appstore/` 的商店圖縮小成 600 寬 JPEG；圖示是 `App/Assets.xcassets/Skins/blackgold/` 的 3D 圖；`mascot.webp` 是 `App/Assets.xcassets/Mascot.imageset`，`card-*.webp` 是 `App/Assets.xcassets/Characters/` 的 0050、00878、00919 角色圖，都縮小轉成 WebP。商店圖換新時這裡也要換。
- 隱私權政策、支援頁的文字是從 `sonia6891/etftogo` repo 原封不動搬過來的（2026-11-14 版），只換了外框樣式。要改政策內容時，App 裡的隱私權連結（`App/Membership/MemberView.swift` 的 `MemberView.privacy`）和商店說明的網址也要一起改成這裡。
- 搜尋用：每頁的常見問題和頁首的 `FAQPage` JSON-LD 內容要一模一樣；`llms.txt` 是給 AI 搜尋讀的純文字簡介，只寫 App 裡查得到的事實。
- 使用條款用 Apple 標準許可協議（和支援頁、商店說明一致）。聯絡管道是 GitHub 問題回報頁。

## 數字從哪裡來

| 網頁上的數字 | 來源 |
|---|---|
| 怪獸會員 NT$150／月、NT$1,290／年；會員＋AI NT$390／月、NT$2,990／年 | App repo 分支 `claude/release-1.0.1`：`App/Membership/MemberView.swift`（`MembershipProducts` 四個商品、`PlanPrice.demoStore*`，2026-12-13）、`docs/2026-12-07-membership-pricing.md`（2026-12-08 定案）、`docs/listing-2.0/description.txt` |
| 前 3 天全開（AI 工具除外），之後要訂閱 | `docs/2026-12-07-membership-pricing.md`「2026-12-08 定案」、`docs/listing-2.0/description.txt`「先玩 3 天，再決定」 |
| 五套外觀主題（黑金、像素、縫線、手繪、收成） | `PocketCore/Sources/PocketCore/Resources/skins.json`、`marketing/listing/description.txt` |
| 會員七項功能 | `PocketCore/Sources/PocketCore/Models/MemberFeature.swift`、`marketing/listing/description.txt` |

App 改價時，`index.html` 的方案區、常見問題和 JSON-LD（`MobileApplication` 的 `offers`、`FAQPage`），`features.html` 的常見問題（含 JSON-LD），還有 `llms.txt` 要一起改。

## App 上架後要改的地方

- `index.html`、`features.html` 裡的商店按鈕：`class="store soon"` 改成 `class="store"`，拿掉 `aria-disabled="true"` 和 `<span class="soon-tag">即將上架</span>`，加上 `href`（App Store 的 `https://apps.apple.com/app/id…`、Google Play 的 `https://play.google.com/store/apps/details?id=…`）。
- 「iPhone 和 Android 版即將在商店上架。」那句改掉。
- 如果 Android 晚一點才上，Google Play 按鈕先保留「即將上架」。Android 上架前，隱私權政策要補 Android 的說法（現在只寫 iPhone、iOS 鑰匙圈、Apple 付款）。
