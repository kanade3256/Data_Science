# データサイエンス特論｜通信サービスの顧客離反予測

契約内容や利用状況から顧客が解約するかを予測し、**誰にクーポンやプラン変更を提案するか**を検討する。

## ゼミ発表の概要

第3〜5回の講義を参考に、オープンデータを使った機械学習の予測分析を行う。
- 発表日：2027年1月8日 or 15日
- 形式 : PowerPoint
- 時間 : 10分間
発表し、別の回の指定グループと相互に質問する。
発表は必須で、成績の30%を占める。

## データと仮説

IBMの公開データ「Telco Customer Churn」を使い、契約期間・契約形態・月額料金・利用サービスなどから解約の有無（`Churn`）を2値分類する。次の2点を検証する。

- 月単位の契約は、1年・2年契約より解約率が高いか。
- 契約開始から6か月以内の顧客は、7か月以上の顧客より解約率が高いか。

## 分析の進め方

データは約7,043件・21列で、解約者は約26.5%を占める。継続者が多いため、正解率に加えて解約者をどれだけ見つけられるかも重視する。

1. **データを整える。** 解約者の割合を保って学習用70%・最終評価用30%に分ける。学習用データで契約条件別の解約率を可視化する。顧客IDは予測から除き、総支払額（`TotalCharges`）の空白を処理して数値に変換する。契約形態などは選択肢ごとに0と1の列に変換する。
2. **5手法を比較する。** Pythonで決定木・SVM・Random Forest・XGBoost・LightGBMを学習し、交差検証で過学習の有無を確認する。
3. **施策の対象を決める。** 適合率・再現率・F1・ROC-AUCを比較する。判定のしきい値を変え、解約者の見逃しと継続者への配布件数を比べてから、選んだモデルとしきい値を最終評価する。
4. **結果を解釈する。** 特徴量重要度や決定木の分岐から解約しやすい顧客の特徴を整理し、引き止め策を提案する。施策が実際に解約を減らすかは別途検証する。

## STEP 2〜6の再現手順

プロジェクト直下から実行する。検証環境はPython 3.11（Windowsで作成し、macOSで再実行して確認済み）。CSVはGitの管理対象外なので、初回のみ取得する。

### macOS

LightGBMとXGBoostがOpenMPを必要とするため、先にHomebrewで `libomp` を入れる。Python 3.11は `uv` で用意する（`pip` と `python3.11 -m venv` でも可）。

```bash
brew install libomp
uv venv --python 3.11 .venv
uv pip install --python .venv/bin/python -r requirements.txt
curl -fL https://www.kaggle.com/api/v1/datasets/download/blastchar/telco-customer-churn -o data/telco.zip
unzip data/telco.zip -d data
shasum -a 256 data/WA_Fn-UseC_-Telco-Customer-Churn.csv
```

取得したCSVのSHA-256が次の値と一致することを確認する。Kaggle側でデータが更新されると、結果が再現できなくなるため。

```text
88be4b93fbe0cc83421af1c503794c97c342eca914c1576db7c276e61d61358a
```

### Windows

PowerShellで実行する。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
curl.exe -fL https://www.kaggle.com/api/v1/datasets/download/blastchar/telco-customer-churn -o data/telco.zip
Expand-Archive -LiteralPath data/telco.zip -DestinationPath data
```

以降はOS共通。VS CodeのJupyter拡張などで [01_データ理解と探索](notebooks/01_データ理解と探索.ipynb) を開き、カーネルに `.venv` を選んで上から全セルを実行する。分割はメモリ上で行う。同じ顧客を同じグループに分けるため、元CSVの行順を維持する。

| 保存先 | 内容 |
|---|---|
| `data/` | 元データの WA_Fn-UseC_-Telco-Customer-Churn.csv |
| `notebooks/` | 01でデータ理解と探索、02で前処理とモデル比較、03で結果の解釈と施策検討 |
| `results/` | [分析記録](results/report.md)、グラフ（`figures/`）、評価結果のCSV |
| `docs/講義資料/` | 講義資料（ローカルのみ） |
| `ppt/` | STEP 8で作成する顧客離反予測.pptx |

### STEP 4〜6のレビュー

[02_前処理とモデル比較](notebooks/02_前処理とモデル比較.ipynb) は元CSVから独立して実行できる。既存の仮想環境でも上記の pip install を実行してライブラリを追加する。全セルを順に実行すると、次の3ファイルが更新される。

- [モデル比較](results/model_comparison.csv) の `cv_mean_` と `cv_std_` はしきい値0.5での5分割の平均と標準偏差。`oof_` は各顧客が検証側だったときの予測をまとめ、手法ごとに選んだしきい値で集計した結果。
- [しきい値比較](results/threshold_comparison.csv) は5手法 × 19通りの比較。案内人数（contacted）は実際の解約者（tp）と継続者（fp）の合計。案内しなかった人のうち、解約者がfn、継続者がtn。
- [最終評価](results/final_evaluation.csv) は選定後の1手法を、取り分けておいた2,113人で評価した結果。この結果はモデルやしきい値の選択には使わない。

### Macでの再実行について

2026-12-26にmacOSで01と02を全セル再実行し、上記の結果ファイル・図・ノートブックの出力をMac版に更新した。最終評価はWindows版と完全に一致し、Random Forestの交差検証値だけがわずかに変わった。差の詳細は[分析記録](results/report.md)の「付記｜Macでの再実行」を参照。Windows版の結果は、PR#1のマージコミット（`7072373`）に残っている。

## データ・参考資料

- [Kaggle｜Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- [IBM｜データ項目の説明](https://www.ibm.com/docs/ja/cognos-analytics/12.0.x?topic=samples-telco-customer-churn)
- [講義のまとめ](about.md)
