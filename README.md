# GitHub 收巡站

一個免安裝、直接在瀏覽器執行的 GitHub 開源專案搜尋工具。它透過 GitHub API 搜尋 repository，協助使用者依主題、語言與條件探索值得關注的開源專案。

## 功能

- 搜尋與整理 GitHub repositories
- 依分類、程式語言及條件篩選結果
- 顯示專案摘要與常用 repository 資訊
- 收藏感興趣的專案
- 複製 `git clone` 指令
- 明亮／深色介面切換
- 可自訂搜尋分類
- 搜尋快取與設定保存在使用者自己的瀏覽器

## 使用方式

這是一個單檔前端工具，不需要安裝套件或啟動後端。

1. 下載或 clone 此 repository。
2. 直接以瀏覽器開啟 `index.html`。
3. 選擇分類或輸入條件，按下「收巡」開始搜尋。

```bash
git clone https://github.com/finch1979/Github-search-engine.git
cd Github-search-engine
```

也可以使用任何靜態網站伺服器預覽：

```bash
python -m http.server 8000
```

接著開啟 <http://localhost:8000>。

## GitHub API 與 token

不填 token 也能使用，但 GitHub 對匿名 API 請求設有較低的頻率限制。若遇到額度不足，可以在頁面的「設定」填入自己的 GitHub personal access token。

- 一般公開 repository 搜尋不需要授予額外 scopes。
- token 只保存在目前瀏覽器的 `localStorage`，不會傳送到本專案的後端；本工具本身沒有後端。
- token 仍會隨 API 請求送往 GitHub 官方 API。
- 請勿使用具有寫入、管理 repository 或其他不必要權限的 token。
- 不要把 token 寫入 `index.html`、commit、issue 或螢幕截圖。

GitHub API 的實際限制與 token 規則以 [GitHub REST API 文件](https://docs.github.com/rest/using-the-rest-api/rate-limits-for-the-rest-api)為準。

## 隱私說明

搜尋條件、收藏、設定、快取與可選 token 會儲存在使用者自己的瀏覽器。清除網站資料或按下頁面中的清除功能後，相關本機資料可能被移除。

本工具會直接連線至：

- `https://api.github.com`
- `https://github.com`

## 專案結構

```text
.
├── index.html   # 完整的 HTML、CSS 與 JavaScript
├── README.md    # 使用與安全說明
└── .gitignore   # 排除本機設定、憑證與生成檔案
```

## 開發

所有功能目前集中在 `index.html`。修改後請至少確認：

- 頁面能正常載入
- 匿名搜尋可以送出
- 設定與收藏可在重新整理後保留
- token 不會出現在原始碼或 Git diff
- 手機與桌面版面仍可操作

## 安全提醒

這個工具顯示的是 GitHub 上的第三方 repository。下載、clone 或執行任何專案前，仍應自行檢查來源、授權條款、依賴項目與程式碼安全性。
