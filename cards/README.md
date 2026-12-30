# 名片資料庫

獨立於業務管理平台：自己的試算表「名片資料庫」、自己的 Apps Script（`../cards-script/Code.gs`）、自己的部署網址。

- 網址：https://rickchen168.github.io/sales-visit-log/cards/
- 權限：`@reas.com.tw` 帳號，而且 Email 列在試算表「名片資料庫」的「帳號」分頁。
- 辨識金鑰：Apps Script →「專案設定」→「指令碼屬性」新增 `ANTHROPIC_API_KEY`（或 `GEMINI_API_KEY`）。照片只用來辨識，不保存。
- 聯絡人資料不可放進這個公開 repo。

安裝：建立試算表 → 擴充功能 → Apps Script → 貼上 `Code.gs` → 執行 `setup` 並授權 → 部署為網頁應用程式（執行身分：我；存取權：任何人）→ 把網址填進 `index.html` 的 `SCRIPT_URL`。
