<div align="center">

# ☕ Coffee Shop Customer Analysis

### ✨ Who are the regulars, and what really drives a coffee chain's revenue?

![Python](https://img.shields.io/badge/Python-B9D9EB?style=for-the-badge&logo=python&logoColor=243B53)
![pandas](https://img.shields.io/badge/pandas-E8DDF5?style=for-the-badge&logo=pandas&logoColor=150458)
![Matplotlib](https://img.shields.io/badge/Matplotlib-F9E6AC?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-FADADD?style=for-the-badge&logo=jupyter&logoColor=333333)

**Gonzaga University · Team project**

[📊 See the results](#-a-look-at-the-results) · [📓 Notebook](Coffee_Shop_Customer_Analysis.ipynb) · [🚀 Open in Colab](https://colab.research.google.com/github/thule3002/coffee-shop-customer-analysis/blob/main/Coffee_Shop_Customer_Analysis.ipynb) · [📂 Data](data/) · [🌐 Case study](https://vuanhthule.com/project-coffee-shop.html)

</div>

---

## 🌷 A little about this project

A regional coffee shop chain wanted to understand its customers so it could improve **marketing, customer engagement, and store operations**. As junior data analysts, our team explored data on **1,000 customers in 8 U.S. cities**: age, gender, city, average spend per visit, and visits per month.

We answered **15 business questions** in pandas across four areas (demographics, spending, visit frequency, and combined behavior), then wrote a short business summary with recommendations.

## ✨ Project at a glance

| 👥 Customers | 🏙️ Cities | 🔁 Visits a month | 🧾 Average ticket | 💰 Monthly spend per customer |
| :---: | :---: | :---: | :---: | :---: |
| **1,000** | **8** | **5.91** | **$12.10** | **$71.56** |

The key metric we built:

```
Monthly spend per customer = average spend per visit × visits per month
```

## 📊 A look at the results

<div align="center">

<img src="assets/coffee-visits.svg" alt="Average monthly spend per customer rises from $20 for 0 to 2 visits to $118 for 9 or more visits" width="750">

*Monthly spend climbs with visits, while the average ticket stays near $12.*

</div>

### 💡 The big finding: frequency beats ticket size
- Customers spend about **$12 a visit** no matter how often they come. Visits and ticket size are basically unrelated (**correlation 0.01**).
- Monthly spend tracks visits closely (**correlation 0.83**). Regulars who come **9+ times a month** are worth about **$118**, six times an occasional visitor.
- The base is broad and balanced: **52% men, 48% women**, average age **44**, and **58%** of customers are 40 or older.

<div align="center">

<img src="assets/coffee-locations.svg" alt="Monthly spend per customer in eight cities, led by Los Angeles, Boston, and San Francisco" width="750">

*Monthly spend per customer in each city, with visits and average ticket.*

</div>

| City view | 🏆 Leader | Value |
| --- | --- | :---: |
| Most customers | Seattle | 137 |
| Most visits a month | Los Angeles | 6.27 |
| Highest average ticket | Denver, San Francisco | $12.26 |
| **Highest monthly spend** | **Los Angeles** | **$75.63** |
| Lowest monthly spend | New York | $66.36 |

Seattle has the most customers but ranks sixth on monthly spend because its customers visit less often. Austin and New York trail for the same reason.

### 🎯 Our recommendations

| Idea | Why |
| --- | --- |
| 📱 **Reward visits, not just purchases** | A digital punch card or app rewards can turn occasional customers into weekly regulars |
| 📍 **Go local in low-frequency cities** | Seattle, Austin, and New York have customers but fewer return visits |
| 🥐 **Upsell with low-friction add-ons** | Small discounted add-ons can lift the $12 ticket without discouraging visits |
| 💗 **Keep the 40+ core happy** | Customers 40 and over are 58% of the base and 59% of monthly revenue |

## 🪄 How it works

| Step | What happens |
| --- | --- |
| 📥 **Load** | Read the 1,000-row customer file into pandas and check columns and ranges |
| 👥 **Profile** | Chart age, gender, and city, and compare average age by city |
| 🧾 **Spend** | Compare average spend by gender, city, and age group (`groupby`, `pd.cut`) |
| 🔁 **Visits** | Measure visit frequency by city and plot visits against spend per visit |
| ➕ **Combine** | Build monthly spend per customer and rank cities, segments, and the most loyal regulars |
| 📝 **Recommend** | Turn the patterns into a business summary for regional managers |

## 📁 Explore the materials

| File | What's inside |
| --- | --- |
| [📓 Notebook](Coffee_Shop_Customer_Analysis.ipynb) | All 15 questions, charts, interpretations, and the business summary |
| [📂 Customer data](data/customer_demographics_1000.csv) | The 1,000-customer dataset used in the case |
| [🏙️ City summary](data/city_summary.csv) | Customers, age, ticket, visits, and monthly spend for each city |
| [🔁 Visit bands](data/visit_frequency_bands.csv) | Ticket and monthly spend by visits per month, with share of revenue |
| [🖼️ Charts](assets/) | The two charts above |

## 🌱 What I learned

The most useful number wasn't in the dataset. Multiplying ticket size by visits showed that loyalty, not bigger orders, drives revenue. I also practiced turning pandas output into a summary a manager could actually act on.

## 🔍 A note on limitations

The data is a single snapshot, so it shows patterns, not causes. There is no product, time-of-day, or cost data, so we can talk about revenue but not profit. Differences between cities are small (about $9 a month), so they should be tested before big budget decisions.

---

<div align="center">

**Built with curiosity, pandas, and a lot of coffee. 💗**

*Team project with four classmates · Gonzaga University*

[Personal Finance Health Checker](https://github.com/thule3002/personal-finance-health-checker) · [Spokane Housing Market Analysis](https://github.com/thule3002/spokane-housing-market-analysis) · [Enigma 2.0 Portfolio](https://github.com/thule3002/enigma-portfolio-optimization) · [Costco WACC](https://github.com/thule3002/costco-wacc-analysis) · [Charles Book Club](https://github.com/thule3002/charles-book-club-classification) · [Back to my GitHub](https://github.com/thule3002)

</div>
