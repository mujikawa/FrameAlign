<p align="right">
  <a href="./README.md">English</a> | <strong>繁體中文</strong>
</p>

# FrameAlign for PowerPoint

**FrameAlign** 是一款專為 Windows 版 Microsoft PowerPoint 打造的免費排版外掛（COM Add-in），協助你快速完成物件對齊、均分、無間距／指定間距貼近、跨頁位置尺寸同步、等比例定框貼圖、批次定框裁圖、固定格線框架建立與物件排序。

> 支援 Windows 10 / 11 與 Microsoft PowerPoint 桌面版（64 位元與 32 位元皆適用，免系統管理員權限即可安裝，支援單步 `Ctrl + Z` 復原）。

---

## 功能一覽

> 完整操作步驟、前置選取條件與常見注意事項，請見 **[完整功能使用說明（USER_GUIDE.md）](./USER_GUIDE.md)**（外掛內亦提供離線「使用說明」視窗）。

| 群組 | 功能說明 |
|---|---|
| **相對對齊 / 絕對對齊** | 九宮格方向對齊（含四角、水平置中、垂直置中），可選依選取範圍或依整張投影片對齊 |
| **貼近** | 向左、右、上、下緊密貼齊或保留指定間距（預設 `0 / 4 / 6 / 8 / 12 / 16 / 24 pt` 或自訂 `pt / cm`）；支援 `0° / 90° / 180° / 270°` 旋轉物件 |
| **位置尺寸** | 跨頁複製物件的視覺位置與尺寸，一鍵套用至另一頁物件，並支援部分套用（僅位置／僅尺寸／僅寬度／僅高度） |
| **相對均分 / 絕對均分** | 依選取物件範圍或整張投影片寬高進行水平、垂直均分 |
| **定框貼圖** | 將剪貼簿內容等比例貼入選取框架，支援九向對齊定位；圖片、圖形、群組與 OLE 物件皆可 |
| **填框貼圖** | 等比例填滿選取框架並自動裁切溢出邊緣，保留原始圖片原生裁切（可再調整） |
| **定框裁圖** | 一張照片搭配一個或多個未旋轉矩形框一次批次裁圖；支援已縮放、水平／垂直翻轉與 `0° / 90° / 180° / 270°` 旋轉照片 |
| **建立框架** | 依選取物件比例，或固定 `16:9`、`4:3`、`1:1` 比例建立單框與每排 2～6 格框架 |
| **排序物件** | 依固定格線等比例排列物件（每排 2～6 格），支援「依選取順序」或「依目前畫面位置」排序 |
| **順序** | 快速將選取物件移至最上層或最底層 |

---

## 系統需求

- **作業系統**：Windows 10 / Windows 11
- **軟體環境**：Microsoft PowerPoint 桌面版（Office 2013 / 2016 / 2019 / 2021 / Microsoft 365，支援 64 位元與 32 位元）
- **執行環境**：Windows 內建 .NET Framework 4.8（不須額外安裝 VSTO Runtime 或管理者權限）
- **不支援**：macOS 版 PowerPoint、PowerPoint 網頁版

---

## 安裝方式（免管理員權限）

1. 前往 [Releases 頁面](https://github.com/mujikawa/FrameAlign/releases) 下載最新版本的 **`FrameAlign-v1.1.0-Setup.exe`**。
2. **完全關閉所有 PowerPoint 視窗**。
3. 雙擊 `FrameAlign-v1.1.0-Setup.exe`，依精靈點選「下一步 → 安裝 → 完成」。
4. 重新開啟 PowerPoint，上方功能區即會出現 **`FrameAlign`** 分頁。

> **小提示**：
> - 所有多步驟裁圖、貼圖與排序皆支援單步 `Ctrl + Z` 復原。
> - 在 `FrameAlign` 分頁任一按鈕按右鍵 →「新增至快速存取工具列」，即可搭配 `Alt` 快捷鍵使用。

### 解除安裝

1. 完全關閉所有 PowerPoint 視窗。
2. 打開 Windows「設定」→「應用程式」→「已安裝的應用程式」，找到 **FrameAlign for PowerPoint** 點選「解除安裝」即可完整移除。

---

## 常見問題

**Q：執行 `FrameAlign-v1.1.0-Setup.exe` 時 Windows SmartScreen 跳出「Windows 已保護您的電腦」？**  
本工具為免費個人開發專案，未購買付費商業程式碼簽章憑證。下載後可先比對 Releases 頁面提供的 `SHA-256` 校驗碼確認檔案完整無竄改，再點擊「其他資訊」→「仍要執行」完成安裝。

**Q：安裝後 PowerPoint 沒出現 `FrameAlign` 分頁？**  
請打開 PowerPoint →「檔案」→「選項」→「增益集」→ 底部管理選擇「COM 增益集」→ 按「執行」，確認已勾選 **FrameAlign**；若在「停用的項目」中看到它，請重新啟用並重開 PowerPoint。

**Q：如何回報問題或建議功能？**  
請在 PowerPoint 的 `FrameAlign` 分頁點擊「關於 → 版本資訊」→「**複製環境資訊**」，並至 [Issues](https://github.com/mujikawa/FrameAlign/issues) 貼上環境資訊與操作步驟。

---

## 授權條款（Freeware）

本專案為免費軟體（Freeware），詳見 [LICENSE](./LICENSE)。  
歡迎個人與團隊免費下載使用；未經作者書面授權，禁止反編譯、修改、重製或任何形式之商業轉售。

Copyright © 2026 **KeithLee**. All rights reserved.
