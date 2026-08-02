# UPSTREAM

| 欄位 | 值 |
|---|---|
| 上游 | [SharzyL/pastebin-worker](https://github.com/SharzyL/pastebin-worker) |
| 鎖定 commit | `0835cac4ab8f974035d31845f5c2b93b0c85b5c6` |
| License | MIT |
| 鎖定日期 | 2026-08-02 |

## patches 對照

| patch | 內容 | 為什麼 |
|---|---|---|
| 0001-kv-only-free-tier.patch | wrangler.toml：workers_dev=true＋移除 custom domain routes／r2_buckets／每日 R2 清理 cron；KV id 與 DEPLOY_URL/TOS 改佔位符；R2_THRESHOLD 20K→20M＝R2_MAX_ALLOWED | 上游 wrangler.toml 直接 commit 維護者本人的域名、KV id 與 R2 bucket；R2 為門檻式依賴（>20K 走 R2）——未啟用 R2 的帳號（含驗證沙盒）以上游原生參數把門檻拉到上限即全走 KV（B run E42 的設定級降級，非改碼）。副作用：MPU 大檔 API 不可用、單檔上限 20M |

## 同步程序

1. `gh api repos/SharzyL/pastebin-worker/commits/master --jq .sha` 取新 commit，與鎖定值 diff 審閱（重點：wrangler vars 清單、storage 層 R2/KV 分流邏輯、doc/api.md）
2. 對新 commit `git apply --check patches/*.patch`
3. 更新本檔與 profile.yaml 的 `upstream.commit`（兩處一致，CON-6 驗證）
