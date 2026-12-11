# E-Commerce Sales & Statistical Performance Analysis (2025)

## Project Overview
An end-to-end statistical and exploratory data analysis of **1,000 e-commerce retail orders** across 10 major Indian cities in FY 2025. This project uncovers revenue drivers, category-level performance differences, discount effectiveness, and quantity-to-sales elasticity using descriptive statistics, Single-Factor ANOVA, correlation analysis, and Ordinary Least Squares (OLS) linear regression.

## Dataset Description
The dataset contains **1,000 transaction records** and **18 features**:
- **Order & Logistics:** `Order_ID`, `Order_Date`, `Payment_Method`, `Shipping_Cost`, `Delivery_Days`, `Returned`
- **Customer Demographics:** `Customer_ID`, `Customer_Age`, `Gender`, `City` (Delhi, Mumbai, Bengaluru, Hyderabad, Chennai, Pune, Kolkata, Ahmedabad, Jaipur, Lucknow)
- **Product & Financials:** `Category`, `Product`, `Quantity`, `Unit_Price`, `Discount_%`, `Sales`, `Profit`, `Rating`

## Key Analytical Insights
1. **Overall Sales Distribution:**
   - **Mean Order Value:** ₹2,479.10 | **Median:** ₹1,868.55 | **Std. Dev:** ₹2,157.71
   - **Range:** ₹269.10 to ₹22,617.60 | **IQR:** ₹2,253.95 (Q1: ₹1,065.48, Q3: ₹3,319.43)
2. **Category Performance (Single-Factor ANOVA):**
   - **Result:** `F(4, 995) = 97.10`, `p = 8.83e-70` (Statistically significant difference across category means).
   - **Top Revenue Generators:** Electronics (₹9,68,591.35 total | ₹4,069.71 avg) and Home & Kitchen (₹6,47,371.50 total | ₹3,127.40 avg).
3. **Discount Effectiveness:**
   - **Correlation (`Discount_%` vs. `Sales`):** `r = -0.0558`, indicating higher percentage discounts do not linearly drive higher net order value.
4. **Linear Regression (`Quantity` -> `Sales`):**
   - **Model Fit:** `R² = 0.4944` (`F = 974.80`, `p = 8.22e-150`)
   - **Slope Coefficient:** `1,086.66` (Each additional unit ordered adds ~₹1,086.66 in net sales).

## Tools & Techniques Used
- **Microsoft Excel / Statistical Analysis ToolPak:** Descriptive Statistics, Single-Factor ANOVA, Correlation Matrix, Linear Regression Modeling
- **Data Cleaning & Validation:** Schema verification, outlier detection, and segmented group comparison (Discounted vs. Non-Discounted orders)

## Business Recommendations
- **Bundle Low-Ticket Items:** Leverage the strong quantity-to-sales slope (₹1,086.66/unit) by creating multi-pack bundles in Grocery and Beauty.
- **Restructure Discounting:** Shift away from flat percentage discounts toward minimum-cart-value thresholds to protect profit margins.
- **Targeted Regional Campaigns:** Focus high-ticket Electronics and Home & Kitchen promotions in top-performing metro hubs.

