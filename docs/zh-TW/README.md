# 2FA 社群主題

**[線上體驗主題](https://2fa-themes.pages.dev/)**

這是 [2FA](https://github.com/wuzf/2fa) 的公開主題庫。作者透過 Pull Request 提交完整的主題套件。維護者審核並合併後，使用支援社群目錄的 2FA 版本就能直接選用主題。

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · **[繁體中文](README.md)** · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
[Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

這裡存放完整的主題套件。作者可附上個人儲存庫的網址，供讀者查閱來源。即使作者刪除儲存庫、重新命名、改為私人或停止維護，已合併的主題仍會保留，使用者已安裝的主題也不受影響。

## 使用主題

在 2FA 中開啟 **設定 → 外觀與主題 → 主題 → 社群主題**，選擇主題，預覽後套用。主題功能自 2FA 2.0.0 起提供，使用舊版請先升級。若暫時無法載入目錄，可下載 `themes/<manifest.id>/2fa-theme.zip`，再到 **外觀與主題** 匯入。

個人主題無須上架。你也可以透過檔案或個人儲存庫網址匯入自己的主題。

想製作自己的主題，可以從範本儲存庫 [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template) 開始。格式與介面請參閱主專案的[自訂主題](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md)與[完整前端主題與 SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md)。

## 提交與更新

完整步驟請參閱[貢獻指南](../../CONTRIBUTING.md)。每個主題的目錄只保留目前版本的檔案。

```text
themes/<manifest.id>/
├── 2fa-theme.zip   可直接安裝的完整主題套件
├── theme.json      授權條款識別碼及選填的作者儲存庫網址
└── LICENSE         原始授權條款全文
```

更新時，請覆寫同一目錄中的 ZIP 並重新產生 `catalog.json`。請勿新增以版本號命名的目錄、舊版 ZIP、子模組或 Git LFS 指標。維護者可查閱 Git 提交紀錄，應用程式的主題目錄只顯示目前版本。

`catalog.json` 中的名稱、作者、說明、版本、套件識別碼、大小與 SHA-256 雜湊值均取自實際的 ZIP。應用程式直接從這個儲存庫下載套件，不會連線至中繼資料中的作者儲存庫，也不會在伺服器上執行作者的建置指令碼。

## 儲存庫檢查

請使用 Node.js 22 或更新版本執行下列指令。

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

投稿的 CI 透過 `pull_request_target` 執行目標分支的工作流程，驗證器與相依套件均取自 PR 的目標提交。工作流程僅將投稿分支簽出作為資料，驗證器會逐檔比對可信任的目標目錄樹。一般主題 PR 只能變更 `themes/**` 和 `catalog.json`。新增、修改或刪除工作流程、驗證器、測試、相依套件清單、文件或其他檔案都會導致檢查失敗。連結與投稿分支中的 `node_modules` 也會遭到拒絕。投稿分支的 `.gitignore` 不會影響檢查範圍。

驗證器也會檢查檔案格式、資源清單、雜湊值、目錄名稱與主題識別碼是否相符、授權條款及索引一致性。工作流程只有 `contents: read` 權限，不會讀取 secrets、執行投稿分支的 JavaScript 或安裝指令碼、安裝作者儲存庫的相依套件，也不會自動合併 PR。維護者仍須審查主題功能、視覺效果、第三方素材授權與執行時的行為。

本儲存庫的工具程式碼採用 [MIT](../../LICENSE) 授權。每個主題適用其目錄與套件內的授權條款。第三方字型、圖片及其他素材沿用原有授權。
