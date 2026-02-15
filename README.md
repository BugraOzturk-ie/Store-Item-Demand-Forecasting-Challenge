# Store Item Demand Forecasting Challenge

<div align="center">

![Kaggle Competition](https://img.shields.io/badge/Kaggle-Competition-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

**Kaggle Store Item Demand Forecasting Challenge - Version 3**

Time Series Forecasting with Machine Learning

[Competition Link](https://www.kaggle.com/competitions/demand-forecasting-kernels-only) | [My Kaggle Profile](https://www.kaggle.com/yourusername)

</div>

---

## 🎯 Competition Overview

This project is my solution to the Kaggle **Store Item Demand Forecasting Challenge**. The objective is to predict 3 months of sales for 50 different items across 10 different stores using 5 years of historical sales data.

### 📊 Competition Results

- **Public Leaderboard Score**: 84.11922
- **Private Leaderboard Score**: 61.30168
- **Evaluation Metric**: SMAPE (Symmetric Mean Absolute Percentage Error)

---

## 🗂️ Dataset

The dataset consists of:
- **Training Data**: 5 years of daily sales data (2013-2017)
- **Test Data**: 3 months to predict (Jan-Mar 2018)
- **Features**:
  - `date`: Date of sales
  - `store`: Store ID (1-10)
  - `item`: Item ID (1-50)
  - `sales`: Number of items sold

> **Note**: Dataset can be downloaded from the [competition page](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)

---

## 🛠️ Methodology

### 1. Exploratory Data Analysis (EDA)
- Time series visualization
- Sales trends by store and item
- Seasonality analysis (monthly and weekly patterns)

### 2. Feature Engineering
Created time-based and lag features:
- **Temporal Features**:
  - `month`: Month of the year
  - `day_of_week`: Day of the week
  - `year`: Year
  - `day_of_year`: Day of the year
  
- **Lag Features**:
  - `sales_lag_7`: Sales from 7 days ago
  - `sales_lag_14`: Sales from 14 days ago
  - `sales_lag_30`: Sales from 30 days ago
  - `rolling_mean_7`: 7-day rolling average

### 3. Models Tested
Implemented and compared multiple machine learning models:
- **XGBoost**: Gradient boosting with categorical support
- **LightGBM**: Fast gradient boosting framework
- **CatBoost**: Gradient boosting optimized for categorical features

### 4. Validation Strategy
- **Time Series Cross-Validation**: Used `TimeSeriesSplit` to maintain temporal order
- Ensured proper train-test split respecting chronological sequence

---

## 📈 Results & Insights

### Key Findings:
1. **Seasonality Patterns**: Strong monthly and weekly seasonality detected
2. **Store Variations**: Different stores showed distinct sales patterns
3. **Best Performing Model**: CatBoost showed the best performance in validation
4. **Feature Importance**: Lag features and rolling averages were crucial for accurate predictions

### Model Performance:
- Successfully captured trend and seasonality
- Model generalizes well to unseen data
- Achieved competitive scores on both public and private leaderboards

---

## 🚀 Installation & Usage

### Prerequisites
```bash
python >= 3.8
```

### Required Libraries
```bash
pip install pandas numpy matplotlib scikit-learn
pip install lightgbm xgboost catboost
```

### Running the Notebook
1. Clone this repository
```bash
git clone https://github.com/yourusername/store-demand-forecasting.git
cd store-demand-forecasting
```

2. Download the dataset from [Kaggle](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)

3. Update the file paths in the notebook to point to your local dataset

4. Run the Jupyter notebook:
```bash
jupyter notebook Store_Item_Demand_Forecasting.ipynb
```

---

## 📁 Project Structure

```
store-demand-forecasting/
│
├── Store_Item_Demand_Forecasting.ipynb    # Main analysis notebook
├── README.md                               # Project documentation
├── final_sales_forecast_2018.csv          # Submission file (generated)
└── images/                                 # Competition score screenshots
    └── competition_score.png
```

---

## 🔍 Techniques Used

- **Time Series Analysis**
- **Feature Engineering**
- **Gradient Boosting (XGBoost, LightGBM, CatBoost)**
- **Cross-Validation for Time Series**
- **Lag Features & Rolling Statistics**

---

## 📝 Key Learnings

1. Time series forecasting requires careful handling of temporal dependencies
2. Lag features and rolling statistics significantly improve model performance
3. Proper cross-validation strategy is crucial for time series problems
4. Ensemble methods (Gradient Boosting) work well for demand forecasting
5. Understanding seasonality patterns is essential for accurate predictions

---

## 🤝 Contributing

This is a personal learning project, but suggestions and discussions are welcome! Feel free to:
- Open an issue for discussions
- Fork the repository and experiment with different approaches
- Share your insights

---

## 📜 License

This project is for educational purposes. The dataset and competition are provided by Kaggle.

**Important**: This project follows Kaggle's competition rules and code sharing guidelines. The competition deadline has passed, making it appropriate to share solutions publicly.

---

## 🙏 Acknowledgments

- [Kaggle](https://www.kaggle.com/) for hosting the competition
- The Kaggle community for shared knowledge and discussions
- Open-source libraries: pandas, scikit-learn, XGBoost, LightGBM, CatBoost

---

## 📞 Contact

**Your Name** - [@your-twitter](https://twitter.com/yourusername) - your.email@example.com

Kaggle Profile: [Your Kaggle Profile](https://www.kaggle.com/yourusername)

Project Link: [https://github.com/yourusername/store-demand-forecasting](https://github.com/yourusername/store-demand-forecasting)

---

<div align="center">

**⭐ If you find this project helpful, please consider giving it a star!**

Made with ❤️ and ☕

</div>
