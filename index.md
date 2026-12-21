## Portfolio

---

### [IS 6813 PBS Utah Major Donor Prediction Project 📊](https://github.com/owen-simon/IS-6813-PBS-Donor-Project.git)

Graduate analytics consulting project (MSBA, University of Utah) conducted in collaboration with PBS Utah to develop a data-driven approach to identifying prospective major donors using synthetic constituent, giving, solicitation, and engagement data.

🏆 **Third Place | Fall 2026 MSBA Case Competition, David Eccles School of Business**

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
- [Certificate of Achievement (PDF)](Certificate_of_Achievement.pdf)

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

Independent data engineering and predictive modeling project focused on developing a comprehensive historical Formula One data repository and forecasting World Constructors' Championship outcomes.

**Overview**

Developed an end-to-end machine learning pipeline to estimate each constructor's preseason probability of winning the Formula One Constructors' Championship using publicly accessible historical performance data. Following the completion of the 2026 season, the repository is undergoing redevelopment to improve historical coverage, data integrity, reproducibility, and predictive capabilities.

**Highlights**
- Collected and integrated historical Formula One performance data from publicly accessible sources
- Engineered constructor, driver, power unit, and historical performance predictors
- Developed a centralized constructor lineage mapping to maintain organizational continuity across changes in ownership, branding, and power unit suppliers
- Designed a leakage-resistant preprocessing pipeline using only information available before each season
- Produced preseason championship probability estimates for every constructor competing in the 2026 season

**Modeling**
- Compared 13 classification algorithms across statistical, tree-based, ensemble, and machine learning approaches
- Implemented expanding-window cross-validation to preserve temporal relationships and minimize the risk of data leakage
- Evaluated models using ROC AUC, Accuracy, Precision, Recall, F1 Score, and Specificity
- Selected Elastic Net as the final model for generating 2026 preseason championship predictions
- Evaluated preseason predictions against the final 2026 Constructors' Championship standings

**Ongoing Repository Redevelopment**
- Expanding historical data collection to encompass all available Formula One seasons, prioritizing official Formula One results
- Developing reusable R web scraping, data cleaning, and validation workflows
- Standardizing historical practice, qualifying, sprint, Grand Prix, fastest lap, and championship results
- Identifying and addressing missing records, inconsistent naming conventions, and historical data quality issues
- Separating historical data collection and processing from model-specific feature engineering
- Expanding the modeling period to include seasons beginning in 1997
- Exploring more detailed representations of technical regulation changes for 2027 preseason predictions


**Extras**
- Reusable data processing and feature engineering workflows using R
- Reproducible Quarto notebooks for data collection, processing, and predictive modeling
- Prediction visualizations comparing preseason forecasts with actual championship standings

---

## Conference Abstracts

Carmichael, C., Bertholf, C., Simon, O., Guidroz, R., Karam, A., Newton, D., & Champagne, C. (2025). A five-week diet and education intervention increased skin carotenoid levels in children: Results from a pilot Veggie Meter® study. Journal of the Academy of Nutrition and Dietetics, 125(10), A104. https://doi.org/10.1016/j.jand.2025.06.376

Carmichael, C., Camel, S., Bertholf, C., Simon, O., & Champagne, C. (2026). Inter-device reliability of the Veggie Meter®: Paving the way for future collaborations. Journal of the Academy of Nutrition and Dietetics, 126(10). https://doi.org/10.1016/j.jand.2026.156694
