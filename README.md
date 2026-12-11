# Amazon Shoppers, Decoded
**BA777 Business Analytics Toolbox · Team A02 · Boston University Questrom · Fall 2026**

## Overview
Retailers often segment customers by static labels like age, income or location. This project asks whether real purchase behaviour tells a better story about who spends, what they buy and when, and how a retailer can win, keep and grow its best customers.

## Data
[Open e-commerce 1.0](https://doi.org/10.7910/DVN/YGLYDY) (Berke, Calacci & Pentland, 2024): 1.74 million Amazon purchase lines from 5,015 U.S. households, January 2018 to October 2022, linked to a demographic survey of the same households.

## Approach
- Cleaned and modelled the data with SQL in Google BigQuery
- Answered six business questions on income, life events, cross-selling, retention and repeat-purchase cycles
- Built a two-page Tableau dashboard with a household-income filter
- Created an interactive website so stakeholders can explore the findings without Tableau

## Key findings
- **Frequency drives value:** the top 10% of households account for 36.6% of spend, mainly because they order about five times as often, not because their orders are larger.
- **Income sets spend levels for ages 25 to 64:** households earning over $150k spend 2.4x to 3.2x more than those under $25k, but the pattern doesn't hold for ages 18 to 24.
- **First purchases predict return:** 78.6% of households whose first order was pet food ordered again within 30 days, against 64.7% overall.
- **Each category has its own cycle:** median repeat cycles range from 66 days (books, supplements) to 161 days (headphones).
- **Life events reshape baskets:** new parents put 5.89x the share of their spend into baby products.

## Deliverables
- 📓 **Report:** [A02-Amazon-Shoppers-Decoded.ipynb](A02-Amazon-Shoppers-Decoded.ipynb)
- 📊 **Tableau dashboard:** [Page 1: Who Spends, What They Buy, and When](https://us-east-1.online.tableau.com/t/msbafall2026/views/A02AmazonShoppersDecoded-Lens/Page1WhoSpendsWhatTheyBuyandWhen) · [Page 2: How to Win, Keep, and Grow Them](https://us-east-1.online.tableau.com/t/msbafall2026/views/A02AmazonShoppersDecoded-Lens/Page2HowtoWinKeepandGrowThem) (BU sign-in required)
- 🌐 **Website:** [ba777-a02-amazon-shoppers.vercel.app](https://ba777-a02-amazon-shoppers.vercel.app/)

## Tools
Google BigQuery (SQL) · Google Colab · Tableau Cloud · Vercel

## Team
Aqsa Siddique · Carly Barry · Emanuele Borroni · Samarth Karan
