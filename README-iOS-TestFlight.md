# 封測互助平台 iOS Capacitor / TestFlight 準備（2026-12-31）

狀態：本機 iOS 專案已建，未送審、未上傳、未改正式網站（kaibo-tester.web.app）。

## 已完成證據
- 隔離目錄 `ios-capacitor/`，`www/` 為正式站資產副本（index/guide/privacy/manifest/sw/firebase-config/icons/cover）。
- Capacitor 9.1.1（同啵啵 shuya-game-git），`npx cap add ios` 成功、`npx cap sync ios` 成功。
- Bundle ID `org.eu.daizuo.tester`（同 Android Play），App 名「封測互助平台」，1024 圖示由 icon-512 放大。
- Workflow `.github/workflows/ios-build.yml`：沿用啵啵流程 macos-26-intel + Xcode 26.3 + unsigned Archive + 內嵌 framework 重簽 + Export automatic signing（ASC Admin key）+ altool 上傳驗證 log。手動觸發，upload 可關。

## 卡點（上傳 TestFlight 前必須）
1. **ASC 新 App 紀錄**：org.eu.daizuo.tester 在 App Store Connect 尚無紀錄（未查證，需瀏覽器 torotyas@yahoo 登入確認/建立；建立需名稱、SKU、主語言、Bundle ID 先在 Developer 註冊 App ID）。沒有紀錄 altool 上傳會被拒。
2. **Repo 與 Secrets**：本專案尚未推到 GitHub。建議推到 daizuo-service repo 的 `tester-ios/` 或新 repo，並在該 repo 設 ASC_KEY_ID / ASC_ISSUER_ID / ASC_PRIVATE_KEY / APPLE_TEAM_ID（啵啵的 secrets 在 shuya-game repo，不自動共用）。私鑰不經聊天傳遞。
3. **Google 登入在 WKWebView 大概率被擋**（Google disallowed_useragent）：平台登入用 Firebase signInWithRedirect/Popup，Capacitor 內嵌 WebView 通常失敗。TestFlight 前應接原生登入（如 @capgo/capacitor-social-login，同啵啵）或系統瀏覽器 OAuth 回跳，並把 iOS bundle 加入 Firebase 專案 kaibo-tester（GoogleService-Info.plist、URL scheme）。未做前只能驗大廳瀏覽，登入/登記未驗。
4. **Guideline 4.2 網頁包殼風險**：純網站包裝可能被退；TestFlight 內測不受影響，正式送審前需原生價值（推播、原生登入、分享等）。本次不送審。
5. 期限：age rating 回覆 2027-01-15、Apple Developer app security assessment 2027-01-31（本人）。

## 下一步（需核准）
推 repo + 設 secrets → ASC 建 App 紀錄 → 手動觸發 workflow（upload=true）→ TestFlight 內測驗登入大廳登記 → 修原生登入。
