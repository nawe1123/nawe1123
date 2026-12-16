# Nahuel Goitea

Physics and Data Science student at the University of Buenos Aires (UBA) and YPF Foundation scholar (2025–2026). I build machine learning models and the data pipelines behind them, and I'm interested in energy, where data and physics meet.

## Now

**Data and Integrations Analyst at Hierros SL**, a steel and building-materials distributor:

- Analytics database in PostgreSQL, fed from the ERP (Odoo) and ad platforms with Python.
- A single customer identity across three generations of business systems.
- Models that estimate which customers will buy again and which quotes will turn into sales.
- Sales and finance dashboards in Grafana.

## Projects

### [Customer Repurchase](https://github.com/nawe1123/customer-repurchase)
Estimates which B2B customers will buy again in the next 90 days. Features use only past information, validation is time-based, and every result is compared with a simple recency rule. On synthetic data, 80% of the top-scored 10% buy again, against 67% with the simple rule. Includes an API, a web app, tests and CI.

`Python` `scikit-learn` `FastAPI` `Streamlit` `Docker`

### [Customer Entity Resolution](https://github.com/nawe1123/customer-entity-resolution)
Decides which records from three business systems are the same customer, when merging two different customers costs more than leaving one split. Rules against models, with precision-based thresholds, a review queue and domain rules. On synthetic data the model joins 46% of the links with 0.4 wrong merges per world, against 38% and 0 for the rules. On public fuel-station data from Argentina's Energy Secretariat (tax id hidden) it cuts wrong merges from 4.0 to 1.7 compared with the rule.

`Python` `scikit-learn` `RapidFuzz`

### [Odoo Picking Station](https://github.com/nawe1123/odoo-picking-station)
Warehouse screen for Odoo deliveries, in daily use at a real warehouse. It prints picking sheets and writes every step back to Odoo through a whitelist that cannot validate, cancel or touch stock. It keeps working offline with a queue and updates remotely with signed versions that roll back on their own. Demo against an in-memory Odoo, 23 tests, CI.

`Python` `Odoo` `SQLite` `Linux`

### [Monte Carlo Simulation of YPF Stock](https://github.com/nawe1123/simulacion-montecarlo-ypf)
Geometric Brownian Motion fitted on 2022–2024 prices and checked against what happened next. Projecting the historical trend failed, and the notebook shows why. The daily 95% VaR held up over 500 trading days: 25 breaches, 25 expected.

`Python` `SQL` `SciPy`

### [Heart Disease Risk Prediction](https://github.com/nawe1123/heart-disease-prediction-app)
Web app with a logistic regression model. The decision threshold is lowered to miss fewer cases: 93% recall and 84% precision on 184 test cases.

`Python` `scikit-learn` `Flask`

### University work
- [EdR](https://github.com/nawe1123/Edr-Algorithms-UBA): formal specification and Java implementation of an exam management system, with a custom min-heap.
- [Battleship](https://github.com/nawe1123/Battleship-Python-UBA): game in Python with a Tkinter interface and unit tests.

## Tools

- **Machine learning and statistics:** scikit-learn, time-based validation, calibration, Monte Carlo simulation
- **Data:** Python (pandas, NumPy), SQL, PostgreSQL, Grafana, Odoo
- **Development:** Git, Linux, Docker, FastAPI, Streamlit, Flask, Java

## Contact

[LinkedIn](https://www.linkedin.com/in/nahuel-goitea/) · [goiteana20@gmail.com](mailto:goiteana20@gmail.com)
