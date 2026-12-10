---
author: 宅爸
date: 2026-12-23 09:00:00 +0800
layout: post
permalink: /2026/12/app-inventor-ai-image-classification.html
title: App Inventor AI 影像辨識教學｜Look 擴充套件與自訂模型（口罩辨識）
description: "App Inventor 也能做 AI！這篇用兩個範例帶你入門：第一個用 Look 擴充套件做即時影像辨識，把鏡頭看到的物品辨識出來、翻成中文、再用語音念出來；第二個用 MIT 的 Personal Image Classifier 訓練「有戴口罩／沒戴口罩」的自訂模型，匯出 model.mdl 後在 App 裡判斷機率，機率超過 0.8 就用 WebViewer 執行 JavaScript 截圖，把 base64 圖片還原到畫布上儲存分享。文中整理擴充套件安裝、字典取值、base64 拆字與常見錯誤，適合已經會基本積木、想跨進 AI 應用的師生。"
categories: [資訊教學, App Inventor]
tags: [App Inventor, MIT App Inventor, 積木程式, AI, 影像辨識, 機器學習, 程式教學]
image:
  path: /assets/images/cover/app-inventor-ai-image-classification.png
  alt: App Inventor AI 影像辨識教學封面，用鏡頭與神經網路示意 Look 擴充與自訂模型
---

**App Inventor 做 AI 影像辨識有兩條路：一是裝現成的 Look 擴充套件，直接辨識鏡頭裡的物品；二是用 Personal Image Classifier 訓練自己的模型，辨識你要的特定目標（例如有沒有戴口罩）。** 這篇兩個都會做一遍。

先說結論：**你不需要會訓練神經網路，也不需要懂 Python。** MIT 把模型訓練做成網頁，App Inventor 只負責「把鏡頭畫面送進去、把結果拿出來」。這次來練習如何訓練模型、串接模型，以及呈現辨識後的結果。

影片如下，可跟著影片或文章一起動手做喔

{% include embed/youtube.html id='RoQRxhqMAIw' %}

## 什麼是擴充套件（Extension）？

App Inventor 的本體只有基本積木，但社群與 MIT 寫了很多「擴充套件」，匯入後就多一組積木可以用。Look 就是其中一個影像辨識擴充。

匯入方式：

1. 到「元件面板」最下方點「擴充套件」→「匯入擴充套件」
2. 選擇 `.aix` 檔（或貼上擴充套件網址）
3. 匯入後左側會多出一個分類，把 `Look1` 拖進畫面

![App Inventor 把 WebViewer 與 Look1 放進畫面，右側可設定 WebViewer 屬性](/assets/images/blog/app-inventor-ep8/app-inventor-import-extension.jpg)
_匯入擴充後，左側會多一個分類，把 Look1 拖進畫面即可。_

> **資安提醒**：擴充套件等於別人寫的程式碼，會跑在你的 App 裡。只安裝來源可信的擴充（MIT 官方、知名社群），不要隨便匯入網路來路不明的 `.aix`。
{: .prompt-warning }

## 範例一：Look 即時影像辨識

### 介面

- 一個 `WebViewer`（讓 Look 把鏡頭畫面顯示在裡面）
- 一個 `Look1` 擴充元件
- 兩個按鈕：辨識、切換鏡頭
- 兩個標籤：辨識結果、語音輸出

![App Inventor Look 影像辨識介面：WebViewer 顯示鏡頭、辨識與切換鏡頭按鈕、結果標籤](/assets/images/blog/app-inventor-ep8/app-inventor-look-ui.jpg)
_WebViewer 要設成填滿畫面，不然鏡頭畫面會很小。_

### 核心積木

1. `當 按鈕1 被點選` → `呼叫 Look1.ClassifyVideoData`
2. `當 Look1.GotClassification`（辨識完成事件）
3. 回傳結果是一個**清單**，第 1 項就是最可能的標籤
4. `設定 標籤1.文字 為 選擇清單 回傳結果 第 1 項`

![App Inventor Look 影像辨識積木：呼叫辨識、接收結果、取清單第 1 項](/assets/images/blog/app-inventor-ep8/app-inventor-look-blocks.jpg)
_按下辨識才送出一張畫面，不是持續連續辨識；這樣比較省電也比較穩。_

![Look 影像辨識實測：鏡頭對著鍵盤，辨識結果顯示 keyboard](/assets/images/blog/app-inventor-ep8/app-inventor-look-demo.gif)
_辨識結果第一筆就是可能性最高的標籤，後面才是機率（[影片 07:47](https://youtu.be/RoQRxhqMAIw?t=467)）。_

### 加上翻譯與語音

Look 回傳的是英文標籤（例如 `keyboard`）。要變成中文語音，就再接兩個元件：

- `翻譯器1`：把英文翻成中文（`翻譯語言` 設 `zh`）
- `文字語音轉換器1`：把文字念出來（語言設 `en`，因為宅爸示範的是英文發音）

![App Inventor 翻譯與語音積木：把辨識結果翻成中文，再用語音念出來](/assets/images/blog/app-inventor-ep8/app-inventor-translate-tts-blocks.jpg)
_翻譯完成後才觸發語音，順序不能顛倒。_

影片裡宅爸拿鍵盤測試，結果念出「J個是鍵盤」——**因為翻譯器把 `keyboard` 翻成「鍵盤」，但語音元件用英文發音去念中文，就變成一種很好笑的口音。** 要念得正確，翻譯與語音的語言設定要一致。

> **小技巧**：`GotClassification` 只會在你呼叫辨識後觸發一次。想做「連續掃描」，要在事件裡再呼叫一次辨識，或用計時器每隔一秒送一張。
{: .prompt-tip }

## 範例二：訓練自己的口罩辨識模型

### 為什麼需要自訂模型？

Look 認得「鍵盤、杯子、人」這些通用類別，但它不知道「這個人有沒有戴口罩」。**自訂模型就是讓電腦學會你指定的分類。**

### 步驟 1：到 Personal Image Classifier 網站

網址是 `classifier.appinventor.mit.edu`，用 Google 帳號登入。先新增兩個分類：`with mask` 與 `without mask`，然後各自用視訊鏡頭拍 30～50 張照片。

![Personal Image Classifier 培訓頁面：新增分類、擷取影像、訓練模型](/assets/images/blog/app-inventor-ep8/app-inventor-model-training-page.jpg)
_重點是「多角度、多光線」，同一張臉拍 50 次效果不會比較好。_

### 步驟 2：訓練與測試

按下「Train」，等它跑完，切到 Test 頁面試拍。**如果測試就不準，代表照片數量或角度不夠，回去補拍比調程式快。**

![Personal Image Classifier 測試頁面：拍一張照，顯示 with mask 與 without mask 的分類結果](/assets/images/blog/app-inventor-ep8/app-inventor-model-testing-page.jpg)
_測試頁的分類按鈕就是模型預測的類別，可以拿來驗證。_

### 步驟 3：匯出 model.mdl

訓練完成後按「Export Model」，會下載一個 `model.mdl`。回到 App Inventor：

1. 匯入 `PersonalImageClassifier` 擴充
2. 把 `model.mdl` 上傳到專案的「媒體」
3. 在元件的 `ModelFile` 屬性選這個檔

### 步驟 4：讀取辨識結果

`GotClassification` 回傳的是一個**字典**，鍵是類別名稱、值是機率：

```
{"with mask": 0.12, "without mask": 0.88}
```

所以寫法是用「取得字典中對應鍵的值」：

1. `設定 沒戴口罩 為 取得字典 回傳結果 中對應鍵 "without mask" 的值`
2. `如果 沒戴口罩 ≥ 0.8` → 執行下一步（拍照存證）

**為什麼要設 0.8？** 因為模型永遠會給你一個機率，即使畫面是空白也會猜。設一個門檻，可以避免「什麼都判斷成沒戴口罩」。

> **鍵名要一模一樣**：字典的鍵是 `without mask`，你寫 `Without Mask` 或 `without_mask` 都會取不到值，回傳 `not found`。**大小寫與空格都要對。**
{: .prompt-danger }

### 步驟 5：用 WebViewer 執行 JavaScript 截圖

因為我想要做出類似微笑相機的感覺，辨識出沒帶口罩的人臉後，就馬上拍照。但因為App Inventor 沒有「把 WebViewer 畫面存成圖片」的積木，所以上網找到用 JavaScript 把 WebViewer 存成圖片的功能：

```
呼叫 WebViewer1.執行JavaScript
  JavaScript: （網路找到的截圖程式碼，會把畫面轉成 base64）
```

那段 JavaScript 會把 WebViewer 畫面轉成 base64 字串，再透過 `WebViewer1.網頁瀏覽器字串變化` 事件回傳。

![App Inventor 用 WebViewer 執行 JavaScript 截圖，並接收 base64 字串](/assets/images/blog/app-inventor-ep8/app-inventor-js-capture-blocks.jpg)
_`執行JavaScript` 是送指令進去，`網頁瀏覽器字串變化` 是把它傳出來。_

### 步驟 6：把 base64 還原成圖片

回傳的字串長這樣：

```
data:image/png;base64,iVBORw0KGgoAAAANSUhEUg...
```

前面 `data:image/png;base64,` 是格式說明，後面才是真正的圖片資料。所以要：

1. 用「分解文字」以 `,` 為分隔符
2. 取第 2 段（索引 2）
3. 設定畫布的「背景圖片」為這段文字（新版積木顯示為「Base64 編碼的背景圖片」）

![App Inventor 用分解文字取出 base64 第 2 段，設成畫布背景圖](/assets/images/blog/app-inventor-ep8/app-inventor-base64-canvas-blocks.jpg)
_逗號前是格式、逗號後是資料；取錯段會變成空白畫布。_

最後就能 `畫布.儲存` → `分享`，把辨識結果存成圖片傳到 IG 限動。

## 兩個範例怎麼選？

| 需求 | 用 Look | 用自訂模型 |
|:---|:---|:---|
| 辨識日常物品 | ✅ 直接可用 | 不適合 |
| 辨識特定目標（口罩、手勢、自家產品） | ❌ 不認得 | ✅ 要自己訓練 |
| 需要知道「機率」 | 回傳標籤清單 | 回傳字典含機率 |
| 準備時間 | 5 分鐘 | 拍照＋訓練約 30 分鐘 |
| 準確度 | 通用場景不錯 | 看你拍的訓練資料 |

## 常見錯誤

| 症狀 | 原因 | 解法 |
|:---|:---|:---|
| 匯入擴充後找不到積木 | 沒把元件拖進畫面 | 先從左側拖 `Look1` 進去 |
| 辨識結果是空的 | 沒呼叫 `ClassifyVideoData` | 按鈕事件要先呼叫辨識 |
| 字典取值永遠 not found | 鍵名大小寫或空格不符 | 直接用測試頁顯示的名稱複製 |
| 畫布一片空白 | base64 取錯段 | 用分解文字取逗號後第 2 段 |
| 模型預測都很低 | 訓練照片太少或太像 | 補拍不同角度與光線 |

## 常見問題（FAQ）

### Q1：App Inventor 做 AI 需要很好的電腦嗎？

不用。**訓練在 MIT 的伺服器上跑**，你的電腦只負責操作網頁；App 執行時也只做推論，一般手機都跑得動。

### Q2：模型可以商用嗎？

技術上可以，但訓練資料的授權要自己確認。**用人臉或他人照片訓練模型，務必取得同意**，這是最基本的倫理與法律界線。

### Q3：為什麼不用 Look 直接辨識口罩？

因為 Look 的類別是固定的通用標籤，沒有「戴口罩」這種類別。**要辨識特定目標，就得自己訓練。**

### Q4：base64 為什麼要切掉前面的格式？

`data:image/png;base64,` 是 Data URI 的格式前綴，App Inventor 的畫布只吃後面的純資料。**用「分解文字」以逗號分開、取第 2 段，是處理 Data URI 的通用做法。**

### Q5：可以即時連續辨識嗎？

可以，但要注意效能。每秒送一張已經很吃資源，建議用計時器控制頻率，並在辨識期間暫停送新畫面。

## 第 8 集課後練習（影片第 7 堂）

- 📖 用 Look 做一個「翻譯眼」：辨識物品、翻成中文、念出來
- 📖 訓練一個自己的影像分類模型（口罩、手勢、水果都可以）
- 📖 進階：把辨識結果自動截圖，加上時間戳記後分享

## 影片時間軸

| 時間 | 段落 | 影片連結 |
|:---|:---|:---|
| 00:50 | 尋找 Look 擴充 | [`00:50`](https://youtu.be/RoQRxhqMAIw?t=50) |
| 02:00 | 匯入擴充 | [`02:00`](https://youtu.be/RoQRxhqMAIw?t=120) |
| 04:50 | Look 介面 | [`04:50`](https://youtu.be/RoQRxhqMAIw?t=290) |
| 07:30 | 辨識積木 | [`07:30`](https://youtu.be/RoQRxhqMAIw?t=450) |
| 11:00 | 翻譯與語音 | [`11:00`](https://youtu.be/RoQRxhqMAIw?t=660) |
| 13:10 | 訓練模型 | [`13:10`](https://youtu.be/RoQRxhqMAIw?t=790) |
| 14:50 | 測試模型 | [`14:50`](https://youtu.be/RoQRxhqMAIw?t=890) |
| 23:10 | JS 截圖 | [`23:10`](https://youtu.be/RoQRxhqMAIw?t=1390) |
| 27:20 | base64 畫布 | [`27:20`](https://youtu.be/RoQRxhqMAIw?t=1640) |

## 系列文章導覽

1. [App Inventor 環境設定](/2026/12/app-inventor-setup.html)
2. [開發環境與梗圖產生器](/2026/12/app-inventor-meme-generator.html)
3. [變數與算術運算：BMI 計算器＋打地鼠](/2026/12/app-inventor-variables-bmi.html)
4. [條件判斷：猜數字＋剪刀石頭布](/2026/12/app-inventor-if-else.html)
5. [迴圈：2 的 n 次方、5 階層、等差數列](/2026/12/app-inventor-loop.html)
6. [清單：發票對獎＋今天要吃什麼](/2026/12/app-inventor-list-invoice.html)
7. [RGB 與顏色積木：手機版小畫家](/2026/12/app-inventor-rgb-painter.html)
8. **AI 影像辨識：Look 擴充套件與自訂模型**（本篇）

影片原始連結：[App Inventor 超入門教學影片：AI 影像辨識](https://www.youtube.com/watch?v=RoQRxhqMAIw)
