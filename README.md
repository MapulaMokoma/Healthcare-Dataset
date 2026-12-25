# Healthcare Data Analysis
Data cleaning and Exploratory Data Analysis (EDA) of a synthetic hospital dataset, using Python in a Jupyter notebook. The project follows the CRISP-DM lifecycle.

## Business Questions
1. **Demand:** Who is being admitted, and how (age, gender, admission type)?
2. **Burden:** Which conditions use the most bed-days and billing?
3. **Capacity:** Does the admission type affect the length of stay?
4. **Cost:** Do insurers differ in billing for the same condition?
5. **Trends:** How are admissions changing over time?

## Data 
- **Source:** Synthetic healthcare dataset from Kaggle (55,500 records, 15 columns). All names are computer-generated.
- **Privacy:** Patient and Doctor names are excluded from all shared outputs.

## Tools
Python (pandas, NumPy, Matplotlib, seaborn), Jupyter Notebook, VS Code.

## Data Cleaning
- Checked for missing values (none found).
- Standardised name casing, then removed 534 exact duplicate rows.
- Converted admission and discharge dates to datetime format.
- Created a **Length of Stay** feature (1-30 days).
- Removed 106 rows with negative billing amounts (0.2% of data), assumed to be errors.
- Rounded billing to 2 decimal places and tidied hospital names.
- Found and removed 4,956 repeat admissions that matched on every field except age. A standard duplicate check missed these.
- Excluded high-cardinality columns (Hospital, Doctor) from analysis.
- **Final dataset: 49,904 rows** (from 55,500).

## Key findings
1. **Demand:** Admissions are evenly split by gender and admission type. No age group stands out once group size is considered.
2. **Burden:** Bed-days differ by only 2.6% between the highest (Arthritis) and lowest (Obesity) condition.
3. **Capacity:** Admission type has little effect on length of stay (median 15 to 16 days).
4. **Cost:** Insurer billing differs by only 1.2% to 4.1% for the same condition.
5. **Trends:** Admissions were broadly stable at 691 to 911 per month, with full years differing by less than 3%.

![Monthly admissions](q5_trends.png)

## Limitations
The data is synthetic, and the even spread of results reflects this. The findings should not be used for real hospital decisions. The clean dataset covers adults aged 18 to 85.

## Recommendations:
1. **Check for hidden repeat admissions before reporting.** Here, 49,956 near-identical records would have inflated admissions by about 10%.
2. **Give each admission a unique ID,** so repeat entries can be caught when they are recorded.
3. **Repeat the analysis on real hospital data** before making any decisions about resources.

## Files
|Files | Description |
|---|---|
|`Healthcare Dataset Analysis.ipynb`| Full notebook: cleaning, EDA, charts and findings|
|`healthcare_dataset_cleaned.csv`| Cleaned dataset without personal identifiers |
|`q1_demand.png` to `q5_trends.png`| Charts for each business question|


## Next steps
- Power BI dashboard
- Machine learning model (scikit-learn) to predict test results

## Author
**Mapula  Mokoma**

