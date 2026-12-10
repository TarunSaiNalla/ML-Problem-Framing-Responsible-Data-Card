# ML Problem Framing & Responsible Data Card

Customer churn prediction / retention feasibility

## Deliverables
- `problem_framing_memo.pdf`: decision, target, costs, metrics, gates and fallback.
- `responsible_data_card.pdf`: provenance, schema, consent, fairness, missingness and leakage.
- `baseline_notebook.ipynb`: executed Python notebook, including observed outputs and cost sensitivity.
- `risk_register.csv`: ten open risks with severity, proposed owners, mitigations and closure evidence.
- `customer-churn-training.csv`: unchanged supplied dataset, included for reproducibility.

## Reproduce
Install Python 3, pandas, Jupyter (`pip install pandas notebook`), place the CSV beside the notebook, open Jupyter Notebook and Run All. No network or ML model training required.

## Conclusion
NO-GO for model training/live deployment on this sample. A 14-day inactivity rule identifies 4 of 5 churn cases; the exploratory OR-ticket rule matches 12/12 retrospectively. Neither is independently validated. Costs and operational thresholds are illustrative. Source provenance, consent and timing are unknown. The supplied HTML is a homepage, not a data-card template; a replacement was created. Keep the dataset and outputs private until permissions are established.
