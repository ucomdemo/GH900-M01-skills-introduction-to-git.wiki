# 開發指南

本頁說明如何在本機執行、修改及驗證方塊遊戲。

## 環境需求

- 現代桌面瀏覽器，例如 Chrome、Edge 或 Firefox。
- 文字編輯器，建議使用 Visual Studio Code。
- Git，用於取得原始碼及管理版本。

專案沒有第三方套件，也不需要執行 `npm install`。

## 取得專案

```powershell
git clone https://github.com/AnitaHome/GH900-M01-0620-skills-introduction-to-git.git
Set-Location GH900-M01-0620-skills-introduction-to-git
```

## 啟動遊戲

直接使用瀏覽器開啟 `src/index.html` 即可。修改檔案後重新整理頁面，就能看到最新結果。

若瀏覽器限制本機檔案行為，也可在 repository 根目錄啟動簡易 HTTP server：

```powershell
python -m http.server 8000
```

接著開啟 `http://localhost:8000/src/`。

## 開發位置

| 需求 | 修改檔案 |
| --- | --- |
| 調整介面文字或 HTML 結構 | `src/index.html` |
| 調整版面、色彩或響應式樣式 | `src/style.css` |
| 新增或修改目標圖樣 | `src/patterns.js` |
| 修改遊戲規則、控制或計分 | `src/index.js` |

## 建議工作流程

1. 從 `main` 建立功能分支。
2. 只修改與需求直接相關的檔案。
3. 在瀏覽器重新載入並測試受影響功能。
4. 檢查瀏覽器開發者工具的 Console 是否有錯誤。
5. 使用 `git diff` 確認沒有無關變更。
6. 更新相關 README 或 Wiki 頁面。
7. 提交變更並建立 Pull Request。

## 手動驗證清單

目前專案沒有自動化測試，變更後至少確認：

- 頁面載入後會顯示遊戲盤面與目標圖樣。
- 方塊會依預設間隔自動下降。
- 左右、旋轉、軟降與直接落下操作正常。
- 方塊不會穿過邊界或已固定方塊。
- 按下 `P` 可暫停，再次按下可繼續。
- 完成目標後增加 100 分、清空盤面並更新目標。
- 方塊堆到生成位置時會顯示遊戲結束視窗。
- Restart 可重新開始並將分數歸零。
- 窄螢幕下盤面與側欄仍可閱讀，且不互相遮擋。

## 除錯方式

在瀏覽器按 `F12` 開啟開發者工具：

- **Console**：查看 JavaScript 語法錯誤或找不到變數等問題。
- **Sources**：設定中斷點並檢查 `board`、`currentPiece` 與 `targetPattern`。
- **Elements**：確認狀態文字及遊戲結束視窗的 class 是否正確更新。

若目標圖樣沒有顯示，優先確認 `patterns.js` 是否在 `index.js` 之前載入，以及新增矩陣是否維持 5×5。

## 文件維護

遊戲規則改變時，請同步更新：

- 玩家操作或得分規則：[遊戲指南](Game-Guide)
- 圖樣格式或判定規則：[圖樣系統](Pattern-System)
- 檔案責任或流程：[程式架構](Architecture)
- 新增設定選項：[自訂遊戲](Customization)
- 已知限制與規劃：[已知問題](Known-Issues)及[開發藍圖](Roadmap)

[返回 Wiki 首頁](Home) | [查看程式架構](Architecture)