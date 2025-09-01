# Fuel Price Optimization

A machine learning system for optimizing daily retail fuel prices to maximize profit in competitive markets using XGBoost regression and SciPy optimization.

## 📋 Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Data](#data)
- [Methodology](#methodology)
- [Results](#results)
- [Development](#development)
- [Documentation](#documentation)

## 🎯 Overview

This project implements a hybrid approach to fuel price optimization:
- **XGBoost regressor** predicts volume based on price, competitor prices, and temporal features
- **SciPy optimization** maximizes profit by finding optimal price points
- **Temporal features** include seasonality, holidays, and weekly patterns

**Key Results:**
- 13.0% profit uplift in backtesting
- MAE: ~574.53, RMSE: ~773.51
- Handles (Indian) holidays and seasonal patterns - generalized function to work for any country by just passing the country code. 

## 🚀 Quick Start

### Prerequisites
- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fuel-price-optimization
   ```

2. **Initialize environment with uv**
   ```bash
   uv venv
   source .venv/bin/activate  
   uv sync
   ```

3. **Install Jupyter kernel** (for notebook usage)
   ```bash
   uv add ipykernel
   python -m ipykernel install --user --name fuel-price-optimization
   ```

### Run the Analysis

1. **Start Jupyter**
   ```bash
   jupyter notebook
   ```

2. **Open the analysis notebook**
   - Navigate to `notebooks/code.ipynb`
   - Run all cells to perform the complete analysis

## 📊 Data

### Historical Dataset (`oil_retail_history.csv`)
- **730 daily records** from 2023-01-01 to 2024-12-30
- **Features:**
  - `date`: Daily timestamp
  - `price`: Our fuel price
  - `cost`: Cost of fuel
  - `comp1_price`, `comp2_price`, `comp3_price`: Competitor prices
  - `volume`: Daily sales volume (L)

### Key Insights
- **Price range:** $88.08 - $104.89 (mean: $96.51)
- **Volume range:** 11,397 - 16,890 L (mean: 13,961 L)
- **Average margin:** ~$10.01
- **Weak price-volume correlation:** -0.04
- **Strong relative pricing effect:** -0.23 correlation with competitor mean

## 🔬 Methodology

### 1. Volume Prediction (XGBoost)
- **Features:** Price differentials, temporal patterns, holidays
- **Target:** Daily volume
- **Validation:** Time-series cross-validation

### 2. Price Optimization (SciPy)
- **Objective:** Maximize `(price - cost) * predicted_volume`
- **Constraints:** `+/- 5%` daily price change, within competitor range

### 3. Feature Engineering
- **Temporal:** Day-of-week, month, etc.
- **Competitive:** Price vs competitor mean/min/max
- **Holidays:** (Indian) national holidays - can be updated to any country
- **Lags:** Previous day prices and volumes

## 📈 Results

### Model Performance
- **MAE:** 574.53 
- **RMSE:** 773.51 
- **Profit Uplift:** 13.0% in backtesting

## 🛠️ Development

### Adding New Features
1. **Weather data:** Day type (rainy, sunny, cloudy)
2. **Regional holidays:** State-specific festivals
3. **Economic indicators:** Fuel demand events
4. **Hyperparameter tuning:** Grid search for XGBoost

### Code Quality
- **Type hints:** Implemented for scalability
- **Modular functions:** Easy to extend and maintain
- **Documentation:** Comprehensive docstrings

## 📚 Documentation

- **[summary_document.md](summary_document.md)**: Detailed technical report with methodology, results, and recommendations
- **[notebooks/code.ipynb](notebooks/code.ipynb)**: Complete analysis with visualizations
- **Inline code comments**: Extensive documentation in the notebook

## 🙏 Acknowledgments

- Built with [uv](https://docs.astral.sh/uv/) for fast Python package management
- Uses [XGBoost](https://xgboost.readthedocs.io/) for gradient boosting
- Leverages [SciPy](https://scipy.org/) for optimization
- Incorporates [holidays](https://github.com/dr-prodigy/python-holidays) for Indian holiday data

---

**Note:** This project is for educational and research purposes. Real-world fuel pricing involves additional regulatory, economic, and competitive factors not captured in this model.