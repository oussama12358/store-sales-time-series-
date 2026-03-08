# Store Sales — Time Series Forecasting

A semi-industrial machine learning pipeline for time series forecasting using store sales data. This project implements a comprehensive 6-phase approach from baseline model to production-ready predictions.

## 📋 Project Overview

This notebook implements a complete forecasting pipeline:
- **Phase 1**: Clean baseline with basic features
- **Phase 2**: Advanced feature engineering (lags, rolling statistics)
- **Phase 3**: Time series cross-validation
- **Phase 4**: Hyperparameter optimization with Optuna
- **Phase 5**: Error analysis and feature importance
- **Phase 6**: Final submission and results

## 🚀 Quick Start

### Prerequisites
- Python 3.7+
- pip or conda

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd "Nouveau dossier"
```

2. Install required libraries:
```bash
pip install -r requirements.txt
```

3. Run the notebook:
- Open `store-sales-time-series (1).ipynb` in Jupyter Notebook or VS Code

## 📦 Dependencies

- **pandas**: Data manipulation and analysis
- **numpy**: Numerical computing
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning metrics and cross-validation
- **xgboost**: Gradient boosting models
- **optuna**: Hyperparameter optimization

## 📊 Key Features

### Feature Engineering
- **Temporal Features**: Day of week, month, year, day of year, weekend flag
- **Lag Features**: 1, 7, 14, 30-day lags
- **Rolling Statistics**: 7, 14, 30-day rolling means and standard deviations
- **Target Encoding**: Store and family encoding
- **Trend Features**: Expanding mean and days since start

### Model
- **Algorithm**: XGBoost Regressor
- **Loss Function**: RMSLE (Root Mean Squared Logarithmic Error)
- **Validation**: Time Series Split (5 folds)
- **Optimization**: Optuna (20 trials)

## 📈 Results

The pipeline progressively improves performance:
- **Baseline RMSLE**: Established with basic features only
- **Phase 2 RMSLE**: Improved with advanced features
- **Final RMSLE**: Optimized with best hyperparameters

## 📁 Output Files

- `submission_baseline.csv`: First submission with baseline model
- `submission_final.csv`: Final optimized submission
- `error_analysis.png`: Error distribution analysis
- `feature_importance.png`: Feature importance chart

## 🔧 Configuration

Key parameters can be modified in the notebook:
- Lag periods: `[1, 7, 14, 30]`
- Rolling windows: `[7, 14, 30]`
- Model hyperparameters: Tuned via Optuna
- Validation split: Last 30 days

## 💡 Notes

- Time-based splits are used (NO random split) to prevent data leakage
- Log transformation applied to sales target for better RMSLE
- Lag features properly shifted to prevent leakage
- All encoding fitted on training data only

## 📝 License

Open source - Feel free to use and modify

## 👤 Author

Created as a comprehensive time series forecasting pipeline
