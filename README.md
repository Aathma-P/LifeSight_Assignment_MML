# Marketing Mix Modeling (MMM) with Mediation Analysis

## Project Overview

This project implements a comprehensive Marketing Mix Modeling framework with explicit treatment of Google spend as a mediator between social/display channels and revenue. The analysis follows causal inference best practices and provides actionable insights for marketing optimization.

## 🎯 Objectives

- Build interpretable models explaining revenue as a function of marketing inputs
- Implement proper mediation analysis for Google spend
- Provide actionable ROAS calculations and budget recommendations
- Address time-series dependencies and avoid data leakage

## 📊 Dataset

**File**: `Assessment 2 - MMM Weekly.csv`
- **Period**: 2-year weekly data (104 observations)
- **Variables**: 
  - Paid media: Facebook, Google, TikTok, Instagram, Snapchat spend
  - Direct response: Email sends, SMS sends
  - Context: Price, promotions, social followers
  - Outcome: Weekly revenue

## 🔬 Methodology

### 1. Causal Framework
- **Mediation Assumption**: Social/Display → Google Spend → Revenue
- **Two-stage modeling** approach to capture mediated effects
- **Bootstrap confidence intervals** for indirect effect estimation

### 2. Advanced Feature Engineering
- **Adstock transformations** with exponential decay
- **Saturation curves** (Hill transformation) for diminishing returns
- **Interaction terms** between channels
- **Time-series features** (lags, rolling averages)

### 3. Model Selection
- **Regularized regression** (Ridge/Lasso) for interpretability
- **Random Forest** for robustness checks
- **Time-series cross-validation** to prevent look-ahead bias

## 🚀 Quick Start

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy
```

### Running the Analysis
1. Open `MMM_Mediation_Modeling.ipynb` in Jupyter
2. Run all cells sequentially
3. Review outputs and visualizations

## 📈 Key Results

### Model Performance
- **Baseline R²**: 0.12 (simple features)
- **Enhanced R²**: Improved with adstock/saturation features
- **Cross-validation**: Time-series split prevents overfitting

### Channel Insights
| Channel | Coefficient | ROAS | Recommendation |
|---------|-------------|------|----------------|
| SMS | +9,688 | Highest | Increase investment |
| Email | +782 | Medium | Maintain/optimize |
| Google | -718 | Variable | Coordinate with social |
| Price | -7,147 | N/A | Consider reductions |

### Mediation Effects
- **Indirect Effect**: Social → Google → Revenue pathway quantified
- **Confidence Intervals**: Bootstrap-based significance testing
- **Strategic Implication**: Coordinate social and search campaigns

## 📋 Project Structure

```
├── MMM_Mediation_Modeling.ipynb    # Main analysis notebook
├── Assessment 2 - MMM Weekly.csv   # Data file
├── README.md                       # This file
└── requirements.txt               # Dependencies (if created)
```

## 🔍 Detailed Analysis Sections

1. **Data Exploration**: Time series visualization, missing value analysis
2. **Feature Engineering**: Lags, rolling averages, transformations
3. **Seasonality Handling**: STL decomposition
4. **Mediation Setup**: Two-stage model structure
5. **Advanced Features**: Adstock, saturation, interactions
6. **Model Training**: Ridge/Lasso with hyperparameter tuning
7. **Validation**: Time-series CV, residual analysis
8. **Business Insights**: ROAS calculations, recommendations

## ⚠️ Limitations & Considerations

### Model Limitations
- **R² Performance**: Baseline model shows room for improvement
- **External Factors**: Weather, competition, economic conditions not included
- **Attribution Window**: Fixed decay rates may not capture all dynamics

### Data Considerations
- **Zero Spend Periods**: Handled with log+1 transformations
- **Outliers**: Revenue spikes may require additional investigation
- **Measurement**: Assumes consistent tracking across channels

### Causal Assumptions
- **Mediation**: Google as sole mediator may oversimplify
- **Confounders**: Unmeasured variables could bias estimates
- **Temporal Order**: Weekly aggregation may miss intra-week dynamics

## 📊 Validation Framework

### Time-Series Cross-Validation
- **No Look-Ahead**: Training only on past data
- **Expanding Window**: Accounts for temporal dependencies
- **Blocked Splits**: Prevents data leakage

### Robustness Checks
- **Multiple Models**: Ridge, Lasso, Random Forest comparison
- **Bootstrap Intervals**: Uncertainty quantification
- **Sensitivity Analysis**: Price and promotion scenario testing

## 🎯 Business Recommendations

### Immediate Actions (30 days)
1. **Increase SMS budget** (highest coefficient)
2. **Review promotion strategy** (negative coefficients)
3. **Test price reductions** (strong negative elasticity)

### Medium-term Strategy (3-6 months)
1. **Reallocate budgets** based on ROAS analysis
2. **Coordinate social-search campaigns** (mediation effect)
3. **Implement advanced attribution** with external factors

### Long-term Initiatives (6+ months)
1. **Build automated optimization** system
2. **Incrementality testing** program
3. **Real-time budget allocation** based on performance

## 📚 References & Further Reading

- **Mediation Analysis**: Baron & Kenny (1986), Hayes (2017)
- **Marketing Mix Modeling**: Chan & Perry (2017)
- **Adstock Modeling**: Broadbent (1979)
- **Time-Series CV**: Hyndman & Athanasopoulos (2018)

## 🤝 Contributing

For improvements or questions:
1. Review the methodology section
2. Test proposed changes on holdout period
3. Validate business impact before implementation

## 📧 Contact

For questions about methodology or implementation, please refer to the detailed documentation in the notebook.

---

**Note**: This analysis provides directional insights for marketing optimization. Always validate findings through controlled experiments before making significant budget changes.