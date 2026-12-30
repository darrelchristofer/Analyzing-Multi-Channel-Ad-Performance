# Analyzing Multi-Channel Ad Performance

An end-to-end digital marketing analytics portfolio project analyzing Google, Meta, and TikTok ads data from a US food & drink e-commerce brand (2022 – 2023).

**Tools Used:** Python (pandas, NumPy), Google Sheets

**Methods / Metrics:** Data Cleaning, Data Validation, Year-over-Year Analysis, Channel Performance Analysis, Dashboarding, ROAS, CPA, CPC, CTR, CVR

Sheets link: 
https://docs.google.com/spreadsheets/d/1rk7k-zrb_hQEslnavdnWH2SnVtkT_UytdK4_1457GIU/edit?usp=sharing

---
## 📌 Business Overview

A US food & drink e-commerce brand spent $7.3 million on Google, Meta and TikTok ads in 2022 and 2023. We compare the two years to answer three questions:

1. Did sales grow because the ads got better?
2. Which channels are getting more expensive?
3. When does the ad budget bring the least in return?

The goal is to help the marketing team decide which budget changes to test first.

---

## 🗂️ Dataset

Access through:
[https://mavenanalytics.io/data-playground/global-electronics-retailer](https://figshare.com/articles/dataset/Multi-Region_Marketing_Mix_Modeling_MMM_Dataset_for_Several_eCommerce_Brands/25314841)

---

## 🧹 Before and After Cleaning

To start, we will have to choose a single brand to analyze, because the raw data mixes 93 brand IDs with different products, countries and currencies that cannot be compared directly. We chose a food & drink brand in the US market because it:

- advertises on Google, Meta and TikTok, so we can compare several channels
- has complete daily data for two full years (2022 and 2023)
- uses one currency, US dollars (USD)
- is not affected by the repeated brand IDs found in the raw data

We only use the US rows and leave out the "All Territories" rows, because they are the combined total of every country and would count the same sales twice. This brings the data from 132,759 rows down to 730, where each row is one day.

| | Raw data | Clean data |
|---|---|---|
| **Rows** | 132,759 | 730 |
| **Columns** | 50 | 47 |
| **Brands** | 93 brand IDs | 1 food & drink brand |
| **Territories** | 19, including "All Territories" | US only |
| **Currencies** | 14 | USD only |
| **Period** | July 2019 – June 2024 | January 2022 – December 2023 |
| **One row is** | One brand, in one territory, on one day | One day |

---

## 🖼️ Dashboard Preview

Dashboard Design Before Inputting the Data: 

<img width="856" height="656" alt="image" src="https://github.com/user-attachments/assets/a13db140-77d4-4513-8f4c-a222226c19a4" />



Final Dashboard:

<img width="1098" height="597" alt="image" src="https://github.com/user-attachments/assets/ef23db1b-b7b3-49ba-aeac-497d13187f65" />

Access through:
https://docs.google.com/spreadsheets/d/1rk7k-zrb_hQEslnavdnWH2SnVtkT_UytdK4_1457GIU/edit?usp=sharing

---

### Key Insights

**From the data**
1. **Most raw rows are combined totals.** 63% of the rows (84,032 of 132,759) are "All Territories" rows, so adding them to country rows would count sales twice.
2. **Some sales are repeated.** 9,727 rows carry the same sales data under different brand IDs. The brand we chose is not affected.
3. **Purchases are not split by channel.** We can compare the cost of clicks per channel, but not the sales each channel brings.
4. **Tracking is not always complete.** Non-paid clicks are missing on 91 days in 2022, so we compare the conversion rate from April to December only.

**Overall performance, 2023 vs 2022**

5. **Sales grew mainly because of price.** Net sales grew 29%, but purchases grew only 2.5%. The average price per item rose 20%.
6. **New customers cost more.** Cost per Acquisition (CPA) rose 22% to $51.90, while purchases from new customers grew only 0.5%.
7. **A higher ROAS does not prove better ads.** Return on Ad Spend (ROAS) rose from 2.70x to 2.85x, but higher prices explain much of the sales growth.
8. **Ads were shown more but clicked less often.** Impressions grew 49% and clicks 11%, so the Click-Through Rate (CTR) fell from 1.64% to 1.22%.
9. **Fewer clicks became purchases.** The Conversion Rate (CVR) fell from 1.49% to 1.14% (April to December).

**By channel**

10. **TikTok became the most expensive of the five main channels.** Spend grew 19%, but clicks fell 38% and the Cost per Click (CPC) rose 90% to $1.50.
11. **Performance Max grew the fastest.** Its share of spend rose from 11% to 21%. It has the cheapest clicks of the five ($0.57), but its CPC rose 36%.
12. **Instagram clicks became cheaper.** Clicks grew 91% with 28% more spend, and CPC fell 33% to $1.04.

**By time**

13. **Sales depend more on the year-end.** November and December made up 36% of sales in 2023, up from 27% in 2022.
14. **November 2023 was the costliest month.** CPA reached $66.96, the highest of all 24 months, then fell to $39.75 in December.
15. **Higher spend came with more expensive clicks.** The 12 highest-spend months averaged $0.74 per click, compared with $0.54 in the other 12. The pattern remains without November and December.

---

## ⚠️ Limitations
- Net sales include buyers who did not come from ads.
- Product costs are not in the data, so we cannot calculate profit.
- Performance Max started on 10 February 2022 and Instagram on 17 May 2022, so their 2022 totals do not cover a full year.
- Instagram impressions jumped from 16 to 31 March 2023 (48% of its yearly total). Without those days, its 2023 CTR is 1.02% instead of 0.62%.

---

### Recommendations

| # | What to do | Why | How to check the result |
|---|---|---|---|
| 1 | **Track purchases by channel** before moving large budgets | Purchases are only recorded as one total | CPA and ROAS for each channel |
| 2 | **Set a maximum CPA**, starting from the 2022 average of $42.65 | CPA rose to $51.90 with almost no extra new customers | Monthly CPA stays below the limit |
| 3 | **Do not add TikTok budget yet.** Pause it in some regions and compare sales | Spend rose 19%, but clicks fell 38% | Sales in regions with and without TikTok ads |
| 4 | **Raise Performance Max in small steps only** | Cheapest clicks, but CPC rose 36% as spend grew | CPC and total purchases after each step |
| 5 | **Test a small budget increase on Instagram** | Clicks grew 91% while CPC fell 33% | CPC stays near $1.04 as spend grows |
| 6 | **Review the product and checkout pages** | CVR fell from 1.49% to 1.14% | Monthly CVR |
| 7 | **Compare the November and December ads** before the next year-end | CPA was $66.96 in November and $39.75 in December | November CPA next year |
| 8 | **Report price and number of purchases next to ROAS** | Higher prices can make ads look better than they are | A monthly report with all three numbers |

---

## 🗂️ Project Structure

```
Analyzing Multi-Channel Ad Performance/
├── README.md
├── Data Cleaning_Analyzing Multi-Channel Ad Performance.ipynb   # Data cleaning in Python
├── Conjura_MMM_Data_Cleaned.csv                                 # Clean data, 730 rows
├── cleaning_log.csv                                             # Data issues and actions
└── conjura_mmm_data_dictionary.xlsx                             # Meaning of each column
```

---

## 👤 Author

**Darrel Christofer**
*(www.linkedin.com/in/darrel-christofer / christoferdarrel@gmail.com)*
