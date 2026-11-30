---
layout: apcs
title: 基本題庫
subtitle: 壽高 + ZJ + 其他 + LeetCode 共 138 題・可依類別、觀念與評測網站篩選
permalink: /apcs/problem-bank/
description: "APCS 基本題庫 138 題：壽高（壽山高中解題網）的輸入輸出與算術運算 23 題、條件判斷 21 題、迴圈 23 題，加上串列 3 題、字串與陣列處理 18 題（字串 3 題、二維陣列 5 題、前綴和 2 題、滑動視窗 8 題）、函數 3 題，以及搜尋、堆疊、遞迴、枚舉與組合等演算法 23 題、Greedy 與圖論 11 題，以及 DP 動態規劃 13 題（一維、二維、背包與子集合）。每題附線上評測連結、命題來源與寫法要求，可依類別、觀念、評測網站與關鍵字篩選，適合從零開始學 Python 的學生逐題練習。"
---

{% assign all_classes = site.data.apcs_problems.classes %}
{% assign sites = site.data.apcs_problems.sites %}
{% assign topics = "" | split: "" %}
{% assign site_list = "" | split: "" %}
{% assign group_list = "" | split: "" %}
{% for c in all_classes %}{% for g in c.groups %}{% assign group_list = group_list | push: g.name %}{% for p in g.problems %}{% assign topics = topics | push: p.topic %}{% assign site_list = site_list | push: p.site %}{% endfor %}{% endfor %}{% endfor %}
{% assign topics = topics | uniq %}
{% assign site_list = site_list | uniq %}
{% assign group_list = group_list | uniq %}
{% assign total = 0 %}{% for c in all_classes %}{% for g in c.groups %}{% assign total = total | plus: g.problems.size %}{% endfor %}{% endfor %}

這份**基本題庫**收錄 **{{ total }} 題**，分成八大類：輸入輸出與算術運算 23 題、條件判斷 21 題、迴圈 23 題，加上**串列** 3 題、**字串與陣列處理** 18 題（字串、二維陣列、前綴和、滑動視窗）、**函數** 3 題、**搜尋、堆疊、遞迴與枚舉** 23 題、**Greedy 與圖論** 11 題，以及 **DP 動態規劃** 13 題（一維 DP、二維 DP、背包與子集合）。

題目來自四個評測網站：**壽高**（壽山高中解題網，初級課程題）、**ZJ**（ZeroJudge，前綴和、二維陣列、演算法等進階題）、**其他**（TCIRC 串中電研OJ 等外部題庫）與 **LeetCode**（力扣，Greedy、DP 與滑動視窗精選）。**每一列的題號與題名都連到對應的評測系統**，點了就能直接寫；題號後面的標籤會標示這題來自哪個網站。

> 另有「APCS 歷屆實作題庫」收錄 ZeroJudge 上的歷屆實作題，會是獨立的一頁；基本題庫裡也會逐步加入 ZeroJudge 的題目，到時會多一個「評測網站」篩選可以切換。

<div class="apcs-tools">
  <input id="apcs-q" class="apcs-search" type="search" placeholder="搜尋題號或題名，例如 a050、面積、BMI">
  <div class="apcs-chips">
    <span class="apcs-chips-label">類別</span>
    <button class="apcs-chip active" data-filter="class" data-value="all">全部</button>
    {% for g in group_list %}
      <button class="apcs-chip" data-filter="class" data-value="{{ g }}">{{ g }}</button>
    {% endfor %}
  </div>
  <div class="apcs-chips">
    <span class="apcs-chips-label">觀念</span>
    <button class="apcs-chip active" data-filter="topic" data-value="all">全部</button>
    {% for t in topics %}
      <button class="apcs-chip" data-filter="topic" data-value="{{ t }}">{{ t }}</button>
    {% endfor %}
  </div>
  <div class="apcs-chips">
    <span class="apcs-chips-label">評測網站</span>
    <button class="apcs-chip active" data-filter="site" data-value="all">全部</button>
    {% for s in site_list %}
      <button class="apcs-chip" data-filter="site" data-value="{{ s }}">{{ sites[s].name }}</button>
    {% endfor %}
  </div>
  <div class="apcs-chips">
    <label class="apcs-chip" style="cursor:pointer">
      <input type="checkbox" id="apcs-solved" style="vertical-align:-1px;margin-right:.3rem"> 只看有解題文章的題目
    </label>
  </div>
</div>

<div class="apcs-count" id="apcs-count">共 {{ total }} 題</div>

<div class="apcs-table-wrap">
<table class="apcs-table">
  <colgroup>
    <col style="width:16%">
    <col style="width:50%">
    <col style="width:16%">
    <col style="width:18%">
  </colgroup>
  <thead>
    <tr>
      <th>題號</th>
      <th>題目</th>
      <th>觀念</th>
      <th>解題文章</th>
    </tr>
  </thead>
  {% for c in all_classes %}
    {% for g in c.groups %}
      <tbody class="apcs-group" data-class="{{ g.name }}">
        <tr class="apcs-group-row"><td colspan="4">{{ g.name }}{% if g.note and g.note != '' %} <span class="apcs-note">（{{ g.note }}）</span>{% endif %}</td></tr>
        {% for p in g.problems %}
        <tr class="apcs-problem-row"
            data-class="{{ g.name }}"
            data-topic="{{ p.topic }}"
            data-site="{{ p.site }}"
            data-search="{{ p.id }} {{ p.title }} {{ p.source }} {{ p.note }} {{ sites[p.site].name }}"
            data-solution="{% if p.solution and p.solution != '' %}1{% else %}0{% endif %}">
          <td class="apcs-id"><a href="{{ p.judge }}" target="_blank" rel="noopener" title="{{ sites[p.site].name }} {{ p.id }}．{{ p.title }}">{{ p.id }}</a> <span class="apcs-site-tag apcs-site-{{ p.site }}">{{ sites[p.site].short }}</span></td>
          <td><a href="{{ p.judge }}" target="_blank" rel="noopener">{{ p.title }}</a>{% if p.note != '' %} <span class="apcs-note">（{{ p.note }}）</span>{% endif %}</td>
          <td><span class="apcs-tag">{{ p.topic }}</span></td>
          <td class="apcs-solution">{% if p.solution and p.solution != '' %}<a href="{{ p.solution | relative_url }}">看解題 →</a>{% else %}<span class="apcs-note">—</span>{% endif %}</td>
        </tr>
        {% endfor %}
      </tbody>
    {% endfor %}
  {% endfor %}
</table>
</div>

<p class="apcs-empty" id="apcs-empty" style="display:none">找不到符合條件的題目，換個關鍵字試試。</p>

{% include apcs-filter.html %}

> 題庫資料放在 `_data/apcs_problems.yml`，每新增一題只要加一組 YAML，這個頁面就會自動多出一列。評測網站已支援 **壽山高中解題網**與 **ZeroJudge** 兩種：把該題的 `site` 設成 `sssh` 或 `zjudge`、`judge` 填對應網址即可，上方的「評測網站」篩選會自動多出選項。
