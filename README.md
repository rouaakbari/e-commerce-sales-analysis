# E-Commerce Sales & Customer Behavior Analysis

## 📊 Project Overview
Analyzed an e-commerce transactional dataset containing 541,909 initial records. The project involved rigorous data cleaning, exploratory data analysis (EDA), and statistical testing using Python to uncover key insights regarding geographic profitability, seasonality, and customer behavior. The final clean dataset consisted of 392,692 valid transactions.

## 🛠️ Tools Used
*   **Python (pandas, NumPy):** Data cleaning (handling missing values, removing duplicates/returns) and feature engineering (creating a `TotalRevenue` column).
*   **Statistics (SciPy, scikit-learn):** Descriptive statistics, correlation analysis, Mann-Whitney U hypothesis testing, and Linear Regression.

## 💡 Key Insights
*   **Geographic Concentration vs. Value:** The UK is the dominant market (£7.28M), but international markets have a significantly higher Average Order Value (AOV). For example, Singapore (£3,039) and the Netherlands (£3,036) vastly outpace the UK's AOV of £437.
*   **Seasonality:** Revenue peaks sharply in November (£1.15M) and drops significantly in February (£0.44M), highlighting a strong holiday shopping cycle.
*   **Product Profitability:** The top revenue-generating products are decorative and party items, led by "PAPER CRAFT, LITTLE BIRDIE" (£168K).

## 📈 Statistical Analysis
*   **Hypothesis Testing:** A Mann-Whitney U test revealed that UK customers spend less per transaction (£20.86) compared to non-UK customers (£36.84).
*   **Linear Regression:** An R² of 0.836 confirmed that order quantity strongly explains the variance in total revenue (each additional unit adds ~£1.58 in revenue).

## 🎯 Business Recommendations
*   **Inventory:** Stock up on top-selling decorative items by September to prepare for the Q4 peak.
*   **International Expansion:** Launch bulk-purchase discounts in high-AOV regions (Netherlands, Singapore, Australia) to maximize spending.
*   **Customer Retention:** Implement a VIP loyalty program for top-tier spenders.
*   **Operations:** Investigate the 8,872 negative quantity transactions (returns/cancellations) to identify quality issues.
*   📄 **[Click here to view the full PDF Report](YOUR_PDF_FILE_NAME.pdf)**
