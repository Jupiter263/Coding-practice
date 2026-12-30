---
marp: true
paginate: true
lang: ja
style: |
  section { font-family: "Noto Sans CJK JP", "Noto Sans JP", "Yu Gothic", "Meiryo", sans-serif; font-size: 28px; color: #222; background: #fff; place-content: start; padding-top: 50px; }
  section.title { place-content: center; background: #1f3a5f; color: #fff; }
  section.title h1 { color: #fff; }
  .name { position: absolute; right: 70px; bottom: 50px; }
  img { display: block; margin: 0 auto; }
  h1 { font-size: 44px; color: #1f3a5f; }
  h2 { font-size: 36px; color: #1f3a5f; border-bottom: 2px solid #1f3a5f; padding-bottom: 8px; }
  strong { color: #c55a00; }
  small { font-size: 18px; color: #555; }
  table { font-size: 27px; }
---

<!-- _class: title -->
<!-- _paginate: false -->

# 中国による台湾産パイナップル禁輸と産地の政党支持

郷鎮レベルの政党票を用いた差の差分析

<div class="name">李 木星（立命館大学）</div>

<!--

-->

---

## 背景・問い・仮説

2021年3月、中国は台湾産パイナップルの輸入を停止した

**問い：禁輸の後、産地の投票は、他の地域と違う動きをしたのか**

| | 産地の人々が責めるのは | 産地での民進党（与党）の票は、他の地域より |
|---|---|---|
| **仮説1** | 中国 | 増える |
| **仮説2** | 民進党政権 | 減る |

<!--

-->

---

## 先行研究と本研究の位置づけ

- **世論調査**：産地の県・市で、総統への支持が上がった（Chae et al. 2026）
- **選挙結果**：産地で、民進党の得票がより大きく減ったとは言えない（Zhao 2026）

本研究が加える点

1. 人ではなく党に入れる「政党票」を見る
2. パイナップルの栽培面積を、町ごとに使う
3. 2008年から2024年まで、5回の選挙を見る

<!--

-->

---

## データ：台湾の368の町（郷鎮市区）

![h:380](img/map.png)

**図1　産地（左）と、民進党の得票率の変化 2020→2024年（右）**
左：産地＝栽培面積の上位20（全体の約74%）　右：緑は上昇、赤は下降、黒枠は産地
<small>出所：台湾・中央選挙委員会、農業部、taiwan-atlas をもとに筆者作成</small>

<!--

-->

---

## 方法：「変化」と「変化」を比べる

**表1　民進党の得票率（政党票、町の平均）**

| | 2020年 | 2024年 | 変化 |
|---|---|---|---|
| 産地 | 40.6% | 43.3% | +2.8 |
| その他の町 | 33.0% | 34.9% | +2.0 |
| **変化の差** | | | **+0.8** |

- 産地だけを見ると「2.8上がった」。しかし、他の町も上がっている
- 他の町の分を引いた残りが、**産地だけの変化**（差の差分析）

<small>出所：台湾・中央選挙委員会、農業部のデータをもとに筆者作成</small>

<!--

-->

---

## 結果①：二つのグループは、ほぼ同じように動く

![h:400](img/line.png)

**図2　民進党の得票率（政党票、町の平均）**
オレンジ：産地　青：その他の町　赤い点線：禁輸
<small>出所：台湾・中央選挙委員会、農業部のデータをもとに筆者作成</small>

<!--

-->

---

## 結果②：同じ県の中で比べると、明確な差はない

**表2　産地だけの変化（2020→2024年、ポイント）**

| | 産地だけの変化 | 誤差の範囲 |
|---|---|---|
| 民進党 | **+0.2** | −0.3 〜 +0.7 |
| 国民党（最大野党） | **+0.5** | −0.2 〜 +1.2 |

- 南部と北部では、もともと事情が違う → **同じ県・市の町どうし**で比べた
- 誤差の範囲に0が入る ＝「差がある」とは言い切れない

<small>誤差の範囲：95%信頼区間　出所：台湾・中央選挙委員会、農業部のデータをもとに筆者作成</small>

<!--

-->

---

## 結果③：違いは、禁輸の前からあった

![h:350](img/did.png)

**図3　産地と他の町の差：2020年との比較（民進党、同じ県・市の中）**
点：差　縦線：誤差の範囲（95%信頼区間）　赤い点線：禁輸
縦線が0に**かかる** → 明確な差はない　／　**かからない** → 差がある
<small>出所：台湾・中央選挙委員会、農業部のデータをもとに筆者作成</small>

<!--

-->

---

## なぜ明確な差が見えないのか：考えられる説明

1. **打ち消し合った**：中国を責める人と、民進党を責める人の両方がいた
2. **支援があった**：国内で「パイナップルを買おう」という動きが広がった（Ferguson & Lai 2026）
3. **時間がたった**：禁輸から選挙まで、約3年ある

いずれも、本研究のデータでは確かめられない

<!--

-->

---

## 結論

- 禁輸の後、産地の投票に**明確な変化は確認できなかった**
  → 仮説1・仮説2とも、はっきりした裏づけは得られなかった
- 産地での民進党の相対的な下落は、**禁輸の前**に起きていた
- ただし、「影響がなかった」と証明したわけではない

**限界と今後の課題**

1. **禁輸の前から動きが違う**
   他の町を混ぜて、産地とよく似た「仮の町」を作って比べる（合成差の差法）
2. **票からは、投票の理由は分からない**
   SNSなどの文章をコンピュータに読ませ、「誰を責めているか」で分ける（機械学習）

<!--

-->

---

<style scoped>
section { font-size: 21px; }
</style>

## 資料・参考文献

**資料**

- 選挙データ：中央選挙委員会「開放資料」 https://data.cec.gov.tw/
- 栽培面積（2020年）：農業部「農情調査」 https://data.moa.gov.tw/open_detail.aspx?id=038
- 地図：taiwan-atlas https://github.com/dkaoster/taiwan-atlas

（いずれも最終閲覧日：2026年12月30日）

**参考文献**

- Chae, M. B., Wu, S.-T., & Zeng, L. (2026). Rallying Around the Pineapple. Working paper, August 15, 2026.
- Ferguson, V. A., & Lai, C. (2026). Sanction-busting shoppers: consumer 'buycotts' as defensive economic statecraft. *Review of International Political Economy*, 33(5), 2379-2412. https://doi.org/10.1080/09692290.2026.2667945
- Zhao, Y. (2026). China's Suspensions of Taiwanese Agricultural Imports. *Asian Survey*, 1-36. https://doi.org/10.1525/as.2026.3180120


<style scoped>
section { font-size: 24px; }
</style>