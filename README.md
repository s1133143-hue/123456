# TETRIS - 霓虹方塊

> 復古霓虹風格俄羅斯方塊遊戲 · 單一 HTML 檔 · 免安裝直接玩

## 專案概覽

本專案為一款完整實作的俄羅斯方塊 (Tetris) 遊戲，使用純 HTML + CSS + JavaScript 開發，所有程式碼封裝在單一 `index.html` 中。

### 核心技術

| 項目 | 說明 |
|---|---|
| 渲染 | HTML5 Canvas |
| 字體 | Orbitron (標題) + VT323 (數值) |
| 設計風格 | Retro-Neon / Cyberpunk |
| 相依性 | 無（零外部 JS 套件） |

---

## 功能清單

### 遊戲機制

- **20×10 遊戲舞台**：以二維陣列 `grid[20][10]` 管理方塊狀態
- **7 種經典方塊**：I (靛青)、J (藍)、L (橙)、O (黃)、S (綠)、T (紫)、Z (紅)
- **碰撞偵測**：移動/旋轉前預判邊界及已固定方塊
- **SRS 旋轉系統**：90° 順時針旋轉 + 完整踢牆 (Wall Kick) 偏移表
- **Ghost Piece**：半透明顯示方塊落點預測
- **7-Bag 隨機系統**：每 7 塊一輪隨機出塊，杜絕連續爛塊
- **消行與計分**：同時消 1/2/3/4 行分別得 100/300/500/800 分（× 等級倍率）
- **等級與速度**：每消 10 行升一級，掉落間隔從 1000ms 遞減至最低 100ms
- **Hard Drop 獎勵**：瞬間落底，每格 +2 分

### 操作控制

| 按鍵 | 動作 |
|---|---|
| ← / → | 左右移動 |
| ↑ | 順時針旋轉 |
| ↓ | 軟降（加速下落） |
| Space | 硬降落（直接到底） |
| C / Shift | Hold 暫存方塊 |
| R / Restart 按鈕 | 重新開始遊戲 |

### 介面面板

- **Score**：目前分數
- **Level**：目前等級（隨消行數提升）
- **Lines**：已消除行數
- **Next**：下一塊方塊預覽
- **Hold**：暫存方塊顯示
- **Controls**：操作按鍵提示
- **Game Over 覆層**：顯示最終分數與重新開始按鈕

### 視覺設計

- 深色背景 `#0a0a1a` 搭配放射性光暈效果
- 每塊方塊使用 Radial Gradient 呈現立體感 + `shadowBlur` 霓虹發光
- 半透明玻璃面板 (`backdrop-filter: blur`)
- 標題漸層文字 Cyan→Pink
- 細微的格線與邊框高光

---

## 專案結構

```
C:\Users\user\Desktop\123456\
├── index.html          # 主遊戲檔案（HTML + CSS + JS）
├── README.md            # 本文件（專案說明 + 變更記錄）
└── .omo/                # OpenCode 設定目錄
```

---

## 使用方式

直接用瀏覽器開啟 `index.html` 即可：

```
C:\Users\user\Desktop\123456\index.html
```

支援所有現代瀏覽器 (Chrome, Edge, Firefox, Safari)。

---

## 變更記錄 (Changelog)

> 此區塊記錄所有對本專案的修改歷史。由 git post-commit hook 自動更新。


### 2026-05-27 -- 848cf42

- feat: add meta description for SEO

### 2026-05-27 -- ed8c777

- feat: complete Tetris game with neon theme

---

*最後更新：2026-05-27
