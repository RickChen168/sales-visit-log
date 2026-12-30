# 名片管理 App

獨立於業務管理平台：自己的試算表「名片資料庫」、自己的 Apps Script（`../cards-script/Code.gs`）、自己的部署網址。

- 使用者頁：https://rickchen168.github.io/sales-visit-log/cards/ 。任何 `@reas.com.tw` 公司 Google 帳號都能登入，只看得到、只能改自己新增的名片；`ADMIN_EMAIL` 登入時多一個「全部名片」分頁，內容和管理後台相同。
- 管理後台：https://rickchen168.github.io/sales-visit-log/cards/admin/ 。只有 `Code.gs` 的 `ADMIN_EMAIL` 能登入，看得到全部名片、新增帳號與時間、產業分類、產品服務匹配度與銷售建議。權限由後端檢查。
- AI 分析：管理者打開後台時，自動分析還沒分析過的名片，結果存在「分析」分頁。只送出公司、部門、職稱、網站、備註。
- 產品內容：試算表「產品」分頁，可直接修改；第一欄填「銷售守則」的列會當成寫建議時的規則（內部規則只寫在試算表，不要放進 repo）。
- 辨識金鑰：Apps Script →「專案設定」→「指令碼屬性」新增 `ANTHROPIC_API_KEY`（或 `GEMINI_API_KEY`）。照片只用來辨識，不保存。
- 聯絡人資料不可放進這個公開 repo。

安裝：建立試算表 → 擴充功能 → Apps Script → 貼上 `Code.gs` → 執行 `setup` 並授權 → 部署為網頁應用程式（執行身分：我；存取權：任何人）→ 把網址填進 `index.html` 的 `SCRIPT_URL`。
