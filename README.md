# adapter-pastebin-worker

> [Pastebin Worker](https://github.com/SharzyL/pastebin-worker)（自架 pastebin／短網址，1k★）的 SmallGreen 適配 repo（Path C）。

[![conformance](https://github.com/smallgreen-cloud/adapter-pastebin-worker/actions/workflows/conformance.yml/badge.svg)](https://github.com/smallgreen-cloud/adapter-pastebin-worker/actions/workflows/conformance.yml)

**驗證等級：Discovered**（收錄 ≠ 驗證）

上游程式碼不在本 repo：[UPSTREAM.md](UPSTREAM.md) 鎖定 commit、[.smallgreen/](.smallgreen/) 契約三檔、[patches/](patches/)（KV-only 降級——未啟用 R2 的帳號適配，上游原生 R2_THRESHOLD 參數實現，非改碼）、[AGENTS.md](AGENTS.md) 非互動部署路徑。

## 資料流向（信任揭露）

paste 內容存部署者自己帳號的 KV，自帶過期（預設 7 天、上限 90 天）。Worker 無任何外連、無遙測。預設無登入：知道連結可讀，管理靠 manageUrl。

License：MIT（隨上游）。
