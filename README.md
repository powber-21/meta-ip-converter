# Meta 調閱 IP 轉換工具

把 Meta（Facebook、Threads、Instagram）回覆的調閱資料 `index.html` 中的登入 IP 與時間，轉成向電信業者調閱的格式。

## 線上使用

👉 **[開啟 Meta 調閱 IP 轉換工具](https://powber-21.github.io/meta-ip-converter/)**

也可以下載 `index.html`，用瀏覽器直接開啟（可離線使用）。

## 轉換規則

- **時間**：Meta 回覆時間固定為 UTC，一律加 8 小時換成 UTC+8，格式 `2023-10-04 07:31:05`。
- **IPv6**：補成完整 128 bits（8 組、每組 4 位），展開 `::`，不省略 `0`，英文字母大寫。
- **IPv6 範例**：`2001:b400:e2ad:236a:713e:bf4:804c:1573` → `2001:B400:E2AD:236A:713E:0BF4:804C:1573`
- **IPv4**：位址維持原樣，只轉換時間。
- **配對**：依 Meta 回覆檔固定格式，`IP Address` 在前、`Time` 在後。
- **類別**：「登入 IP」來自 Ip Addresses 段落；「註冊 IP」來自 Registration Ip 段落，時間取自 Registration Date。

## 資料安全

- 所有運算都在使用者自己的瀏覽器內完成，頁面設有 Content-Security-Policy 禁止任何網路連線，資料不會上傳。
- 本儲存庫只有工具程式，**請勿把任何調閱回覆資料放進儲存庫**（`.gitignore` 已排除）。
