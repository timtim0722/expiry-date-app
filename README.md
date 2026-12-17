# 產品到期日更新 App

簡單網頁應用：掃描條碼，更新產品「現時賣緊」的到期日，並可匯出 Excel。

適合倉庫不一定嚴格先入先出、只需定期更新目前在售產品到期日的情況。

## 功能

- 相機掃條碼自動帶出產品資料
- 設定 / 更新該產品的現時到期日（同一產品只保留最新一筆）
- 列表檢視所有已設定到期日的產品（按到期日排序，顯示剩餘天數）
- 搜尋
- 一鍵匯出 Excel
- 資料存在瀏覽器 localStorage（本機，不需登入）

## 使用

1. 開啟網頁
2. 「開始掃碼」→ 允許相機
3. 掃產品條碼 → 輸入/修改到期日 → 更新
4. 需要時匯出 Excel

## 發佈到 GitHub Pages

Repo：https://github.com/timtim0722/expiry-date-app

啟用步驟：
1. Settings → Pages
2. Source: Deploy from a branch
3. Branch: main / root
4. 等待幾分鐘後即可用 `https://timtim0722.github.io/expiry-date-app/` 開啟

## 本地測試

在此資料夾執行：
```bash
python -m http.server 8000
```
開啟 http://localhost:8000

## 更新產品主檔

替換 `products.json` 後重新推送即可。
