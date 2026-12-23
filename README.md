# Healthcare Data Analysis
Data cleaning and Exploratory Data Analysis (EDA) of a synthetic hospital dataset, using Python in a Jupyter notebook. The project follows the CRISP-DM lifecycle.

## Business Questions
1. **Demand:** Who is being admitted, and how (age, gender, admission type)?
2. **Burden:** Which conditions uses the most bed-days and billings?
3. **Capacity:** Does the admission type affect the length of stay?
4. **Cost:** Do insurers differ in billing for the same condition?
5. **Trends:** How are admissions changing over times?

## Data 
- **Source:** Synthetic healthcare dataset from Kaggle (55,500 records, 15 columns). All names are computer-generated.
- **Privacy:** Patient and Doctor names are excluded from all shared outputs.

## Tools
Python (pandas, NumPy, Matplotlib, seaborn), Jupyter Notebook, VS Code.

## Data Cleaning
- Checked for missing values (none found).
- Standardised name casing, then removed 534 duplicate rows.
- Converted admission and discharge dates to datetime format.
- Created a **Length of Stay** feature (1-30 days).
- Removed 106 rows with negative billing amounts (0.2% of data).
- Rounded billing to 2 decimal places and  tidied hospital names.
- Excluded high-cardinality columns (Hospital, Doctor) from analysis.
- **Final dataset:** 54,860 rows

## Key findings
- All categories are evenly balanced (Conditions ~16.7% each, gender 50/50, admission types and test results ~33% each)
- Average billing differs by less than 3% across conditions and less than 1% across insurers
- Length of stay is ~15.5 days for every admission type
- Billing follows a uniform distribution with no outliers
- Age, billing and length of stay show no  correlation (all near 0)
  
**Conclusion:** The dataset is synthetic with no real-world patterns. It is well suited to practising data skills, but its findings should not inform real healthcare decisions.

## Files
|Files | Description |
|---|---|
`Healthcare Dataset Analysis.ipynb` | Full notebook: cleaning, EDA, charts and findings|
`healthcare_dataset_cleaned.csv` | Cleaned  dataset without personal identifiers|

## Next steps
- Power BI dashboard
- Machine learning model (scikit-learn) to predict test results

## Author
**Mapula  Mokoma**

