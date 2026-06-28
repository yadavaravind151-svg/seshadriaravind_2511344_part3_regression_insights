# Residual Analysis

## Overview
Residuals represent the difference between actual sales and predicted sales from our multiple regression model.
- Positive residuals: Model under-predicts actual sales
- Negative residuals: Model over-predicts actual sales

## Summary Statistics
- Mean Residual: $0.00 (should be close to zero)
- Std. Dev of Residuals: $47312.54
- Min Residual: $-145914.26
- Max Residual: $134453.28

## Top 5 Largest Positive Residuals (Under-Predicted)
These stores performed much better than the model predicted:

| Store ID | Actual Sales | Predicted Sales | Residual | Store Type | Region |
|----------|--------------|-----------------|----------|------------|--------|
| STR-1028 | $713,611.16 | $579,157.88 | $134,453.28 | Mall | East |
| STR-1026 | $625,514.04 | $495,569.62 | $129,944.42 | Mall | East |
| STR-1051 | $787,715.51 | $679,722.31 | $107,993.20 | Airport | East |
| STR-1047 | $765,906.95 | $664,112.79 | $101,794.16 | High Street | North |
| STR-1075 | $763,162.45 | $662,002.42 | $101,160.03 | High Street | West |

## Top 5 Largest Negative Residuals (Over-Predicted)
These stores performed worse than the model predicted:

| Store ID | Actual Sales | Predicted Sales | Residual | Store Type | Region |
|----------|--------------|-----------------|----------|------------|--------|
| STR-1012 | $595,467.60 | $741,381.86 | $-145,914.26 | Residential | West |
| STR-1009 | $641,865.03 | $773,847.53 | $-131,982.50 | Residential | North |
| STR-1017 | $685,379.08 | $813,554.27 | $-128,175.19 | High Street | West |
| STR-1035 | $633,638.03 | $756,195.99 | $-122,557.96 | Residential | South |
| STR-1077 | $538,376.00 | $656,471.70 | $-118,095.70 | Residential | South |

## Business Interpretation

### Under-Predicted Stores (Positive Residuals)
These stores are outperforming expectations based on footfall, marketing spend, and staff count alone.

**Possible Explanations:**
- Strong local brand recognition not captured in the model
- Exceptional staff performance and customer service
- Premium location benefits beyond competitor distance
- Successful local marketing initiatives
- Community loyalty and repeat customer base

**Business Action:** Investigate best practices at these stores and replicate them.

### Over-Predicted Stores (Negative Residuals)
These stores are underperforming expectations given their operational metrics.

**Possible Explanations:**
- Staff quality issues despite adequate count
- Local economic downturn not captured in data
- Store layout or merchandising challenges
- Poor customer experience despite high footfall
- Operational inefficiencies

**Business Action:** Conduct operational audits to identify improvement opportunities.

## Model Limitations

### What the Model Captures Well
- Strong relationship with footfall (customer volume)
- Impact of marketing spend and staff allocation
- Regional differences in sales performance

### What the Model May Not Capture
1. **Quality Factors:** Staff skill, product quality, customer service training
2. **Temporal Factors:** Seasonal trends, holiday timing differences
3. **Local Factors:** Local competition intensity, demographics, economic conditions
4. **Customer Experience:** Store layout, cleanliness, checkout efficiency
5. **Product Mix:** Product selection, inventory composition
6. **External Factors:** Weather, traffic patterns, economic conditions

## Residual Pattern Analysis by Store Type

Analyzing which store types have larger residuals:
- Airport: Often have predictable sales based on footfall
- Mall: May have shopping center effects not captured
- High Street: More dependent on local factors
- Residential: Community reputation matters more

## Conclusion
The residuals suggest our model captures the primary operational drivers (footfall, marketing, staff) but misses important qualitative and local factors. The model is most reliable for stores with moderate residuals and less reliable for the extremes.
