# Heart disease risk factors

Which cheap, easy-to-collect patient information could help a clinic decide who to refer for heart disease screening?

Many clinics can't run an exercise stress test or a cholesterol lab test. In this project I looked at how much the cheap information (age, sex, symptoms, blood pressure and a glucose test) tells us about heart disease, and how it compares with stress test results.

Notebook: [heart_disease_risk_factors_.ipynb](heart_disease_risk_factors_.ipynb)

## Data

[Heart Failure Prediction dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction) by fedesoriano (2021) on Kaggle. It has 918 patients from five hospitals in the US and Europe, with 11 clinical features and a HeartDisease column (1 = yes, 0 = no).

## Main findings

- The strongest signals come from the stress test. 85% of patients who had chest pain during exercise had heart disease, against 35% of those who didn't. Patients with heart disease also reached a lower maximum heart rate (median 126 bpm against 150).
- Cheap signals are weaker but still useful. Men had a heart disease rate of 63% against 26% for women, and patients with high fasting blood sugar 79% against 48%.
- Patients with no chest pain had the highest rate of any chest pain group (about 79%). No symptoms doesn't mean low risk.
- Resting blood pressure and cholesterol were only weakly linked to heart disease.

![Heart disease rate by chest pain type](images/chest_pain_rates.png)

## The cholesterol problem

172 patients had cholesterol recorded as 0, which isn't possible. 88% of them had heart disease, so the gaps weren't random. With the zeros left in, heart disease patients seemed to have lower cholesterol than healthy ones (median 217 against 227 mg/dL). After I set the zeros to missing, it flipped to 246 against 231.5. Without that check I'd have reported the wrong result.

![Cholesterol before and after cleaning](images/cholesterol_cleaning.png)

## Limitations

- 55% of the patients had heart disease, far more than in the general population, because they were already suspected cases.
- There are 725 men and only 193 women.
- 30% of heart disease patients have no real cholesterol value.
- The data is from US and European hospitals, so the results may not carry over to clinics in Nigeria.
- These are associations, not causes.

## Tools

Python, pandas, NumPy, seaborn, Matplotlib, Google Colab

## Running the notebook

1. Download `heart.csv` from the Kaggle link above.
2. Open the notebook in Google Colab.
3. Change the file path in the data loading cell to where you saved `heart.csv`, then run all cells.

## Next steps

- Add statistical tests (chi-square and Mann-Whitney U) to each comparison.
- Check whether the gap between men and women holds within age groups.
- Build a logistic regression model to see whether the cheap features together can come close to the stress test.
