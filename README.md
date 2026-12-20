# Superstore Sales Analysis

## About
I analysed 9,994 retail orders (2014–2017) from the Kaggle Superstore
dataset in Google Colab: cleaning with pandas, `groupby()` analysis and
matplotlib charts. The full work is in
[`superstore_sales_analysis.ipynb`](superstore_sales_analysis.ipynb).

Dataset: [Superstore Dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
(not included in this repo — download it from Kaggle and save it as
`Sample_Superstore.csv` next to the notebook).

## Questions
- Which year, region and segment are strongest?
- Which category and sub-category earn or lose money?
- How do discounts affect profit?

## Key findings
- Sales and profit grew over time; **2017** was the strongest year
  ($733K sales, $93K profit).
- **Technology** is the most profitable category (about $145K profit),
  while **Furniture** earns only about $18K despite similar sales.
- **Tables** (-$17.7K), Bookcases and Supplies lose money.
- The **West** region ($108K profit) and **Consumer** segment ($134K
  profit) are the strongest.
- Average profit is positive up to a **20% discount** and negative from
  30%; the worst level is 50% (about -$311 per order).

## Recommendation
Limit discounts to 20% and review pricing for Furniture, especially Tables.

## Tools
Python, pandas, matplotlib, Google Colab
