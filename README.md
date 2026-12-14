# Retail Inventory Optimization

**Business question:** how much stock should each of 10,000 products carry to minimize total inventory cost, the trade-off between holding too much and running out, without exceeding warehouse capacity?

**Result:** the best solver cut modeled total inventory cost by **32.6% (from $12.0M to $8.1M)**. It shifted stock toward products with high stockout risk and raised average warehouse utilization from **16.7% to 27.1%**.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/suravarjhulasindhura/BigData-and-Optimization/blob/main/6304FinalProj.ipynb)

---

## Problem statement

Retail businesses face a critical balancing act:
- **Overstocking** leads to increased storage costs, capital tied up, and potential waste (especially for perishable goods)
- **Understocking** results in lost sales, customer dissatisfaction, and missed revenue opportunities

This project uses optimization algorithms to find the sweet spot that minimizes total costs while maintaining service levels.

## Why it matters

In the baseline data, **stockouts drove 79.1% of total cost** ($9.5M of $12.0M), while **79.5% of warehouses ran below 30% capacity**. The business was understocking items that sell out and leaving storage idle. Diagnosing that imbalance, and quantifying what fixing it is worth, is the core of the project.

## Data

`inventory_monitoring.csv`: 10,000 product–store records containing:
- **Product ID**: unique identifier for each product
- **Store ID**: store location identifier
- **Stock Levels**: current inventory quantities
- **Supplier Lead Time**: days required to restock
- **Stockout Frequency**: how often items run out
- **Reorder Point**: threshold for triggering new orders
- **Expiry Date**: product expiration dates
- **Warehouse Capacity**: storage limitations
- **Order Fulfillment Time**: days to process orders

## Approach

1. **Cleaning and feature engineering:** derived holding cost, stockout cost, total cost, capacity utilization, and a four-tier stockout-risk category (Low / Medium / High / Critical).
2. **Exploratory and statistical analysis:** correlation analysis, plus hypothesis tests on what drives stockouts (high vs. low stockout products' stock levels, and lead time vs. stockout frequency; neither was significant at α = 0.05).
3. **Optimization model**

   - Decision variable: stock level for each product
   - Objective: `Total Cost = 0.5 × stock + 100 × stockout_freq × exp(−0.002 × (stock − current_stock))`
   - Constraint: `0 ≤ stock ≤ warehouse_capacity`

4. **Solver benchmark:** compared four optimization methods on cost, stock change, and runtime.

## Results

| Method | Total cost | Cost reduction | Runtime |
|---|---|---|---|
| Baseline | $12,005,895 | n/a | n/a |
| **Line search (gradient descent + Armijo backtracking)** | **$8,093,970** | **32.58%** | 0.47 s |
| Stochastic gradient descent (mini-batch) | $9,441,058 | 21.36% | 0.29 s |
| Trust region (`trust-constr`) | $9,635,388 | 19.74% | 80.4 s |
| Conjugate gradient | $12,228,979 | −1.86% (no constraint handling) | 0.14 s |

**Where the stock moved (line search):** Critical-risk products rose 118% (≈505 → 1,101 units on average), High-risk 98%, Medium 61%, and Low-risk only 7%. The optimizer concentrated inventory where stockouts were most expensive.

## Takeaways

- Constraint handling matters more than speed: conjugate gradient was fastest but broke capacity limits and *increased* cost.
- Simple, well-tuned first-order methods (line search) beat a heavier constrained solver on both cost and runtime at this scale.
- The cost function's decay parameter (0.002) is an assumption; in production it would be calibrated from historical sales-loss data.

## Use cases

This methodology can be applied to:
- Retail stores (grocery, electronics, clothing)
- E-commerce warehouses
- Manufacturing supply chains
- Pharmaceutical inventory management
- Any business with inventory challenges

## Tech stack

Python · pandas · NumPy · SciPy (`optimize`) · Matplotlib · Seaborn · Google Colab

## Files

| File | Contents |
|---|---|
| `6304FinalProj.ipynb` | Full analysis: cleaning, EDA, statistical tests, optimization, solver comparison |
| `inventory_monitoring.csv` | Dataset |
| `Final_Report_Optimization.docx` | Written report |
| `INVENTORY OPTIMIZATION FOR RETAIL (1).pdf` | Presentation |

## Run it

```bash
pip install pandas numpy scipy matplotlib seaborn
```

Open `6304FinalProj.ipynb` in Jupyter or Colab, upload `inventory_monitoring.csv` when prompted, and run all cells.

---

*Note: This project was developed as part of a Big Data and Optimization course (M.S. Applied Statistics & Data Science, The University of Texas at Arlington) to demonstrate practical applications of mathematical optimization in real-world business scenarios.*
