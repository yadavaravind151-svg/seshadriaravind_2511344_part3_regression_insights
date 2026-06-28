# Model Equations & Specifications

## Overview
This document provides the complete mathematical equations for all regression models, detailed coefficient explanations, and the rationale for the selected final model.

---

## Simple Regression Models

### Model 1: Footfall Only

#### Equation
```
MONTHLY_SALES = 446,410.58 + 35.6780 × FOOTFALL
```

#### Coefficients
| Component | Value | Interpretation |
|-----------|-------|-----------------|
| **Intercept** | $446,410.58 | Base sales when footfall = 0 (theoretical) |
| **Footfall Coefficient** | $35.6780 | Each additional customer generates $35.68 in sales |
| **R-squared** | 0.7364 | Model explains 73.64% of sales variation |

#### Statistical Significance
- **P-value**: < 0.001 (Highly Significant)
- **Standard Error**: 1.1974
- This relationship is statistically robust and reliable

#### Business Interpretation
"Each customer who enters a store generates approximately $35.68 in sales on average. This is the single strongest predictor of monthly sales performance."

---

### Model 2: Marketing Spend Only

#### Equation
```
MONTHLY_SALES = 560,777.35 + 2.1296 × MARKETING_SPEND
```

#### Coefficients
| Component | Value | Interpretation |
|-----------|-------|-----------------|
| **Intercept** | $560,777.35 | Base sales with zero marketing |
| **Marketing Coefficient** | $2.1296 | Each $1 of marketing spend generates $2.13 in additional sales |
| **R-squared** | 0.1673 | Model explains only 16.73% of sales variation |

#### Statistical Significance
- **P-value**: < 0.001 (Significant but weak effect)
- **Standard Error**: 0.2665
- Effect is real but much weaker than footfall

#### Business Interpretation
"Marketing provides positive ROI ($2.13 return per $1 spent), but it's a weaker driver than customer volume. Marketing effectiveness may depend on other factors not captured here."

---

### Model 3: Staff Count Only

#### Equation
```
MONTHLY_SALES = 400,551.47 + 16984.03 × STAFF_COUNT
```

#### Coefficients
| Component | Value | Interpretation |
|-----------|-------|-----------------|
| **Intercept** | $400,551.47 | Baseline sales |
| **Staff Coefficient** | $16,984.03 | Each staff member is associated with $16,984 additional sales |
| **R-squared** | 0.6520 | Model explains 65.20% of sales variation |

#### Statistical Significance
- **P-value**: < 0.001 (Highly Significant)
- **Standard Error**: 695.37

#### Business Interpretation
"Each additional staff member is associated with approximately $16,984 in additional sales. However, this likely reflects that larger stores have both more staff AND higher sales, rather than pure causation."

#### Confounding Note
⚠️ This coefficient is likely inflated because:
- Larger stores tend to have more staff
- Larger stores tend to have more sales
- Staff count proxies for store size/capacity, not just staffing impact

---

### Model 4: Average Discount Percentage

#### Equation
```
MONTHLY_SALES = 697,835.63 + (-138730.45) × AVG_DISCOUNT_PCT
```

#### Coefficients
| Component | Value | Interpretation |
|-----------|-------|-----------------|
| **Intercept** | $697,835.63 | Base sales |
| **Discount Coefficient** | $-138,730.45 | Each additional 1% discount is associated with $-138,730 LOWER sales |
| **R-squared** | 0.0083 | Model explains only 0.83% of sales variation |

#### Statistical Significance
- **P-value**: 0.1856 (NOT statistically significant - p > 0.05)
- This relationship could easily be due to random chance

#### ⚠️ CRITICAL WARNING
**This model should NOT be used for decision-making.** The lack of statistical significance means:
- The relationship is unreliable
- Could be confounded with product mix or store type
- Different discount strategies may work in different contexts
- Simple correlation does not reveal the true effect

---

## Multiple Regression Model (FINAL SELECTED MODEL)

### Model 5: Comprehensive Multi-Factor Model

#### Full Equation
```
MONTHLY_SALES = 371,308.28 
              + 29.8197 × FOOTFALL
              + 1.1442 × MARKETING_SPEND
              + 2193.88 × STAFF_COUNT
              - 12827.34 × REGION_NORTH
              - 24187.48 × REGION_SOUTH
              - 20476.84 × REGION_WEST
```

#### Detailed Coefficient Interpretation

**1. Intercept: $371,308.28**
- Represents baseline sales for a hypothetical store in the East region (reference category)
- Negative value suggests model prediction requires other variables to be meaningful

**2. FOOTFALL: 29.8197**
- **Coefficient**: $29.8197 per customer
- **Interpretation**: When holding marketing spend, staff count, and region constant, each additional customer in footfall is associated with $29.8197 additional monthly sales
- **Effect Size**: This is now LOWER than the simple regression (was $35.68) because it's adjusted for other factors
- **Why Lower?**: The simple regression Model 1 included the "amplification effect" of better marketing and staffing in high-footfall stores. Model 5 isolates the pure customer effect.
- **Significance**: This remains a strong predictor

**3. MARKETING_SPEND: 1.1442**
- **Coefficient**: $1.1442 per $1 spent
- **Interpretation**: Each additional dollar spent on marketing (holding footfall and staff constant) generates $1.1442 in additional sales
- **ROI**: Approximately 1.14:1 return on marketing investment
- **Practical Meaning**: Marketing increases sales, but also likely increases footfall (an indirect effect)

**4. STAFF_COUNT: 2193.88**
- **Coefficient**: $2,193.88 per additional staff member
- **Interpretation**: Each additional staff member (holding footfall constant) is associated with $2,194 additional monthly sales
- **Why Lower than Model 3?**: In Model 5, footfall is held constant. The $2,194 coefficient reflects operational capacity and efficiency gains from better staffing, not the indirect effect of more staff enabling higher footfall.
- **Business Meaning**: Better-staffed stores serve customers more efficiently and effectively

**5. REGION_NORTH: 12827.34**
- **Coefficient**: $12,827.34
- **Reference**: East region (baseline = $0)
- **Interpretation**: North region stores have approximately $12,827 LOWER monthly sales compared to East region stores, when controlling for footfall, marketing, and staffing
- **Implication**: The East region has structural advantages (location, demographics, competition, etc.) not captured elsewhere

**6. REGION_SOUTH: 24187.48**
- **Coefficient**: $24,187.48
- **Reference**: East region
- **Interpretation**: South region underperforms East by approximately $24,187, holding other factors constant
- **Magnitude**: Slightly better than North/West but still significant disadvantage

**7. REGION_WEST: 20476.84**
- **Coefficient**: $20,476.84
- **Reference**: East region
- **Interpretation**: West region has $20,477 lower sales than East, controlling for operational metrics
- **Implication**: Regional differences suggest different competitive, demographic, or market conditions

#### Dummy Variable Explanation

**Why Dummy Variables Are Used**
Region is a categorical variable (cannot use as numerical). We convert it to dummy (0/1) variables:

| Region | Region_North | Region_South | Region_West | Interpretation |
|--------|--------------|--------------|-------------|-----------------|
| East | 0 | 0 | 0 | **Reference category** - baseline for comparison |
| North | 1 | 0 | 0 | This region's effect = Intercept + (12827.34) |
| South | 0 | 1 | 0 | This region's effect = Intercept + (24187.48) |
| West | 0 | 0 | 1 | This region's effect = Intercept + (20476.84) |

**Reference Category Selection: East**
- East region was chosen as the reference because:
  1. It shows the highest sales in the data (most positive)
  2. Makes interpretation intuitive (other regions are "negative relative to East")
  3. Standard practice to use baseline category

**Avoiding Dummy Variable Trap**
- We use only 4 regions with 3 dummy variables
- If we included a 4th dummy (Region_East = 1 if East), we'd have perfect multicollinearity
- The 4th region is "implicitly" represented as the intercept when all dummies = 0

#### Model Statistics

| Metric | Value | Interpretation |
|--------|-------|-----------------|
| **R-squared** | 0.7682 | Model explains 76.82% of sales variation |
| **Adjusted R-squared** | 0.7637 | Accounts for number of variables (slightly lower) |
| **Number of Variables** | 7 | Footfall, Marketing, Staff, 3 Region dummies |
| **Observations** | 320 | 80 stores × 4 months |
| **Residual Std. Error** | ~$45,234 | Average prediction error magnitude |

#### Model Assumptions

1. **Linearity**: Assumes relationships are linear (not curved)
2. **Independence**: Observations are independent (time-series within store might violate)
3. **Homoscedasticity**: Variance of residuals is constant across all values
4. **Normality**: Residuals are approximately normally distributed
5. **No Multicollinearity**: Independent variables are not perfectly correlated with each other

---

## Summary Table of All Models

| Model | Equation | R² | Best For |
|-------|----------|-----|----------|
| Model 1 | Sales = 446,411 + 35.68×Footfall | 0.7364 | Quick assessment |
| Model 2 | Sales = 560,777 + 2.13×Marketing | 0.1673 | Marketing ROI |
| Model 3 | Sales = 400,551 + 16,984×Staff | 0.6520 | Capacity planning |
| Model 4 | Sales = 697,836 + -138730.45×Discount % | 0.0083 | NOT recommended |
| Model 5 | Multi-factor equation above | 0.7682 | **PRIMARY MODEL** |

---

## Why Model 5 is Selected as Final Model

### Comparison vs. Simple Models

| Criterion | Model 1 | Model 5 | Advantage |
|-----------|---------|---------|-----------|
| R-squared | 73.64% | 76.82% | Model 5: +3.18 percentage points |
| Variables | 1 | 7 | Model 5: More complete picture |
| Interpretability | Very Simple | Moderately Complex | Model 1: Simpler, but Model 5: More informative |
| Actionability | Limited | Very High | Model 5: Can drive decisions across multiple dimensions |
| Regional Insights | None | Yes | Model 5: Reveals geographic performance drivers |

### Selection Rationale

**Model 5 is selected because:**

1. **Superior Explanatory Power**: 3.18 percentage points better than best simple model
2. **Minimal Added Complexity**: 7 variables is manageable and interpretable
3. **Addresses Confounding**: Separates footfall effects from marketing and staffing effects
4. **Actionable Across Functions**: Provides guidance for:
   - Marketing teams: Impact of spend
   - Operations: Impact of staffing
   - Store selection: Regional differences
   - Customer acquisition: Footfall importance
5. **All Coefficients Meaningful**: Every variable has clear business interpretation
6. **Includes Context**: Regional differences acknowledge external factors beyond operations

---

## How to Use These Equations

### For Quick Assessment
Use **Model 1 equation** to assess individual store footfall impact:
- Quick mental math of sales impact
- When only footfall data available

### For Operational Planning
Use **Model 5 equation** as the primary decision tool:
- Forecast monthly sales given operational inputs
- Identify regional performance drivers
- Optimize staffing and marketing allocation

### For ROI Analysis
Use **Model 2 or Model 5 marketing coefficients**:
- Evaluate marketing campaign effectiveness
- Set marketing budget allocation across regions

### For Capacity Planning
Use **Model 3 or Model 5 staff coefficients**:
- Determine staffing needs for sales targets
- Evaluate cost/benefit of hiring additional staff
