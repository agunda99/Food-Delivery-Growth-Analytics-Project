# Food Delivery Growth Analytics

A beginner-friendly pandas and Jupyter project for learning how to measure food-delivery growth: new customers, order value, repeat behavior, retention cohorts, conversion, marketing cost, promotions, and CRM.

## Get started

1. Open `growth_project.ipynb` in VS Code.
2. In a VS Code terminal, install the small dependency list with `python -m pip install -r requirements.txt`.
3. Select that Python environment as the notebook kernel. (The workspace `.venv` is already available.)
4. Run **Run All** from the top. The notebook downloads the public CSV the first time it runs; an internet connection is needed.
5. Read each question and formula before running its code. Use the interpretation prompts to write down what the chart or table says.

## Important data distinction

The public orders contain customer and order-level information, but no sessions, impressions, clicks, campaign spend, promo codes, discounts, CRM sends, attribution, or profit/cancellation data. The notebook does **not** invent these fields on the public orders. Where useful, it creates small, seeded **synthetic practice data** and the Synthetic results are for learning formulas and charts only; they are not findings about a real food-delivery business.

## Definitions vary

Teams sometimes use the same acronym differently. The notebook defines each KPI before calculating it—for example, CPO here means **marketing spend divided by attributed orders** etc.

### Final self-check

- Can you explain NC, CVR, RPO, CPO, CAC, retention, and ROAS without mixing their denominators?
- Can you explain why the public CSV cannot produce real CVR or campaign ROI?
- Can you distinguish a descriptive comparison from an experiment?
- Did you treat blanks in recent cohort cells as not-yet-observed rather than zero?