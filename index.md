## Portfolio

---

### [IS 6813 PBS Utah Major Donor Prediction Project 📊](https://github.com/owen-simon/IS-6813-PBS-Donor-Project.git)

Graduate analytics consulting project (MSBA, University of Utah) conducted in collaboration with PBS Utah to develop a data-driven approach to identifying prospective major donors using synthetic constituent, giving, solicitation, and engagement data.

**Overview**

Developed a predictive modeling framework as part of a four-person analytics team to identify current donors most likely to reach the $1,200 annual major donor threshold in the following fiscal year.

**Highlights**

- Conducted exploratory data analysis across multiple relational datasets to identify data quality concerns and feature engineering opportunities
- Evaluated alternative prospect populations, reducing the eligible prospect pool by 79.2% while retaining 91.3% of major donor conversions in the synthetic historical data
- Improved benchmark mean average precision by 58.3% through prospect population selection
- Engineered 23 solicitation predictors at the constituent-year level using Python
- Used SQL and DuckDB for large-scale data integration, aggregation, and processing

**Modeling**

- Evaluated the incremental predictive value of solicitation features beyond benchmark historical giving predictors
- Compared five classification algorithms across five predictor configurations as a team
- Implemented chronological validation to preserve temporal relationships and minimize the risk of data leakage
- Selected average precision as the primary evaluation metric to address class imbalance and align with fundraising objectives
- Selected Elastic Net with all predictors as the final group model, achieving a validation average precision of 0.2961
- Captured 55 of 80 major donor conversions (68.75%) within the top 1.52% of ranked prospects in the synthetic validation data

**Extras**

- Individual exploratory data analysis and predictive modeling notebooks
- Group predictive modeling notebooks
- Reusable Python solicitation feature engineering pipeline
- Reproducible R, SQL, DuckDB, and Quarto workflows
- Final presentation and actionable fundraising recommendations delivered to PBS Utah

---

### [IS 6850 Home Credit Default Risk Project 🏡](https://github.com/owen-simon/IS-6850-home-credit-project) 

Graduate capstone practice project (MSBA, University of Utah) using data from the Kaggle [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk) competition.

**Overview**

Developed an end-to-end credit default prediction pipeline by cleaning, integrating, and engineering features across multiple relational datasets to support risk-based lending decisions.

**Highlights**

- Engineered client-level features from application, bureau, POS, credit card, installment, and prior loan data
- Implemented data cleaning, anomaly detection, and missing value handling strategies
- Maintained strict separation between training and test data to prevent data leakage
- Developed reusable, modular R functions for data processing and feature engineering

**Modeling**

- Compared Logistic Regression, LASSO, and Random Forest using cross-validated ROC AUC
- Selected LASSO based on predictive performance and interpretability
- Performed classification threshold optimization to inform loan approval decisions and profitability strategies

**Extras**

- Model card documenting performance, fairness, and deployment considerations
- Reproducible Quarto notebooks and rendered HTML reports

---

### [Formula One Constructor Championship Predictions 🏎️](https://github.com/owen-simon/Formula-1-Constructor-Repository.git)

Predictive modeling project forecasting Formula One Constructors' Championship winners using historical race results, team characteristics, driver performance, and engineered competitive metrics.

**Overview**
Developed a machine learning pipeline to estimate each constructor's preseason probability of winning the Formula One Constructors' Championship using historical data from the 2000 through 2025 seasons.

**Highlights**
- Engineered team, driver, engine, and historical performance features from multiple Formula One seasons
- Designed a leakage resistant preprocessing pipeline using only information available before each season
- Implemented expanding window cross validation to preserve the chronological nature of the data
- Produced preseason championship probability estimates for every constructor

**Modeling**
- Compared Logistic Regression, Decision Trees, Bagging, Random Forest, Gradient Boosting, AdaBoost, Ridge, LASSO, Elastic Net, Naive Bayes, KNN, Neural Networks, and Support Vector Machines
- Evaluated models using ROC AUC, Accuracy, Precision, Recall, F1 Score, and Specificity
- Selected a Radial Support Vector Machine as the final model based on cross-validated performance

**Extras**
- Comprehensive feature engineering and modeling documentation
- Prediction visualizations comparing preseason forecasts with the 2026 championship standings
- Fully reproducible R workflow and project documentation

---

## Conference Abstracts

Carmichael, C., Bertholf, C., Simon, O., Guidroz, R., Karam, A., Newton, D., & Champagne, C. (2025). A five-week diet and education intervention increased skin carotenoid levels in children: Results from a pilot Veggie Meter® study. Journal of the Academy of Nutrition and Dietetics, 125(10), A104. https://doi.org/10.1016/j.jand.2025.06.376

Carmichael, C., Camel, S., Bertholf, C., Simon, O., & Champagne, C. (2026). Inter-device reliability of the Veggie Meter®: Paving the way for future collaborations. Journal of the Academy of Nutrition and Dietetics, 126(10). https://doi.org/10.1016/j.jand.2026.156694
