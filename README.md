# E-Commerce Pricing & Margin Sensitivity Model (Excel)

An interactive **Excel financial modeling and scenario analysis workbook** built on **11,814 cleaned e-commerce transactions** (12,180 raw rows processed via Power Query). Designed to help decision-makers simulate how unit price, discounts, return rates, COGS, and shipping costs impact monthly net profit, margins, and break-even thresholds.

## Executive Summary

Under the **Base Case** assumptions (**24,321 units/month**, **\$61.54 average unit price**, **6.9% avg discount**, **8.4% return rate**):

* **Gross Revenue:** **\$1,496,778** -> **Net Revenue:** **\$1,276,319** (after -\$102,832 discounts and -$117,627 returns)

* **Gross Profit:** **\$413,114** (**32.4%** gross margin)

* **Net Profit:** **\$398,114** (**31.2%** net profit margin) after \$15,000 fixed costs

* **Contribution Margin / Unit:** **\$16.99**

* **Break-Even Point:** **884 units** (**\$50,666** net revenue)

Across scenarios, monthly net profit swings **4.5x**—from **\$171.8K (17.5% margin)** in the **Worst Case** to **\$772.7K (43.6% margin)** in the **Best Case**.

## Scenario Comparison

| Metric | Worst Case | Base Case | Best Case | 
| ----- | ----- | ----- | ----- | 
| **Total Monthly Units** | 20,673 | 24,321 | 27,969 | 
| **Avg Unit Price (\$)** | \$58.47 | \$61.54 | \$64.62 | 
| **Avg Discount %** | 11.9% | 6.9% | 0.0% | 
| **Return Rate %** | 8.0% | 8.4% | 2.0% | 
| **COGS (% of Price)** | 60.0% | 55.0% | 50.0% | 
| **Shipping Cost / Unit** | \$6.00 | \$4.50 | \$3.50 | 
| **Monthly Fixed Costs** | \$17,000 | \$15,000 | \$15,000 | 
| **Net Revenue** | \$979,967 | \$1,276,319 | \$1,771,212 | 
| **Gross Profit (Margin %)** | \$188,756 (19.3%) | \$413,114 (32.4%) | \$787,714 (44.5%) | 
| **Net Profit (Margin %)** | **\$171,756 (17.5%)** | **\$398,114 (31.2%)** | **\$772,714 (43.6%)** | 
| **Break-Even Units** | 1,862 | 884 | 533 | 

## Visual Highlights

### 1. Monthly Profit Bridge — Base Case

### 2. Net Profit & Margin by Scenario

## Workbook Architecture

The Excel workbook (`Ecommerce_Pricing_Sensitivity_Model.xlsx`) contains **3 structured tabs**:

1. **`Clean_Sales_Data` (11,814 cleaned rows × 13 fields):**

   * Loaded and cleaned from `ecommerce_retail_transactions_raw.csv` (**12,180 raw rows** -> **11,814 clean records**, removing duplicates/invalid entries) using **Power Query**.

   * Standardized mixed date formats (e.g., `2026-04-03`, `10-15-2024`, `17 Jun 2024`), country codes, payment methods, and discount percentages.

2. **`Assumptions`:**

   * **Dynamic Scenario Engine:** `INDEX`/`MATCH` switcher between **Base Case**, **Best Case**, and **Worst Case** inputs.

   * **Price Adjustment Multiplier:** Live percentage price-change slider connected directly to the P&L model.

   * **Monthly P&L Simulation:** Full bridge from Gross Revenue through Discounts, Returns, COGS, Shipping, Fixed Costs, Net Profit, and Contribution Margin per Unit.

   * **Break-Even Formulas:** Dynamic `ROUNDUP(Fixed Costs / CM per Unit, 0)` calculation.

   * **2-Way Sensitivity Table:** Evaluates Net Profit across unit-price (\$50–$75) and monthly volume (18,000–31,000 units) combinations.

3. **`Dashboard`:**

   * Interactive executive view featuring **scenario selector controls**, a **price adjustment scrollbar**, **KPI summary cards**, and a **monthly profit bridge Waterfall chart**.

## Repository Structure

```
excel-pricing-margin-sensitivity/
├── README.md
├── .gitignore
├── Ecommerce_Pricing_Sensitivity_Model.xlsx
├── data/
│   └── ecommerce_retail_transactions_raw.csv
└── charts/
    ├── monthly_profit_bridge.png
    └── scenario_comparison.png

```

## How to Use

1. Download **`Ecommerce_Pricing_Sensitivity_Model.xlsx`** and open it in **Microsoft Excel** (desktop recommended so Power Query, form controls, and the 2-way Data Table calculate interactively).

2. Open the **`Dashboard`** tab and switch between **Base**, **Best**, and **Worst Case** scenarios or drag the **price adjustment scrollbar**.

3. Check the **`Assumptions`** tab to inspect all formulas, P&L calculations, and break-even thresholds.

*(Optional: If you add screenshots of the interactive Excel `Dashboard` tab later, drop them into `charts/` and link them above so viewers on GitHub can preview the native Excel UI without downloading the file.)*

## Tools & Excel Skills Demonstrated

* **Microsoft Excel** — Power Query (ETL & data cleaning), dynamic `INDEX`/`MATCH` scenario modeling, 2-way Data Tables, interactive Form Controls (dropdown & scrollbar), Waterfall chart, Break-Even & P&L modeling