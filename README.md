# AIoT Homework 3 — Multiple Linear Regression

**學生**：王彥翔（4112056042）

## 專案說明

以 Kaggle 紅酒品質資料集（Red Wine Quality, UCI）進行多元線性回歸完整分析，遵循 CRISP-DM 流程從資料理解、建模到評估。

## 資料集

- **來源**：[Kaggle - Red Wine Quality](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009)
- **原始出處**：UCI Machine Learning Repository
- **參考文獻**：Cortez et al. (2009). Modeling wine preferences by data mining from physicochemical properties. Decision Support Systems, 47(4), 547-553.
- **樣本數**：1,599 筆
- **特徵數**：11 個理化特性 + 1 個目標變數（quality）

## CRISP-DM 流程

| 階段 | 內容摘要 |
|------|---------|
| Business Understanding | 預測紅酒品質評分，識別關鍵理化特性 |
| Data Understanding | EDA、相關係數分析、Heatmap 視覺化 |
| Data Preparation | 特徵選擇（\|r\|>0.15）、80/20 切分、StandardScaler 標準化 |
| Modeling | 多元線性回歸（基準）+ 多項式回歸（degree=2） |
| Evaluation | R²、RMSE、MAE 比較；預測圖加 95% 預測區間 |
| Deployment | 模型管線說明；程式碼公開於 Kaggle Notebook |

## 模型結果

| 模型 | R² | RMSE | MAE |
|------|-----|------|-----|
| 多元線性回歸 | 0.3890 | 0.6319 | 0.5126 |
| 多項式回歸（degree=2） | **0.4228** | **0.6142** | **0.4969** |

## 選用特徵

相關係數絕對值 > 0.15 的特徵：

- alcohol（0.48）
- volatile acidity（-0.39）
- sulphates（0.25）
- citric acid（0.23）
- total sulfur dioxide（-0.19）
- density（-0.17）

## 視覺化結果

### 品質分布
![Quality Distribution](images/quality_distribution.png)

### 相關係數矩陣
![Correlation Matrix](images/correlation_matrix.png)

### 預測結果（含 95% 預測區間）
![Prediction Plot](images/prediction_plot.png)

## 檔案結構

```
├── 4112056042_hw3.ipynb       # 主程式（Jupyter Notebook）
├── 4112056042_hw3_report.pdf  # 完整分析報告
├── GPT_conversation_summary.md # AI 對話摘要
├── images/
│   ├── quality_distribution.png  # 品質分布圖
│   ├── correlation_matrix.png    # 相關係數熱力圖
│   └── prediction_plot.png       # 預測結果圖（含 95% 預測區間）
└── README.md
```

## Kaggle Notebook

完整可執行程式碼：[https://www.kaggle.com/code/sssh27/notebook54af4b5cf5](https://www.kaggle.com/code/sssh27/notebook54af4b5cf5)
