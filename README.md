# Bank Customer Churn Dashboard (Power BI)

An interactive Power BI dashboard that analyzes why **10,000 bank customers** across **France, Germany and Spain** leave the bank, and which customers are most at risk.

## Demo

https://github.com/user-attachments/assets/264401e0-a408-4451-895c-b1cfc9ceb7ae

## Key Findings

- Overall churn rate is **20.4%** (2,037 of 10,000 customers)
- **Germany** churns at **32.4%**, double France (16.2%) and Spain (16.7%)
- Customers aged **50-59** churn at **56.0%**, while customers under 40 stay below 11%
- Customers with **2 products** churn only **7.6%**, but with 3-4 products it jumps to **83%-100%**
- **Inactive** members churn at **26.9%** vs **14.3%** for active members
- **Female** customers churn at **25.1%** vs **16.5%** for male
- Churned customers hold a higher average balance in every age group
- Credit score, salary, tenure and credit card ownership have little effect on churn

## Recommendations

- Launch a retention campaign for Germany
- Offer targeted deals to customers aged 40+, especially 50-59
- Re-engage inactive members with personalised offers
- Move customers towards 2 products and review the 3-4 product bundles
- Prioritise inactive customers aged 40+ with only 1 product (1,105 customers, about 61% churn)

## Dashboard Pages

| Page | What it shows |
|---|---|
| Overview | KPI cards, churn by country, age group and number of products, active vs inactive members |
| Profile & Finance | Churn by gender, balance group and credit score band, salary and balance comparison |
| Engagement & Risk | Churn by tenure and card status, country x age heatmap, key influencers, high-risk customer list |
| Key Takeaways | Summary of findings and recommendations |

Slicers for **Country, Gender, Age Group and Member Status** filter every visual on all pages.

## Tools Used

- **Power BI Desktop**
- **Power Query** (conditional columns: age group, balance group, credit score band, tenure group, member status)
- **DAX** (Total Customers, Churned Customers, Churn Rate, Active Members and more)
- **Key Influencers** visual, conditional formatting, page navigation, bookmarks and reset button

## Files in This Repository

- `Customer_Churn_Dashboard.pbix` - the Power BI dashboard (open with Power BI Desktop)
- `Bank_Customer_Churn_Dashboard.pdf` - all pages as a PDF
- `Churn_Dashboard_Demo.mp4` - short demo video

## Notes

- Data: 10,000 bank customers (France, Germany, Spain). The raw data file is not included in this repository.
- Some groups are small (for example, customers with a balance below 50K), so their churn rates should be read with caution.

## About Me

**Mehwish Noreen** - Data Analyst in training (Excel, SQL, Python, Power BI)

Connect with me on LinkedIn: https://www.linkedin.com/in/mehwish-noreen-1ba5bb291/
