# App Inventor 網頁模擬器（課堂版）

在瀏覽器裡直接執行 MIT App Inventor 專案（.aia）的簡化模擬器。非官方工具，畫面與行為和真實手機會有差異。

## 檔案說明

| 檔案 | 用途 |
|---|---|
| `index.html` | 模擬器本體（單一檔案，不需要安裝任何東西） |
| `projects.json` | 課堂專案清單，決定「課堂專案」選單裡有哪些專案 |
| `projects/` | 放課堂要用的 .aia 檔 |

## 架設到 GitHub Pages

1. 登入 GitHub，按右上角「＋」→「New repository」，取個名字（例如 `ai-sim`），設成 **Public**，建立。
2. 在新的 repository 頁面按「uploading an existing file」，把這個資料夾裡的**所有檔案和 `projects` 資料夾**拖進去，按「Commit changes」。
3. 到「Settings」→ 左側「Pages」→「Build and deployment」，Source 選「Deploy from a branch」，Branch 選 `main`、資料夾選 `/ (root)`，按「Save」。
4. 等 1～2 分鐘，網址會是：`https://你的帳號.github.io/ai-sim/`

## 新增課堂專案

1. 在 App Inventor 選「專案 → 匯出選定的專案 (.aia) 到我的電腦」。
2. 把 .aia 檔上傳到 GitHub 的 `projects` 資料夾。
3. 打開模擬器網站，按右上角「老師工具」，把同樣的 .aia 檔拖進去，填好**代號**（只能用英文、數字和 `-`，例如 `week3-guess`）和**標題**。
4. 按「複製」，到 GitHub 編輯 `projects.json`，整個內容換成剛剛複製的文字，按「Commit changes」。
5. 等 1 分鐘後重新整理網頁，專案就會出現在「課堂專案」選單。

`projects.json` 的格式：

```json
[
  { "id": "week3-guess", "title": "第 3 週：猜數字", "file": "projects/week3-guess.aia", "desc": "可不填" }
]
```

目前裡面的 `week1-counter`、`week2-paint` 是示範用，可以直接刪掉換成自己的。

## 分享給學生

- 每個專案都有專屬網址：`https://你的帳號.github.io/ai-sim/#代號`，學生打開就直接載入那個專案。
- 在模擬器選好專案後按「🔗 分享」，可以複製連結或顯示 QR Code（可投影，或右鍵另存圖片貼到講義、Google Classroom）。
- 內建範例的代號是 `demo1`～`demo7`。

## 注意事項

- **直接雙擊 `index.html`** 也能用（上傳 .aia、內建範例），但瀏覽器不允許讀取 `projects.json`，所以不會有課堂專案；請用 GitHub Pages 網址開啟。
- **相機、麥克風**：用 GitHub Pages（https）開啟時，瀏覽器會詢問是否允許，允許後就能使用電腦的相機和麥克風。
- **網路請求（Web 元件）**：大多數網站不允許其他網頁直接讀取資料，連不到時可以在右側「網路請求」貼上模擬回應。
- **TinyDB、CloudDB、FirebaseDB、檔案**都是模擬的，資料只存在目前的分頁，重新整理就會清空。
