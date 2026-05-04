# Retail Customer Segmentation

A customer analytics project that segments retail customers using transactional loyalty-card data from a convenience store chain. The analysis combines basket-level behaviour, category spending, and line-item purchase data to build customer profiles and recommend marketing actions for the most valuable customer groups.

## Project Overview

This project performs market segmentation on a sample of **3,000 retail customers** observed over a six-month period. The goal is to identify meaningful customer groups based on shopping behaviour, spending patterns, product-category preferences, and visit characteristics.

The final segmentation solution uses clustering to group customers into interpretable segments that can support targeted marketing, customer retention, and store-level decision-making.

## Objectives

- Explore customer transaction data and identify useful behavioural indicators.
- Engineer customer-level features from basket, category, and line-item data.
- Apply preprocessing techniques suitable for skewed retail transaction data.
- Use clustering to create 5 customer segments.
- Build clear statistical summaries and pen portraits for each segment.
- Recommend priority customer groups for marketing action.

## Dataset

The project uses four datasets:

| File                         | Description                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `customers_sample.csv`       | Customer-level summary including visit count, total quantity, average quantity, total spend, and average spend.              |
| `baskets_sample.csv`         | Basket-level transaction records including purchase time, basket quantity, basket spend, and number of categories purchased. |
| `category_spends_sample.csv` | Customer-level spending split across product categories.                                                                     |
| `lineitems_sample.csv`       | Product-level line-item data showing individual basket purchases and item categories.                                        |

## Methodology

The workflow follows these main stages:

1. **Data Loading**
   - Import customer, basket, category-spend, and line-item datasets.
   - Inspect dataset structure, missing values, and basic summary statistics.

2. **Data Cleaning**
   - Convert currency and numeric fields into usable formats.
   - Correct inconsistent or erroneous category-spend values.
   - Prepare timestamps for temporal feature engineering.

3. **Feature Engineering**
   - Create behavioural features such as purchase frequency, total spend, average basket spend, basket quantity, and category diversity.
   - Generate recency-based features from the latest customer purchase date.
   - Create temporal shopping features such as morning, afternoon, evening, and weekend purchase proportions.
   - Convert category spending into proportional preference features.

4. **Preprocessing**
   - Apply winsorisation to reduce the impact of extreme outliers.
   - Use logarithmic transformation for highly skewed magnitude features.
   - Scale features using `RobustScaler`.
   - Reduce dimensionality using Principal Component Analysis (PCA).

5. **Clustering**
   - Apply K-Means clustering.
   - Evaluate cluster choices using inertia and silhouette score.
   - Select a five-cluster solution for interpretability and business usefulness.

6. **Business Interpretation**
   - Profile each segment statistically.
   - Create customer pen portraits.
   - Identify attractive customer groups for marketing recommendations.

## Customer Segments

The final solution identifies five customer segments:

| Segment                    | Description                                                                                                 |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Core Grocery Shoppers      | High-value customers with larger baskets, high category diversity, and strong grocery purchasing behaviour. |
| Tobacco Convenience Buyers | Customers focused on tobacco and convenience-led purchases.                                                 |
| Cashpoint Users            | Customers who frequently use cashpoint services and make smaller convenience purchases.                     |
| Drinks & Tobacco Shoppers  | Customers with moderate spending and strong beverage and tobacco preferences.                               |
| Lottery-Focused Visitors   | A very small segment with strong lottery-related purchasing behaviour.                                      |

## Key Recommendations

- Prioritise **Core Grocery Shoppers** for loyalty rewards, basket-building campaigns, and personalised grocery offers.
- Use checkout and entrance promotions for **Tobacco Convenience Buyers** and **Drinks & Tobacco Shoppers**.
- Target **Cashpoint Users** with impulse-buy offers near cashpoint areas.
- Use lottery-linked promotions for **Lottery-Focused Visitors** to encourage additional purchases.

## Project Structure

```text
retail-customer-segmentation/
├── README.md
├── main.ipynb
├── customers_sample.csv
├── baskets_sample.csv
├── category_spends_sample.csv
├── lineitems_sample.csv
├── report.pdf
└── outputs/
    └── customer_segments.csv
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- PCA
- K-Means Clustering

## How to Run

1. Clone or download this project folder.
2. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

3. Open the notebook:

   ```bash
   jupyter notebook main.ipynb
   ```

4. Run the notebook cells from top to bottom.
5. Review the generated customer segments, charts, and final output CSV file.

## Outputs

The project produces:

- Cleaned and engineered customer-level feature data.
- PCA visualisations of customer clusters.
- Elbow and silhouette score plots for cluster evaluation.
- Segment distribution charts.
- Statistical summaries of each customer segment.
- Final customer-to-segment assignment CSV.
- Business recommendations for targeted marketing.

## Author

**Shreyash Meshram**  
MSc Business Analytics  
University of Nottingham

## Note

This project was developed as part of a customer analytics coursework task. The analysis is intended for educational and portfolio demonstration purposes.
