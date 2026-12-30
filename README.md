<div align="center">

# 🍽️ Zomato Restaurant Data Analysis

### Discover, Dine, Enjoy: what 51,717 Bengaluru restaurant listings reveal

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/daiviksoni2008/ZOMATO-SALES-/blob/main/ZOMATO.ipynb)

</div>

---

## 🎯 Business Problem

Where should a new restaurant open, and what should it serve? This project explores:

- 📍 Which locations have the most restaurants?
- 🍛 Which cuisines are most common?
- ⭐ How are ratings distributed?
- 💰 How are restaurants priced?
- 📲 How common are online ordering and table booking?

## 📊 Key Findings

| Metric | Result |
|---|---|
| 🏪 Listings analysed | **51,717** |
| 📍 Top location | **BTM** (5,124 listings) |
| 🍛 Most common cuisine | **North Indian** (21,085 listings) |
| ☕ Most listed name | **Cafe Coffee Day** (96 listings) |
| 📲 Offer online ordering | **58.9%** |
| 🪑 Offer table booking | **12.5%** |

## 🖼️ Visual Highlights

| Top 10 Locations | Top 15 Cuisines |
|:---:|:---:|
| ![Top locations](images/top-locations.png) | ![Top cuisines](images/top-cuisines.png) |
| **Online Ordering** | **Cost for Two** |
| ![Online ordering](images/online-ordering.png) | ![Cost distribution](images/cost-distribution.png) |

## 📈 Power BI Dashboard

The interactive report [`zomato.pbix`](zomato.pbix) has two pages.

| Page | What's inside |
|---|---|
| **Market Overview** | KPI cards (restaurants, average rating, average cost, votes), rating categories, top cuisines and locations, restaurant types, online order vs rating, top restaurants with 100+ votes |
| **Where To Open** | Competition vs engagement by location, rating by price band, online order and table booking vs rating |

🔎 Filter by **Location**, **Restaurant Type** and **Price Band**.

<!-- Add dashboard screenshots here, e.g. ![Market Overview](images/market-overview.png) -->

## 🔄 Workflow

```mermaid
flowchart LR
    A[Kaggle dataset] --> B[Load with KaggleHub]
    B --> C[Inspect and check data]
    C --> D[Exploratory analysis]
    D --> E[Business insights]
    A -.-> F[Power BI dashboard]
```

## 🚀 Getting Started

**Notebook**

```bash
git clone https://github.com/daiviksoni2008/ZOMATO-SALES-.git
cd ZOMATO-SALES-
pip install pandas numpy matplotlib seaborn kagglehub notebook
jupyter notebook ZOMATO.ipynb
```

Or click **Open in Colab** above. The data comes from [Zomato Bangalore Restaurants on Kaggle](https://www.kaggle.com/datasets/rishikeshkonapure/zomato).

**Dashboard:** open `zomato.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).

## 📁 Project Structure

```
ZOMATO-SALES-/
├── ZOMATO.ipynb     # Exploratory data analysis
├── zomato.pbix      # Power BI dashboard
├── images/          # Charts used in this README
└── README.md
```

## 💡 Recommendations

- Compare demand and competition before choosing a location.
- Use popular cuisines as a guide when planning a menu.
- Consider online ordering to reach more customers.

---

<div align="center">

**Made by [Daivik Soni](https://github.com/daiviksoni2008)**

⭐ Star this repo if you found it useful!

</div>
