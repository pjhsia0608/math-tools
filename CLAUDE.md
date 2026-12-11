# math-tools — 我的班級工具總專案

## 對話開始時請先讀
進度與最近更動都在 Obsidian：`我的筆記庫/math-tools/工作筆記.md`
（完整路徑：`H:\我的雲端硬碟\我的筆記庫\math-tools\工作筆記.md`）

## 工作模式
- **加新工具**：對 Claude 說「我想做一個 XXX 工具」→ Claude 會建 `tools/<工具名>/` 子資料夾並引導製作
- **結束工作**：對 Claude 說「**收工**」→ 更新 Obsidian 工作筆記 + commit + push
- **接續工作**：對 Claude 說「**開工**」或「讀工作筆記、告訴我上次做到哪」

## 工作桌 + 三個家
- 📋 GDrive 工作桌：`H:\我的雲端硬碟\math-tools\`（自動跨電腦同步）
- 🐙 GitHub repo：`pjhsia0608/math-tools`（公開，網頁的家）
- 📘 Obsidian 駕駛艙：`我的筆記庫/math-tools/工作筆記.md`（想法的家）
- 🔥 Firebase 專案：`my-teaching-tools-edd92`（資料的家，Firestore 位於 asia-east1）

## 工具清單
（之後加新工具時會自動更新）
- `tools/torque-cross-product/`：從力矩看外積（3D 互動教學動畫，扳手 r、力 F、力矩 τ = r × F）
- `tools/cleaning-lottery/`：打掃工作抽籤（電機二甲，隨機把工作對應到座號；幹部與休學座號不抽；可列印、依座號查看、結果存在瀏覽器）

## 工作注意事項
- 學生資料一律去識別化（只用座號 + 班級代號）
- 這是公開 repo：不要 commit 任何個資、成績、金鑰
- commit 訊息要寫清楚做了什麼 + 為什麼
- 新增 Firestore 集合時，要在 `firestore.rules` 加對應白名單規則，再「部署 Firestore 規則」（`npx -y firebase-tools@latest deploy --only firestore:rules`）
- 收工前說「收工」讓 Claude 同步三方
