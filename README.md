# GREAT Score

以初診治療前資料評估成人 Graves’ disease 抗甲狀腺藥物療程後的復發風險。文獻、計分、族群限制見網站。無後端或套件依賴。請勿提交個案資料。

## GitHub 與 Cloudflare Pages

將本目錄內容放在 GitHub 儲存庫的 main 分支。在 Cloudflare Workers & Pages 建立 Pages 專案，連結該儲存庫，正式分支選 main，框架選 None，建置指令留白，輸出目錄填 public。直接上傳時只上傳 public 內的檔案。

## 離線使用

用瀏覽器開啟 public/index.html 即可。範例為虛構資料，預期 3 分，Class II，44%。計算使用原始模型，無法據此單獨決定是否停藥。
