# 自訂遊戲

方塊遊戲的主要設定集中在 `src/index.js`、`src/patterns.js` 與 `src/style.css`。修改後重新整理瀏覽器即可套用。

## 新增目標圖樣

在 `src/patterns.js` 的 `ERROR_PATTERNS` 陣列加入一個物件：

```javascript
{
  name: "Stack Trace",
  pattern: [
    [1, 1, 1, 1, 1],
    [0, 0, 0, 0, 1],
    [1, 1, 1, 1, 1],
    [1, 0, 0, 0, 0],
    [1, 1, 1, 1, 1],
  ],
},
```

圖樣必須是 5×5，且只能使用 `0` 和 `1`。完整規則請參考 [圖樣系統](Pattern-System)。

## 新增方塊形狀

在 `src/index.js` 的 `SHAPES` 陣列加入新的二維陣列。非零數值同時代表方塊存在及其顏色代碼。

```javascript
const SHAPES = [
  // Existing shapes...
  [
    [6, 6, 0],
    [0, 6, 6],
  ],
];
```

形狀中的 `0` 代表空格。新增形狀後，旋轉、碰撞與生成邏輯會自動沿用現有機制。

## 修改方塊顏色

`src/index.js` 的 `COLORS` 物件將盤面數值對應到 CSS 色碼：

```javascript
const COLORS = {
  0: "#252526",
  1: "#f48771",
  8: "#000000",
};
```

若加入新的顏色代碼，方塊形狀必須使用相同數值。請保留 `0` 作為空格，並保留 `8` 作為 Void，除非同時修改配對判定。

## 修改掉落速度

預設方塊每 1000 毫秒自動下降一格：

```javascript
let dropInterval = 1000;
```

數值越小，方塊下降越快。例如改成 `500`，速度約為原本的兩倍。建議保持大於 `0`，並在多種裝置上測試操作是否仍然可控。

## 修改計分

配對成功時，遊戲目前固定增加 100 分：

```javascript
score += 100;
```

可將數值改成其他固定分數。若要依圖樣或速度給分，建議先在圖樣資料中加入分數欄位，再由配對成功流程讀取，避免用名稱判斷。

## 修改盤面尺寸

盤面大小及格子像素由下列常數控制：

```javascript
const COLS = 10;
const ROWS = 20;
const BLOCK_SIZE = 30;
```

修改後也必須同步調整 `src/index.html` 中 `gameCanvas` 的尺寸：

$$
\text{canvas width} = \text{COLS} \times \text{BLOCK_SIZE}
$$

$$
\text{canvas height} = \text{ROWS} \times \text{BLOCK_SIZE}
$$

例如 12×24 格、每格 25 像素時，Canvas 應設為 300×600 像素。盤面寬高至少要能容納 5×5 目標圖樣。

## 修改圖樣尺寸

`PATTERN_SIZE`、圖樣矩陣、預覽 Canvas 與預覽格子大小彼此相關。若不再使用 5×5，必須同步修改：

- `src/index.js` 中的 `PATTERN_SIZE`。
- `src/patterns.js` 中每個圖樣的矩陣尺寸。
- `src/index.html` 中 `patternCanvas` 的寬高。
- `drawTargetPattern()` 使用的預覽格子大小。

這是跨檔案變更，完成後應重新測試所有內建圖樣與盤面邊界。

## 修改介面風格

所有視覺樣式位於 `src/style.css`。常用調整位置包括：

| 選擇器 | 控制內容 |
| --- | --- |
| `body` | 字型、頁面背景與整體對齊。 |
| `.game-container` | 主盤面與側欄排列。 |
| `canvas` | 盤面邊框與陰影。 |
| `.side-panel` | 分數、目標與操作說明區。 |
| `.game-over` | 遊戲結束視窗。 |
| `@media` | 窄螢幕顯示方式。 |

修改色彩時也要確認文字與背景有足夠對比，並在桌面及窄螢幕各驗證一次。

## 自訂後檢查

- 新形狀可以生成、移動、旋轉及固定。
- 新圖樣的預覽與實際判定一致。
- Canvas 尺寸與盤面常數一致。
- Void 方塊仍只符合圖樣中的空白格。
- 遊戲結束、暫停及重新開始沒有受到影響。

[返回 Wiki 首頁](Home) | [查看開發指南](Development-Guide)