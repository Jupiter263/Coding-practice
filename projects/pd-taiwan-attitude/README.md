# China's Pineapple Ban and Party Support in Producing Areas

A township-level difference-in-differences analysis (Taiwan, 2008–2024).

## Question

In March 2021, China suspended imports of Taiwanese pineapples. Did pineapple areas vote differently after that?

## Data

| Data | Source |
|---|---|
| Party-list votes, 368 townships, 5 elections | [Central Election Commission, Taiwan](https://data.cec.gov.tw/) |
| Pineapple planted area by township, 2020 | [Ministry of Agriculture, Taiwan](https://data.moa.gov.tw/open_detail.aspx?id=038) |
| Township map | [taiwan-atlas](https://github.com/dkaoster/taiwan-atlas) (MIT License) |

## Method

We compare the change in the 20 largest pineapple townships with the change in other townships in the same county (difference-in-differences). Standard errors are clustered by county.

## Results (2020–2024, same county, percentage points)

| Party | Extra change in pineapple areas | 95% CI |
|---|---|---|
| DPP | 0.23 | [-0.27, 0.73] |
| KMT | 0.54 | [-0.16, 1.23] |

- We find no clear difference after the ban.
- The two groups already moved differently before the ban, so we make no causal claim.
- This does not prove that the ban had no effect.

## Files

- `code/01_votes.ipynb`: all analysis and figures
- `data/`: data used in the notebook
- `slides/`: slides (Japanese)

## How to run

Install `pandas`, `geopandas`, `matplotlib`, `statsmodels` and `openpyxl`. Then open the notebook in `code/` and run all cells.

---

# 中国による台湾産パイナップル禁輸と産地の政党支持

郷鎮レベルの政党票を用いた差の差分析（台湾、2008〜2024年）

[English below](#english)

## 問い

2021年3月、中国は台湾産パイナップルの輸入を停止しました。その後、産地の投票は、他の地域と違う動きをしたのでしょうか。

## データ

| データ | 出所 |
|---|---|
| 政党票（368郷鎮市区、5回の選挙） | [台湾・中央選挙委員会](https://data.cec.gov.tw/) |
| 郷鎮別のパイナップル栽培面積（2020年） | [台湾・農業部](https://data.moa.gov.tw/open_detail.aspx?id=038) |
| 郷鎮の地図 | [taiwan-atlas](https://github.com/dkaoster/taiwan-atlas)（MIT License） |

## 方法

栽培面積の上位20郷鎮を「産地」とし、得票率の変化を、同じ県・市の他の郷鎮と比べました（差の差分析）。標準誤差は県・市でクラスター化しています。

## 結果（2020→2024年、同じ県・市の中での比較、ポイント）

| 政党 | 産地だけの変化 | 95%信頼区間 |
|---|---|---|
| 民進党 | 0.23 | [-0.27, 0.73] |
| 国民党 | 0.54 | [-0.16, 1.23] |

- 禁輸の後、明確な差は確認できませんでした。
- 禁輸の前から二つのグループの動きが違っていたため、因果関係は主張しません。
- 「禁輸に影響がなかった」ことを証明するものではありません。

## ファイル

- `code/01_votes.ipynb`：分析と図のすべて
- `data/`：分析に使ったデータ
- `slides/`：発表スライド（日本語）

## 実行方法

`pandas`、`geopandas`、`matplotlib`、`statsmodels`、`openpyxl` をインストールし、`code/` のノートブックを上から順に実行してください。
