# AGENTS.md — Pastebin Worker 部署引導（跨 CLI）

你是導遊不是裁判：每一關綠燈由機械驗證判定。同一步驟失敗 3 次即停，記錄卡點。使用者確認不超過 3 次。

## 前置

- node 20+、pnpm；`CLOUDFLARE_API_TOKEN`＋`CLOUDFLARE_ACCOUNT_ID` 環境變數（Workers＋KV Edit 權限）
- 帳號需已註冊 workers.dev 子網域。**部署 URL 依賴此值，必須實際查詢後填入，不可沿用範例佔位符**：

```bash
SUBDOMAIN=$(curl -s -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  "https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/workers/subdomain" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['result']['subdomain'])")
echo "$SUBDOMAIN"   # 空值或報錯＝子網域未註冊，須先註冊（見疑難排解）
```
- 本 adapter 為 KV-only 降級（單檔上限 20M、MPU 分段上傳不可用）；帳號有 R2 者可還原 patch 的 r2_buckets 段回復雙層儲存

## 步驟

### 1. 說明與同意（確認 1）

讀 `.smallgreen/profile.yaml` 向使用者說明：這是 pastebin／短網址／檔案分享服務；內容存自己帳號的 KV，預設 7 天過期（上限 90 天）；預設無登入——知道連結即可讀，管理靠建立時回傳的 manageUrl；無遙測、無外連。順帶確認 TOS 顯示欄位（維護者名／聯絡信箱）要填什麼。

### 2. 組裝

```bash
git clone https://github.com/SharzyL/pastebin-worker.git pastebin-worker && cd pastebin-worker
git checkout 0835cac4ab8f974035d31845f5c2b93b0c85b5c6   # 與 UPSTREAM.md 一致
git apply <本repo>/patches/0001-kv-only-free-tier.patch
pnpm install   # 上游有 pnpm-lock.yaml
```

### 3. 建 KV 並填佔位符

```bash
npx wrangler kv namespace create PB
# 取輸出的 id，連同部署 URL 與 TOS 欄位一起填入：
sed -i '' \
  -e 's/REPLACE_WITH_KV_NAMESPACE_ID/<id>/' \
  -e "s|REPLACE_WITH_DEPLOY_URL|https://pb.$SUBDOMAIN.workers.dev|" \
  -e 's/REPLACE_WITH_MAINTAINER_NAME/<維護者名>/' \
  -e 's/REPLACE_WITH_CONTACT_EMAIL/<聯絡信箱>/' wrangler.toml   # macOS；Linux 去掉 ''
python3 -c "import tomllib; tomllib.load(open('wrangler.toml','rb'))"   # 生成後必驗 TOML
# 佔位符殘留檢查——REPLACE_WITH_* 或角括號佔位符留在檔內即為未完成，必須為零命中：
! grep -nE 'REPLACE_WITH_|<[^>]*子網域[^>]*>|<你的' wrangler.toml || { echo "佔位符未替換，停止"; exit 1; }
```

### 4. 建置＋部署（確認 2）

```bash
pnpm run build:frontend
pnpm run deploy        # 注意：pnpm 10+ 會把裸 `pnpm deploy` 攔成內建指令（ERR_PNPM_CANNOT_DEPLOY，E40）——一定走 run
```

### 5. 驗收（確認 3）

照 `.smallgreen/acceptance.yaml`：

1. `GET /` → 200；`GET /doc/api` → 200（API 文件頁在 /doc 前綴下，/api 是 404——C run 1 實測）
2. `curl -F "c=hello" <URL>/` → JSON 含 url＋manageUrl（欄位名以 doc/api.md 為準）
3. GET url 回原文；以 manageUrl DELETE 後 GET → 404
   - 顯示頁 role 前綴路由（C run 截圖批次補記，上游 handleRead.ts）：`/d/<name>` 語法高亮頁、`/a/<name>` markdown 渲染、`/m/<name>` metadata、`/<name>` 原始文字——展示用截圖走 `/d/`
   - 部署完成後約 40 秒內 POST / 可能回 1042（同期 GET / 已 200）＝部署傳播期暫態，POST 驗收要加一次 retry
4. 上傳 >20M → 413（降級上限如實生效）

全過才算完成（Build 成功不算）。

## 維護與移除

照 `.smallgreen/maintenance.yaml`。KV-only 降級最先撞到的限額是 KV writes 1,000/day——高頻寫入情境要看 quota_watchdog。移除＝刪 Worker＋KV namespace＋repo 副本。
