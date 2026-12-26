# Analyzing-Multi-Channel-Ad-Performance
An end-to-end digital marketing analytics project analyzing Google, Meta,and TikTok ads data from a US food &amp; drink e-commerce brand (2022-2023)

Sheets link: 
https://docs.google.com/spreadsheets/d/1rk7k-zrb_hQEslnavdnWH2SnVtkT_UytdK4_1457GIU/edit?usp=sharing

---
## 📌 Business Overview

A US food & drink e-commerce brand advertises on Google, Meta and TikTok every day, but each channel comes with a different cost and brings a different amount of traffic. Without comparing them side by side, it is hard to know where the marketing budget works best and where it is getting too expensive. The point of this project is to find out how ad spend, traffic and sales have trended from 2022 to 2023, which channels are becoming more expensive, and whether spending more on a channel also raises its cost per click. We will use the results to suggest which budget shifts are worth testing, so that the marketing team can use Data-Driven Decision-Making when planning the next budget.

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

-

---

### Recommendations


---

## 🗂️ Project Structure

```


```

---

## 👤 Author

**Darrel Christofer**
*(www.linkedin.com/in/darrel-christofer / christoferdarrel@gmail.com)*
