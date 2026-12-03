---
author: 宅爸
date: 2026-12-03 09:00:00 +0800
layout: post
permalink: /2026/12/prefix-sum-sliding-window.html
title: APCS中級課程：Python 前綴和與滑動窗格教學｜什麼時候該用？怎麼用？
description: "前綴和（prefix sum）、後綴和（suffix sum）與滑動窗格（sliding window，也稱滑動視窗）是 APCS 中級最常考的連續區間技巧。本文先教你怎麼從題目關鍵字判斷該用哪一招：要查很多次區間和就用前綴和或後綴和，只有一個視窗在陣列上滑動、要找固定長度或最長最短區間就用滑動窗格。內容包含前綴和與後綴和的公式推導、固定與可變長度窗格模板、五個完整例題（區間和查詢、和為 k 的子陣列、長度 k 最大和、和 ≥ target 最短子陣列、最長不重複子字串），以及常見錯誤與 FAQ，適合學完迴圈與陣列、準備挑戰 APCS 中級的同學。"
categories: [資訊教學, 程式教學]
tags: [Python, APCS, 程式教學, 前綴和, 後綴和, 滑動窗格, 滑動視窗, 演算法]
image:
  path: /assets/images/cover/prefix-sum-sliding-window.png
  alt: Python 前綴和與滑動窗格教學封面，用陣列與滑動框示意連續區間的計算
---

💡 本篇教學重點

這篇要學習兩個程式技巧，某些狀況下可以用到：**前綴和、滑動窗格？** 什麼樣的狀況會用到這兩個技巧，先看哪些狀況會用到，再學習這兩種技巧。文中五個例題都可以直接貼進 Python 跑，再去基礎題庫練習。

[APCS教學文章列表](https://vanix.github.io/categories/%E7%A8%8B%E5%BC%8F%E6%95%99%E5%AD%B8/)

[APCS實作線上課程](https://www.youtube.com/playlist?list=PLN9g1rvyo05p70K3HU-hWhEkoNs26WhD0)

## 快速答案：什麼時候該用前綴和？什麼時候該用滑動窗格？

> **快速答案：** 只要題目出現「**連續**」、「**子陣列**」、「**區間**」這幾個字，就先想到這兩個技巧。**同一個陣列要查很多次、而且區間位置不固定** → 用**前綴和（或後綴和）**，預處理 O(n) 後每次查詢 O(1)；**只有一個視窗沿著陣列往右滑、要找「長度為 k」或「最長／最短的連續區間」** → 用**滑動窗格**，一次掃描 O(n)。

用一句話區分：

- **前綴和／後綴和 = 先把答案「存起來」**，之後任何區間和都能用減法秒殺。
- **滑動窗格 = 只維護「目前這一段」**，進來一個、出去一個，邊走邊更新答案。

## 先判斷：你的題目需要哪一招？

### 從題目關鍵字判斷

| 題目出現的線索 | 通常用 | 典型題目 |
| --- | --- | --- |
| 「查 q 次區間和」、`l r` 查詢 | 前綴和 | 區間和查詢、範圍總和 |
| 「連續子陣列的和小於 k 有幾個」 | 前綴和 + 雜湊表 | 和為 k 的子陣列 |
| 「從 i 加到陣列尾端」、右端固定的區間查詢 | 後綴和 | 後綴和、由右往左 DP |
| 「長度為 k 的連續區間」 | 固定長度滑動窗格 | 長度 k 的最大平均值 |
| 「最長／最短的連續區間，使得…」 | 可變長度滑動窗格 | 和 ≥ target 的最短子陣列 |
| 「不超過」「至少」「最多包含 k 種」 | 可變長度滑動窗格 | 最多 k 種水果、無重複字元 |
| 陣列元素會**一直被修改** | 都不是 | 需要 BIT 或線段樹 |

### 決策流程圖

```text
題目要處理的是「連續的一段」嗎？
│
├─ 不是（可以跳著選、要排序、要選子集合）
│     → 這兩招都不適合，往 DP、排序、雜湊表想
│
└─ 是（連續子陣列 / 子字串 / 區間）
      │
      ├─ 要查「很多次」任意區間？
      │     → 前綴和或後綴和（預處理一次，查詢 O(1)）
      │
      ├─ 只有「固定長度 k」，一路往右滑？
      │     → 固定長度滑動窗格（或前綴和，兩者都行）
      │
      └─ 要找「最長 / 最短 / 符合條件的區間」？
            → 可變長度滑動窗格（前提：條件具單調性）
```

### 先搞清楚：子陣列 ≠ 子序列

這是最容易誤判的地方，兩個中文只差一個字，但難度天差地遠：假設有一陣列[1,2,5,3,4,9]，要找出連續遞增子陣列，以及子序列

| 名詞 | 英文 | 意思 | 能不能用本文技巧 |
| --- | --- | --- | --- |
| 子陣列（連續子陣列） | subarray | 索引必須連在一起，例如 `[1,2,5]` | ✅ 可以 |
| 子序列 | subsequence | 可以跳著選，順序不變，例如 `[1,2,5,9]` | ❌ 通常要 DP |

題目寫「連續」或「子陣列」，才是我們的主場；寫「子序列」或「不一定連續」，請換招。

## 前綴和（Prefix Sum）是什麼？

### 定義：把「前 i 項的總和」記下來

**前綴和就是「從第 0 項加到第 i−1 項的總和」。** 我們通常開一個長度為 `n + 1` 的陣列 `prefix`，並讓 `prefix[0] = 0`（前 0 項的和當然是 0）。

```text
索引     0    1    2    3    4    5    6    7
a        3    1    4    1    5    9    2    6
prefix   0    3    4    8    9   14   23   25   31
         ↑
      prefix[0] = 0（方便計算，不用特判）
```

- `prefix[1] = a[0] = 3`
- `prefix[2] = a[0] + a[1] = 4`
- `prefix[3] = a[0] + a[1] + a[2] = 8`
- `prefix[8] = 全部 8 項的總和 = 31`
- 一般式：`prefix[i] = a[0] + a[1] + ... + a[i-1]`

### 為什麼能 O(1) 算出任意區間和？

想求 `a[l]` 到 `a[r]`（含頭含尾）的總和，只要拿「前 r+1 項」扣掉「前 l 項」：

```text
區間和 [l, r] = prefix[r + 1] - prefix[l]
```

以 `l = 1, r = 3` 為例：

```text
prefix[4] = 3 + 1 + 4 + 1 = 9   （前 4 項）
prefix[1] = 3                    （前 1 項）
9 - 3 = 6                        （a[1] + a[2] + a[3] = 1 + 4 + 1 ✅）
```

**這一步就是前綴和的全部價值：把「加很多次」變成「減一次」。**

<figure style="margin: 1.5rem 0; text-align: center;">
  <video autoplay loop muted playsinline controls width="100%" style="max-width: 960px; border-radius: 12px;">
    <source src="/assets/images/blog/prefix-sum-sliding-window/01-prefix-sum.mp4" type="video/mp4">
    你的瀏覽器不支援影片播放。
  </video>
  <figcaption style="font-size: 0.9rem; margin-top: 0.5rem;">動畫：依序建立前綴和陣列，再用 prefix[4] − prefix[1] = 9 − 3 = 6 查出 a[1] 到 a[3] 的區間和。</figcaption>
</figure>

### 寫法 A：迴圈建立（通用寫法）

```python
a = [3, 1, 4, 1, 5, 9, 2, 6]
n = len(a)

prefix = [0] * (n + 1)          # 長度 n+1，prefix[0] = 0
for i in range(n):
    prefix[i + 1] = prefix[i] + a[i]

print(prefix)                   # [0, 3, 4, 8, 9, 14, 23, 25, 31]

def range_sum(l, r):            # 0-based，含頭含尾
    return prefix[r + 1] - prefix[l]

print(range_sum(1, 3))          # 6
print(range_sum(0, 0))          # 3
print(range_sum(0, n - 1))      # 31（全部總和）
```

### 寫法 B：`itertools.accumulate`（Python 捷徑）

```python
from itertools import accumulate

a = [3, 1, 4, 1, 5, 9, 2, 6]
prefix = [0] + list(accumulate(a))
print(prefix)   # [0, 3, 4, 8, 9, 14, 23, 25, 31]
```

`accumulate` 預設做累加，效果跟上面的迴圈一樣，只是少寫幾行。考試時用哪一種都可以，但**要知道它為什麼是對的**。

### 例題 1：區間和查詢（前綴和的標準題）

> 給一個長度 n 的陣列，接下來有 q 次查詢，每次給 `l r`（1-based，含頭含尾），請輸出 `a[l]` 到 `a[r]` 的總和。

輸入範例：

```text
5 3
3 1 4 1 5
1 3
2 5
1 1
```

輸出：

```text
8
11
3
```

完整程式：

```python
import sys

def main():
    data = list(map(int, sys.stdin.read().split()))
    n, q = data[0], data[1]
    a = data[2:2 + n]

    prefix = [0] * (n + 1)
    for i in range(n):
        prefix[i + 1] = prefix[i] + a[i]

    out = []
    idx = 2 + n
    for _ in range(q):
        l, r = data[idx], data[idx + 1]     # 題目是 1-based
        idx += 2
        out.append(str(prefix[r] - prefix[l - 1]))

    sys.stdout.write("\n".join(out))

main()
```

**為什麼是 `prefix[r] - prefix[l - 1]`？** 因為題目的 `l` 從 1 開始，而 `prefix[i]` 代表「前 i 項」，所以 `a[l]` 到 `a[r]` 就是「前 r 項」扣掉「前 l−1 項」。**1-based 題目用這個公式，0-based 用 `prefix[r+1] - prefix[l]`，兩種只差在有沒有 +1，但寫錯就全錯。**

### 例題 2：和為 k 的子陣列有幾個？（前綴和 + 雜湊表）

> 給一個整數陣列（可能有負數），問有幾個連續子陣列的和剛好等於 k。

這題用前綴和的思路：子陣列 `[l, r]` 的和 = `prefix[r+1] - prefix[l]`。要它等於 k，就等於問「**前面出現過幾次 `prefix[r+1] - k`**」。

```python
def subarray_sum_count(a, k):
    count = 0
    prefix = 0
    seen = {0: 1}          # 前綴和 0 出現過 1 次（空區間）

    for x in a:
        prefix += x
        count += seen.get(prefix - k, 0)   # 有幾個起點可以湊出 k
        seen[prefix] = seen.get(prefix, 0) + 1

    return count

print(subarray_sum_count([1, 1, 1], 2))        # 2
print(subarray_sum_count([1, -1, 0], 0))       # 3
```

**這題很關鍵**：它告訴你前綴和不是只能查「區間和」，還能搭配雜湊表變成「數區間個數」。而且**有負數也完全沒問題**，因為前綴和只做加減，不看單調性。

### 後綴和：從陣列尾端加回來

前綴和是「從左邊開始加」，後綴和則是它的鏡像：**從右邊開始加**。定義 `suffix[i]` 為「從 `a[i]` 一路加到陣列最後一項」的總和，並多留一個 `suffix[n] = 0` 當邊界。

建立公式：

```text
suffix[n] = 0
suffix[i] = a[i] + suffix[i + 1]      # 從右往左建表
```

以 `a = [3, 1, 4, 1, 5, 9, 2, 6]` 為例：

```text
索引      0    1    2    3    4    5    6    7    8
a         3    1    4    1    5    9    2    6
suffix   31   28   27   23   22   17    8    6    0
```

`suffix[8] = 0` 是空後綴；`suffix[7] = 6`、`suffix[6] = 2 + 6 = 8`，一路往左加到 `suffix[0] = 31`（全部總和）。

查詢區間 `[l, r]`（含頭含尾）：

```text
區間和 [l, r] = suffix[l] - suffix[r + 1]
```

以 `l = 1, r = 3` 為例：`suffix[1] - suffix[4] = 28 - 22 = 6`，正好是 `a[1] + a[2] + a[3] = 1 + 4 + 1`。

```python
a = [3, 1, 4, 1, 5, 9, 2, 6]
n = len(a)

suffix = [0] * (n + 1)          # 長度 n+1，suffix[n] = 0
for i in range(n - 1, -1, -1):
    suffix[i] = suffix[i + 1] + a[i]

print(suffix)                   # [31, 28, 27, 23, 22, 17, 8, 6, 0]

def range_sum(l, r):            # 0-based，含頭含尾
    return suffix[l] - suffix[r + 1]

print(range_sum(1, 3))          # 6
print(range_sum(0, n - 1))      # 31（全部總和）
```

**什麼時候用後綴和？** 當題目反覆查「從 `i` 到陣列尾端」的區間和、查詢右端固定在 `n - 1`，或你要從右往左做 DP 時，用後綴和會比前綴和順。兩者都是 O(n) 預處理、O(1) 查詢，也都能處理負數；差別只在「你習慣從哪一頭累加」。

<figure style="margin: 1.5rem 0; text-align: center;">
  <video autoplay loop muted playsinline controls width="100%" style="max-width: 960px; border-radius: 12px;">
    <source src="/assets/images/blog/prefix-sum-sliding-window/02-suffix-sum.mp4" type="video/mp4">
    你的瀏覽器不支援影片播放。
  </video>
  <figcaption style="font-size: 0.9rem; margin-top: 0.5rem;">動畫：從右往左建立後綴和，再用 suffix[1] − suffix[4] = 28 − 22 = 6 查出 a[1] 到 a[3] 的區間和。</figcaption>
</figure>

### 前綴和／後綴和的限制

| 限制 | 說明 | 替代方案 |
| --- | --- | --- |
| 資料不能改 | 陣列一更新，後面的前綴和（或前面的後綴和）全部要重算 | BIT（樹狀陣列）、線段樹 |
| 需要 O(n) 額外空間 | 前綴和、後綴和都各需一份 | 取捨 |
| 只適合「可加減」的運算 | 和、XOR 可以；最大值不行 | 稀疏表（Sparse Table） |

## 滑動窗格（Sliding Window）是什麼？

「滑動窗格」也常寫成「滑動視窗」，英文都是 sliding window。它的概念是：**在陣列上放一個框，框只會往右移動，永遠不回頭。**

```text
a = [3, 1, 4, 1, 5, 9, 2, 6]   k = 3

第一次  [3, 1, 4] 1  5  9  2  6
第二次   3 [1, 4, 1] 5  9  2  6
第三次   3  1 [4, 1, 5] 9  2  6
第四次   3  1  4 [1, 5, 9] 2  6
...
```

每次往右一格，就是「**右邊進來一個、左邊出去一個**」。因為每個元素最多被放進框裡一次、移出框外一次，所以整體是 **O(n)**。

### 固定長度窗格：長度永遠是 k

#### 例題 3：長度為 k 的子陣列最大和

> 給一個陣列和整數 k，求所有長度為 k 的連續子陣列中，總和最大的那一個。

輸入：`8 3` / `3 1 4 1 5 9 2 6`，答案是 `17`（`9 + 2 + 6`）。

```python
def max_sum_fixed(a, k):
    window = sum(a[:k])        # 第一個視窗
    best = window

    for i in range(k, len(a)):
        window += a[i] - a[i - k]   # 右邊進、左邊出
        best = max(best, window)

    return best

print(max_sum_fixed([3, 1, 4, 1, 5, 9, 2, 6], 3))   # 17
```

**關鍵就在 `window += a[i] - a[i - k]` 這一行**：不用重新加 k 個數字，只要「加新的、扣舊的」，每次 O(1)。

<figure style="margin: 1.5rem 0; text-align: center;">
  <video autoplay loop muted playsinline controls width="100%" style="max-width: 960px; border-radius: 12px;">
    <source src="/assets/images/blog/prefix-sum-sliding-window/03-fixed-window.mp4" type="video/mp4">
    你的瀏覽器不支援影片播放。
  </video>
  <figcaption style="font-size: 0.9rem; margin-top: 0.5rem;">動畫：k = 3 的窗格往右滑，每次「加新的、扣舊的」，窗格和依序是 8、6、10、15、16、17，最大值為 17。</figcaption>
</figure>

#### 同一個問題，用前綴和也能解

```python
def max_sum_fixed_prefix(a, k):
    n = len(a)
    prefix = [0] * (n + 1)
    for i in range(n):
        prefix[i + 1] = prefix[i] + a[i]

    best = 0
    for i in range(n - k + 1):
        best = max(best, prefix[i + k] - prefix[i])
    return best

print(max_sum_fixed_prefix([3, 1, 4, 1, 5, 9, 2, 6], 3))   # 17
```

固定長度時兩招都可以，**窗格版少一個陣列、常數更小；前綴和版則是可以順便回答其他區間查詢**。考試選你順手的就好。

### 可變長度窗格：框的大小會變

可變窗格多了一個 `left`，當窗格「不符合條件」時，就從左邊把元素踢出去，直到符合為止。

#### 通用模板

> 以下是**模板**，`...` 和中文條件代表你要自己補的部分，不是可以直接執行的程式。

```python
left = 0
state = ...                  # 窗格的狀態，例如總和、計數表
best = ...

for right in range(n):
    # 1. 把 a[right] 加進窗格
    state.add(a[right])

    # 2. 當窗格不符合條件，左邊持續移出
    while 不符合條件:
        state.remove(a[left])
        left += 1

    # 3. 此時窗格合法，更新答案
    best = max(best, right - left + 1)
```

**`while` 不能寫成 `if`**，因為有時候要連縮好幾格才會重新符合條件。

#### 例題 4：和 ≥ target 的最短子陣列（元素皆為正數）

> 給正整數陣列與 target，找出「總和 ≥ target」的最短連續子陣列長度；不存在則回傳 0。

輸入：`target = 7`、`a = [2, 3, 1, 2, 4, 3]`，答案是 `2`（`4 + 3`）。

```python
def min_subarray_len(target, a):
    left = 0
    total = 0
    best = float("inf")

    for right in range(len(a)):
        total += a[right]              # 右邊進

        while total >= target:         # 符合條件就不斷嘗試縮小
            best = min(best, right - left + 1)
            total -= a[left]           # 左邊出
            left += 1

    return 0 if best == float("inf") else best

print(min_subarray_len(7, [2, 3, 1, 2, 4, 3]))   # 2
print(min_subarray_len(100, [1, 2, 3]))          # 0
```

追蹤一下 `right = 4`（值為 4）的時候：

| 動作 | total | 窗格 | best |
| --- | --- | --- | --- |
| 加入 4 | 10 | `[3, 1, 2, 4]`（索引 1~4） | 4 |
| 縮小：移出 3 | 7 | `[1, 2, 4]`（索引 2~4） | 3 |
| 縮小：移出 1 | 6 | `[2, 4]`（索引 3~4） | 3 |

到 `right = 5` 加入 3 之後，會再縮到 `[4, 3]`，長度 2，就是答案。

**為什麼只能用在正數？** 因為「視窗和 ≥ target」時，把左邊元素移掉只會讓和變小。如果陣列有負數，移掉一個負數反而會讓和變大，`while` 的縮小邏輯就不成立，答案可能被跳過。

<figure style="margin: 1.5rem 0; text-align: center;">
  <video autoplay loop muted playsinline controls width="100%" style="max-width: 960px; border-radius: 12px;">
    <source src="/assets/images/blog/prefix-sum-sliding-window/04-variable-window.mp4" type="video/mp4">
    你的瀏覽器不支援影片播放。
  </video>
  <figcaption style="font-size: 0.9rem; margin-top: 0.5rem;">動畫：target = 7、a = [2, 3, 1, 2, 4, 3]。右端先擴張到總和 ≥ 7，再從左端縮小，best 由 4 → 3 → 2，最短長度是 2。</figcaption>
</figure>

#### 例題 5：最長不重複子字串

> 給一個字串，找出「不含重複字元」的最長連續子字串長度。

輸入 `"abcabcbb"`，答案是 `3`（`abc`）。

```python
def longest_unique(s):
    seen = {}          # 字元 -> 最後出現的索引
    left = 0
    best = 0

    for right, ch in enumerate(s):
        # 這個字元在窗格內出現過，left 跳到它後面一格
        if ch in seen and seen[ch] >= left:
            left = seen[ch] + 1

        seen[ch] = right
        best = max(best, right - left + 1)

    return best

print(longest_unique("abcabcbb"))   # 3
print(longest_unique("bbbbb"))      # 1
print(longest_unique("pwwkew"))     # 3
```

這題的窗格狀態不是「總和」，而是「**目前窗格內有哪些字元**」。這也是滑動窗格的精神：**與其每次重新檢查整個區間，不如只維護「進出」造成的變化。**

### 什麼時候「不能」用滑動窗格？

| 情況 | 為什麼不行 | 該用什麼 |
| --- | --- | --- |
| 有負數，又要找最短／最長區間 | 視窗縮小後不一定仍符合條件，失去單調性 | 前綴和 + 二分搜尋、單調隊列 |
| 元素可以跳著選（子序列） | 窗格只能處理連續區間 | DP |
| 條件跟「順序」無關，例如任選兩數 | 不是區間問題 | 排序、雜湊表 |

## 前綴和 vs 滑動窗格：到底該選哪個？

| 比較項目 | 前綴和 | 滑動窗格 |
| --- | --- | --- |
| 核心概念 | 預存「前 i 項」，用減法求區間 | 維護「目前這段」，進一個出一個 |
| 預處理 | O(n) | 不需要 |
| 每次查詢 | O(1) | 攤銷 O(1)（整體 O(n)） |
| 適合 | 多次、任意位置的區間查詢 | 一次掃描、找符合條件的區間 |
| 資料有負數 | ✅ 可以 | ⚠️ 固定長度可以；可變長度通常不行 |
| 資料會被修改 | ❌ 不適合 | ❌ 不適合 |
| 空間 | O(n)（後綴和同理） | O(1)（狀態可能需 O(k)） |

### 四個實際判斷例子

| 題目 | 該用 | 理由 |
| --- | --- | --- |
| 「給 q 次查詢，每次問 `a[l]` 到 `a[r]` 的和」 | 前綴和 | 查詢很多次、位置不固定 |
| 「長度為 k 的視窗最大和」 | 兩者皆可 | 固定長度，窗格更省空間 |
| 「和 ≥ target 的最短子陣列（正數）」 | 滑動窗格 | 需要「最短」，且具單調性 |
| 「和為 k 的子陣列有幾個（含負數）」 | 前綴和 + 雜湊 | 有負數，窗格會失效 |

## 常見錯誤與除錯

### 錯誤 1：前綴和的索引差一

```python
# 0-based 陣列，想查 a[1] ~ a[3]
print(prefix[3] - prefix[1])   # ❌ 少算一項（只算到 a[2]）
print(prefix[4] - prefix[1])   # ✅ 9 - 3 = 6
```

記法：**右端要 +1，左端不用**。`prefix[r + 1] - prefix[l]`。

### 錯誤 2：1-based 題目套 0-based 公式

題目的 `l`、`r` 從 1 開始時，公式是 `prefix[r] - prefix[l - 1]`。**先確認題目是 0-based 還是 1-based，再選公式**，這是最常見的 WA 原因。

### 錯誤 3：後綴和的右端忘了 +1

```python
# 0-based 陣列，想查 a[1] ~ a[3]
print(suffix[1] - suffix[3])   # ❌ 只扣到 suffix[3]，少算了 a[3]（答案 5）
print(suffix[1] - suffix[4])   # ✅ 28 - 22 = 6
```

記法：**左端不變，右端要 +1**。`suffix[l] - suffix[r + 1]`。

### 錯誤 4：滑動窗格忘記扣掉離開的元素

```python
for i in range(k, len(a)):
    window += a[i]          # ❌ 只進不出，變成一直累加
```

固定窗格一定要「進一個、出一個」：`window += a[i] - a[i - k]`。

### 錯誤 5：`while` 寫成 `if`

```python
if total >= target:        # ❌ 只縮一格，可能還是不符合
    ...
while total >= target:     # ✅ 縮到符合為止
    ...
```

### 錯誤 6：每次都用 `sum(a[left:right+1])`

```python
# ❌ 每次重算，整體 O(n²)
for right in range(n):
    total = sum(a[left:right + 1])
```

窗格的意義就是「**只更新變化量**」，重算就失去 O(n) 的優勢了。

### 錯誤 7：有負數還硬用可變窗格

陣列有負數時，「移掉左邊元素」不一定會讓總和變小，`while` 的縮小條件就失去單調性。這種題目請改用前綴和搭配其他資料結構。

## 常見問題（FAQ）

### Q1：前綴和跟滑動窗格最大的差別是什麼？

前綴和是**靜態的預處理**：先把所有「前 i 項和」算好，之後任何區間都能 O(1) 查。滑動窗格是**動態的掃描**：只維護目前這一段，隨著右端前進、左端調整。**要查很多次用前綴和，要一次掃完找答案用窗格。**

### Q2：前綴和可以處理負數嗎？

可以。前綴和只做加法與減法，不依賴大小單調性，所以負數、零都無所謂。這也是「和為 k 的子陣列」必須用前綴和而不是窗格的原因。

### Q3：滑動窗格為什麼是 O(n)，不是 O(n²)？

因為 `left` 和 `right` 都只會往右移動，**每個元素最多被加入窗格一次、移出窗格一次**，總操作次數是 2n，所以是 O(n)。即使裡面有 `while`，`left` 總共也只走 n 步。

### Q4：固定長度 k 的題目，用前綴和還是窗格？

都可以，複雜度同為 O(n)。窗格版不需要額外陣列（空間 O(1)），前綴和版則可以順便回答其他區間查詢。**考試時選你寫得順、不容易錯的那個。**

### Q5：陣列會一直被修改，還能用前綴和嗎？

不行。每次修改都要重建 O(n) 的前綴和，查詢多次反而更慢。這種「**單點修改 + 區間查詢**」的題目要用 BIT（樹狀陣列）或線段樹，兩者都能做到 O(log n)。

### Q6：什麼是差分陣列？跟前綴和有關係嗎？

有，差分是前綴和的**逆運算**。差分陣列 `d[i] = a[i] - a[i-1]`，對差分做前綴和就會還原成原陣列。它的用途是「**區間加值**」：對 `[l, r]` 全部加 x，只要 `d[l] += x`、`d[r+1] -= x`，最後再做一次前綴和，複雜度從 O(n) 降到 O(1)。

### Q7：後綴和跟前綴和差在哪？什麼時候該用後綴和？

兩者只是累加方向相反：前綴和從左往右存「前 i 項和」，後綴和從右往左存「從 i 到最後一項的和」。查詢 `[l, r]` 時，前綴和用 `prefix[r+1] - prefix[l]`，後綴和用 `suffix[l] - suffix[r+1]`。**當題目反覆問「從 i 到陣列尾端」的區間和，或你要由右往左做 DP 時，用後綴和寫起來更直覺。**

## 小結：什麼時候用哪一招

把這張判斷表記起來，比背程式碼有用：

1. **看到「連續區間」＋「查很多次」** → 前綴和或後綴和
2. **看到「固定長度 k」＋「一路往右」** → 固定長度滑動窗格
3. **看到「最長／最短」＋「符合條件」＋「正數」** → 可變長度滑動窗格
4. **看到「子序列」或「可以跳著選」** → 這兩招都不適用

前綴和是把「加法」變成「減法」；滑動窗格是把「重算」變成「更新」。**兩個技巧本質上都在避免重複計算**，這也是所有演算法優化的共同思路。

如果你對陣列索引還不夠熟，建議先看 [Python 串列（list）教學](https://vanix.github.io/2025/12/python-string-list-introduction.html) 把索引與切片練熟；迴圈還卡卡的話，先補 [Python 迴圈介紹](https://vanix.github.io/2025/12/python-loop-introduction.html)。

---

還沒有基礎的同學，可以到[文章分類](https://vanix.github.io/categories/%E7%A8%8B%E5%BC%8F%E6%95%99%E5%AD%B8/)觀看教學文章與教學影片。練習時建議自己造三組測資：**全正數**、**含 0**、**含負數**，分別確認你的前綴和與窗格邊界有沒有寫對。
