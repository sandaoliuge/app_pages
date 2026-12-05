# app_pages

私有 iOS apps 隐私政策 monorepo — 各 app 一份独立 HTML,由 GitHub Pages 部署。

## 链接

| App | 隐私政策 URL | 支持页 URL |
|---|---|---|
| [米豆尚学](./Mido/privacy.html) | https://sandaoliuge.github.io/app_pages/Mido/privacy.html | https://sandaoliuge.github.io/app_pages/Mido/support.html |
| [PDF Master](./PDFMaster/privacy.html) | https://sandaoliuge.github.io/app_pages/PDFMaster/privacy.html | — |
| [DingDong](./DingDong/privacy.html) | https://sandaoliuge.github.io/app_pages/DingDong/privacy.html | — |
| [WatchMate](./WatchMate/privacy.html) | https://sandaoliuge.github.io/app_pages/WatchMate/privacy.html | — |

## ⚠️ App Store Connect 填这里 (2026-10-04)

**不要**用 `https://zz365.top/...` —— 那个域名下没有这些页面,全是 404。
ASC 的 supportUrl / privacyPolicyUrl 一律用上表的 `sandaoliuge.github.io/app_pages/...` 地址。

米豆 v1.0 现状 (2026-12-06 实测):
- privacyPolicyUrl ✅ `.../Mido/privacy.html`
- supportUrl ⚠️ **ASC 里现在填的是 `.../Mido/privacy.html` (错, 应为 `.../Mido/support.html`)**
  —— README 老版本记的「仍指向 zz365.top 404」已过时, 那个已修;
  现在是**指向了隐私页而不是支持页**, 需老板在 ASC 网页端改 (API 可写, 但属上架元数据改动, 需拍板)

## 米豆子页面内容同步记录

| 日期 | 同步内容 |
|---|---|
| 2026-10-04 | 初版隐私政策 (含「家长端数据同步」章节) + 支持页 |
| 2026-12-06 | 按米豆 App 实际功能重写两个页面:<br>**privacy.html** — 新增「多个孩子档案」章节 + 澄清跟读录音**存本地不同步** + 同步内容加「孩子档案标识」<br>**support.html** — 修事实错误(家长中心是 **4 位 PIN** 不是算术验证) + 补 8 项核心功能 + 补 iOS 14+ / iPhone+iPad / 5 分钟自动上锁 / 「测到一半强退」修复<br>⚠️ 两份页面 = App 内 `Mido/Resources/privacy.html` 的同一份 (改动必须两边同步) |
