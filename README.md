# EntryDashboard

所有跟 Claude 一起打造的系統的入口頁面，純靜態單頁，部署在 GitHub Pages。

## 部署

1. GitHub 上開啟 repo 的 **Settings → Pages**
2. Source 選擇 **Deploy from a branch**
3. Branch 選擇這個內容所在的分支，資料夾選 `/ (root)`
4. 存檔後網址會是 `https://farmersamuel.github.io/EntryDashboard/`

## 新增 / 修改系統

編輯 `index.html` 裡 `<script>` 區塊中的 `systems` 陣列，每個系統是一個物件：

```js
{
  icon: "🌱",       // emoji 圖示
  name: "系統名稱",
  desc: "一句話說明",
  url: "https://..." // 還沒有網址就留空字串 ""，卡片會顯示「尚未上線」
}
```

不需要改其他版面程式碼。
