# GPT 輔助對話摘要

本作業全程透過 AI（Claude）逐步引導完成，以下為對話內容依序摘要。

---

## 階段一｜資料集介紹與 CRISP-DM 流程說明

AI 將資料集英文摘要翻譯為繁體中文，說明 11 個輸入特徵（fixed acidity、volatile acidity、citric acid、residual sugar、chlorides、free sulfur dioxide、total sulfur dioxide、density、pH、sulphates、alcohol）與 quality 輸出變數的定義與意義。同時介紹 CRISP-DM 六大流程架構（Business Understanding、Data Understanding、Data Preparation、Modeling、Evaluation、Deployment），逐一說明各階段在本紅酒品質預測專案中的具體目標與執行方向。

---

## 階段二｜平台選擇與環境設定

比較各免費執行平台的優缺點：Google Colab（需上傳資料）、Kaggle Notebooks（資料已在平台，最方便）、本機 Anaconda/Jupyter（需自行設環境）、VS Code（IDE 功能強）、Deepnote（介面好看）。建議以 Kaggle Notebooks 為首選，因資料集已在平台上不需上傳。同時說明如何用 `os.walk('/kaggle/input')` 找到正確的 CSV 路徑，解決 FileNotFoundError 問題。

---

## 階段三｜資料理解（Data Understanding）實作

提供完整程式碼：

- `df.info()`、`df.dtypes`、`df.isnull().sum()`：確認資料型態與缺失值（結果：無缺失值）
- `df.describe()`：統計摘要
- `df['quality'].value_counts().sort_index().plot(kind='bar')`：品質分佈長條圖
- `sns.heatmap(corr, annot=True, fmt='.2f', cmap='coolwarm')`：Pearson 相關係數熱力圖

解釋 Heatmap 的顏色意義（紅色=正相關、藍色=負相關），說明如何讀取 quality 那行找出候選特徵。同時協助除錯 `figsize(12, 8)` 少了等號的語法錯誤（應為 `figsize=(12, 8)`）。

---

## 階段四｜特徵選擇門檻討論

說明 Pearson 相關係數門檻的選取邏輯：`|r| > 0.2` 是業界最常見門檻，`|r| > 0.1` 是寬鬆版。本作業採 `|r| > 0.15` 作為平衡，確認保留以下六個特徵：

| 特徵 | 與 quality 的 r |
|------|----------------|
| alcohol | +0.48 |
| volatile acidity | -0.39 |
| sulphates | +0.25 |
| citric acid | +0.23 |
| total sulfur dioxide | -0.19 |
| density | -0.17 |

同時說明為何 density 和 total sulfur dioxide 雖在邊界仍值得保留，報告中說明理由即可。

---

## 階段五｜資料前處理（Data Preparation）實作

提供 `train_test_split(test_size=0.2, random_state=42)` 的用途說明：80% 訓練、20% 測試，固定亂數種子確保可重現。重點說明 `StandardScaler` 的 `fit_transform` 與 `transform` 的差異：

- `fit_transform`：計算訓練集的均值與標準差，並套用（只用於訓練集）
- `transform`：使用已記錄的統計量套用（只用於測試集）

違反此原則（對測試集也用 `fit_transform`）會導致 **data leakage**，使評估結果過於樂觀、失去意義。

---

## 階段六｜建模、係數解讀與除錯

訓練 `LinearRegression` 並印出截距（5.624）與各特徵係數，解讀如下：

- alcohol（+0.321）：影響最大的正向驅動因子，酒精越高品質越好
- volatile acidity（-0.211）：影響最大的負向因子，揮發酸越高越容易產生醋味

協助除錯多個程式錯誤：

1. `mean_absolute_error` 重複 import 且中間換行導致 `r2_score` 未被 import → **NameError**
2. `mean_squred_error` 拼字錯誤（少了 a）
3. `r_pred` 打錯（應為 `y_pred`）

---

## 階段七｜多項式回歸改善

說明 `PolynomialFeatures(degree=2)` 的原理：線性回歸只能畫超平面，多項式展開後模型可以擬合曲面，捕捉非線性關係。新增的項目包含平方項（如 alcohol²）與交叉乘積項（如 alcohol × volatile_acidity），特徵數從 6 擴展到 28。

實作後比較結果：

| 指標 | 線性回歸 | 多項式回歸 d=2 |
|------|---------|--------------|
| R² | 0.3890 | **0.4228** |
| RMSE | 0.6319 | **0.6142** |
| MAE | 0.5126 | **0.4969** |

三項指標全面改善，方向正確。

---

## 階段八｜預測圖與 95% 預測區間繪製

提供測試集預測圖程式碼：將樣本依實際品質排序後，繪製藍色階梯線（實際整數分數）與紅色波動線（連續預測值）對照圖，並以 `±1.96 × RMSE` 計算 95% 預測區間，以粉紅陰影帶表示。

觀察結果：
- 預測值大致跟隨實際值趨勢
- 95% 預測區間涵蓋大多數觀測值
- 極端值（3 分或 8 分）較難準確預測，與類別不平衡一致
