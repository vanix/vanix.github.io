---
author: 宅爸
date: 2026-12-09 09:00:00 +0800
layout: post
permalink: /2026/12/app-inventor-setup.html
title: App Inventor 環境設定教學｜安裝 MIT AI2 Companion，10 分鐘讓手機跑起第一個 App
description: "App Inventor 環境設定完整教學：用 MIT 的線上積木平台寫 Android App，先搞懂「設計畫面 → 寫積木 → 手機測試」三步驟，再照著安裝 MIT AI2 Companion、掃 QR Code 連線，最後用一個「按鈕按下去就顯示 Hello World」的小程式驗證環境沒問題。文中整理手機 App、模擬器、USB 連線三種測試方式差異，以及掃不到 QR Code、模擬器連不上等常見問題，適合完全沒有程式基礎、想帶學生或自己入門 App Inventor 的人。"
categories: [資訊教學, 程式教學]
tags: [App Inventor, MIT App Inventor, 積木程式, Android App, 程式教學, 手機App, 教學]
image:
  path: /assets/images/cover/app-inventor-setup.png
  alt: App Inventor 環境設定教學封面，用積木與手機示意第一個 Android App
---

App Inventor 的環境設定只有三件事：**到 MIT App Inventor 網站開一個專案、手機安裝 MIT AI2 Companion、掃網頁上的 QR Code**。三步做完，你在電腦上拉好的畫面就會即時出現在手機上，按鈕按下去也有反應，這樣就可以開始上課了。

這篇是「App Inventor 超入門」系列第 1 集，只做環境設定與第一個測試 App，不講語法。後面的變數、條件判斷、迴圈、清單、顏色與 AI 影像辨識，都會在這個基礎上繼續加。

## App Inventor 是什麼？為什麼適合初學者？

**App Inventor 是 MIT（麻省理工學院）開發的免費線上工具，用「積木」拼程式，不用打一行程式碼就能做出 Android App。** 它在瀏覽器裡操作，寫好的專案存在雲端，換一台電腦登入同一個帳號就能繼續做。

它跟一般文字程式最大的差別在這裡：

| 比較項目 | App Inventor | Python／Java 等文字程式 |
|:---|:---|:---|
| 寫程式方式 | 拖拉積木，語法由積木長相幫你記 | 自己打每一行程式碼 |
| 畫面設計 | 所見即所得，直接拉按鈕、圖片、畫布 | 另外學 UI 框架 |
| 測試方式 | 手機掃 QR Code 即時預覽 | 需要編譯、打包、安裝 |
| 產出 | 可打包成 APK，裝在 Android 手機 | 看語言與框架而定 |
| 適合對象 | 沒有基礎、想先理解「程式邏輯」的人 | 想深入演算法與系統開發的人 |

## 開始前要先準備什麼？

只要三樣東西：

1. **一個 Google 帳號**（App Inventor 用 Google 帳號登入）
2. **一台能上網的電腦**（Windows、Mac、Chromebook 都可以，用 Chrome 瀏覽器最穩）
3. **一支 Android 或 iPhone 手機**（想直接用手機測試的話）

> 沒有手機也能做，但要在電腦上裝模擬器。

## 第一步：到官網開專案

先 Google 搜尋「App Inventor」，第一個 `appinventor.mit.edu` 就是官方網站。網站有完整的教學資源，包含「程式設計一小時」的課程與各種範例文件，之後想延伸練習都可以回來挖。

![MIT App Inventor 官方網站，上方有教學資源與程式設計一小時的課程入口](/assets/images/blog/app-inventor-ep1/app-inventor-setup-mit-resources.jpg)
_MIT App Inventor 官網的教學資源頁，除了課程文件，也有給老師的教案。_

接著點「Create Apps」登入 Google 帳號，進入「我的專案」後按「新增專案」，取一個英文名字（例如 `test`、`lesson1`），按下確定就會進入設計畫面。

![App Inventor 新增專案的畫面，輸入專案名稱後按確定](/assets/images/blog/app-inventor-ep1/app-inventor-setup-new-project.jpg)
_新增專案時只要填專案名稱，其他設定保持預設即可。_

## 第二步：選一種測試方式

App Inventor 的程式「不能在網頁上直接執行」，一定要送到手機或模擬器才會動。官方提供四種方式：

![App Inventor 官方說明的四種測試方式，包含手機 App、Chromebook、模擬器與 USB 連線](/assets/images/blog/app-inventor-ep1/app-inventor-setup-test-page.jpg)
_官方「測試設定說明」頁把四種連線方式列得很清楚。_

| 方式 | 需要什麼 | 優點 | 缺點 |
|:---|:---|:---|:---|
| ① 手機＋Wi-Fi（推薦） | Android／iPhone＋MIT AI2 Companion | 最快、最真實，改完立刻看到 | 手機和電腦要在同一個 Wi-Fi |
| ② Chromebook | Chromebook | 免安裝 | 多數人沒有 Chromebook |
| ③ 電腦模擬器 | 電腦先裝模擬器 | 沒有手機也能做 | 模擬器吃資源、連線偶爾卡 |
| ④ USB 連線 | Android 手機＋傳輸線 | 不用同一個 Wi-Fi | 要裝驅動，iPhone 不支援 |

![官方測試方式文件中的前兩種：手機 App 與 Chromebook](/assets/images/blog/app-inventor-ep1/app-inventor-setup-four-methods.jpg)
_第一種「Android 或 iOS 裝置＋Wi-Fi」就是宅爸課堂上主要使用的方式。_

> **建議**：如果你是學生、家裡有手機，直接選第 ① 種。真的沒有手機再用模擬器，不要一開始就折騰模擬器，很容易卡在安裝就放棄。
{: .prompt-tip }

## 第三步：手機安裝 MIT AI2 Companion 並掃 QR Code

到 App Store 或 Google Play 搜尋 **MIT AI2 Companion** 安裝。裝好之後：

1. 電腦端在 App Inventor 右上角點「連線」→「AI 伴侶」
2. 網頁會跳出一個 QR Code 與 6 碼連線代碼
3. 手機打開 MIT AI2 Companion，按「scan QR code」掃描
4. 掃到之後，手機就會顯示你剛剛設計的畫面

![App Inventor 的 AI Companion 連線視窗，左邊是 QR Code，右邊是手機上的掃描畫面](/assets/images/blog/app-inventor-ep1/app-inventor-setup-ai-companion-qr.jpg)
_「AI 伴侶」視窗裡的 QR Code 與 6 碼代碼，手機掃描或手動輸入都可以連線。_

連上之後，**電腦上改畫面、手機上幾乎同步更新**，這就是 App Inventor 最方便的地方：不用每次改一點就重新打包安裝。

> **小提醒**：如果手機掃不到，先確認電腦與手機連的是同一個 Wi-Fi；用學校網路常常會擋裝置互連，改用手機熱點通常就通了。
{: .prompt-warning }

## 第四步：做一個「按鈕按下去就變字」的測試 App

環境設定完，用最小的小程式驗證一下。回到設計畫面：

1. 從左側「使用者介面」拉一個 **文字標籤（Label）**
2. 再拉一個 **按鈕（Button）**
3. 切到右上角「程式設計」，點左邊的「按鈕1」
4. 拉出「當 按鈕1 被點選」積木
5. 再從「標籤1」拉出「設定 標籤1 文字為」，接上文字積木 `hello world`

![App Inventor 程式設計頁，用「當按鈕1被點選就設定標籤1文字」的積木測試環境](/assets/images/blog/app-inventor-ep1/app-inventor-setup-hello-world-blocks.jpg)
_只要這兩塊積木，就能確認「事件 → 動作」的流程在手機上正常運作。_

回到手機按一下按鈕，標籤文字變成 `hello world`，就代表環境完全沒問題。

**為什麼要先做這一步？** 因為後面每一堂課都會重複這個循環：**拉介面 → 拼積木 → 手機測試**。先把這個循環跑順，之後學變數與判斷才不會被環境問題卡住。

## App Inventor 環境設定常見問題（FAQ）

### Q1：App Inventor 要付費嗎？

不用。App Inventor 由 MIT 維護，寫程式、雲端專案、打包 APK 都免費。只有你要上架 Google Play 時，才需要付 Google 的一次性開發者費用。

### Q2：iPhone 可以用嗎？

可以。iPhone 安裝 MIT AI2 Companion 後一樣能掃 QR Code 即時測試。但要注意：**打包 APK 只支援 Android**，iPhone 只能做「即時預覽」，無法把 App 裝進手機。

### Q3：一定要用 Chrome 嗎？

官方支援 Chrome 與 Edge 等 Chromium 核心瀏覽器。Safari 與 Firefox 偶爾會有積木拖曳不順的問題，建議直接用 Chrome。

### Q4：掃 QR Code 一直連不上怎麼辦？

依序檢查三件事：手機與電腦是否同一個 Wi-Fi、學校或公司網路是否封鎖裝置互連（改用手機熱點測試）、MIT AI2 Companion 是否為最新版。若還是不行，改用模擬器或 USB 連線。

### Q5：專案會不會不見？

專案存在雲端，跟著 Google 帳號走。但**雲端專案仍有數量與檔案大小上限（依官方公告為準）**，重要作品建議定期用「專案 → 匯出 .aia」備份到電腦。

## 第 1 集課後練習

影片最後出的是這個作業：

- 📖 把 MIT AI2 Companion 裝到手機，掃 QR Code 連線
- 📖 拉一個標籤與按鈕，做出「按下去文字會變」的小程式

做完這兩件事，你就準備好進入第 2 集，開始設計真正的 App 介面與積木動作了。

## 影片時間軸

| 時間 | 段落 | 影片連結 |
|:---|:---|:---|
| 01:00 | 官網與教學資源 | [`01:00`](https://youtu.be/DsPB7y3FvuU?t=60) |
| 02:30 | 四種測試方式 | [`02:30`](https://youtu.be/DsPB7y3FvuU?t=150) |
| 04:30 | 新增專案 | [`04:30`](https://youtu.be/DsPB7y3FvuU?t=270) |
| 05:30 | AI Companion 連線 | [`05:30`](https://youtu.be/DsPB7y3FvuU?t=330) |
| 06:35 | Hello World 積木 | [`06:35`](https://youtu.be/DsPB7y3FvuU?t=395) |

## 系列文章導覽

這是「App Inventor 超入門」8 集系列的第 1 集，建議照順序看：

1. **環境設定**（本篇）
2. [開發環境與梗圖產生器](/2026/12/app-inventor-meme-generator.html)
3. [變數與算術運算：BMI 計算器＋打地鼠](/2026/12/app-inventor-variables-bmi.html)
4. [條件判斷：猜數字＋剪刀石頭布](/2026/12/app-inventor-if-else.html)
5. [迴圈：2 的 n 次方、5 階層、等差數列](/2026/12/app-inventor-loop.html)
6. [清單：發票對獎＋今天要吃什麼](/2026/12/app-inventor-list-invoice.html)
7. [RGB 與顏色積木：手機版小畫家](/2026/12/app-inventor-rgb-painter.html)
8. [AI 影像辨識：Look 擴充套件與自訂模型](/2026/12/app-inventor-ai-image-classification.html)

影片原始連結：[App Inventor 超入門教學影片：環境設定](https://www.youtube.com/watch?v=DsPB7y3FvuU)

宅爸的 App Inventor 教學網站（範例、作業列表都在這）：<https://sites.google.com/view/vanix-ai2-basic/>
