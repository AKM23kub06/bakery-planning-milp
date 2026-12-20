# Multi Period Bakery Planning — MILP with setup decisions

Operations Research final project, topic A-1 (IITU, group IT3-2305).
Team: Kubaliyeva Arina, Abildayeva Yeldana, Zholdas Anel.

A small Almaty bakery bakes 7 products over 8 days. Every start of a product costs a fixed setup
(oven reprogramming, mixer cleaning, start-up waste), while stock loses freshness. The model finds
the cheapest plan within oven, mixer and labour hours.

## Results

| | Lot for lot | MILP plan |
|---|---|---|
| Setups | 52 | 27 |
| Avoidable cost, ₸ | 219,039 | 150,250 |
| Saved in 8 days, ₸ | | 68,788 |

- MILP optimum 2,206,439 ₸ (solver gap 0%), LP relaxation 36.4% below on avoidable cost
- All 248 constraints verified, objective recomputed independently
- 13 oven hours per day are enough; below 11.65 h no plan exists
- The LP dual misprices an oven hour (912 ₸ vs 74 ₸ by re-solving the MILP)

## Files

- `index.html` — project website (static, deployed on Vercel)
- `notebook/A1_Bakery_Planning_MILP.ipynb` — model, solution and all checks (Python, SciPy HiGHS)
- `slides/A1_Bakery_Planning_Final_Exam.pptx` — exam presentation

## Run the notebook

```bash
pip install numpy pandas matplotlib scipy jupyter
jupyter notebook notebook/A1_Bakery_Planning_MILP.ipynb
```

Demand and recipes are a constructed data set; prices come from public sources listed in the notebook.
