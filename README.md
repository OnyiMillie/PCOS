# PCOS
The dataset is a clinical PCOS dataset of 999 women with 45 variables covering demographics, lifestyle/symptoms, vital signs, hormones/metabolic labs, ultrasound findings, and a PCOS diagnosis label (Y/N).
The dataset was downloaded from Kaggle https://www.kaggle.com/datasets/prasoonkottarathil/polycystic-ovary-syndrome-pcos and partially cleaned using Excel. 

PCOS Prediction Modeling Analysis
This project applied supervised machine learning and statistical modeling techniques to predict PCOS status (PCOS vs No PCOS) using five clinically relevant predictors:
AMH (ng/mL)
Follicle count (Right ovary)
β-hCG (II)
Skin darkening (Y/N)
Hair growth (Y/N)

                      Data Preparation

The dataset was cleaned by:
Removing missing values
Converting binary variables to factors
Splitting data into stratified 80/20 train–test sets
Scaling numeric predictors for SVM modeling

              Models Developed
1. Logistic Regression (Inference Model)
Estimated adjusted odds ratios (ORs) with 95% confidence intervals
Strong predictors: follicle count, hair growth, skin darkening
Excellent discrimination (AUC ≈ 0.95)
Diagnostics showed low multicollinearity (VIF ~1–2) in the base model
Interaction model tested but not supported (no improvement in AIC or deviance)

2. Decision Tree
Identified threshold-based splits (e.g., follicle count < 9)
Captured non-linear clinical decision rules
Provided interpretable classification pathways
3. Random Forest
Confirmed variable importance hierarchy
Robust to multicollinearity and non-linearity
Strong predictive performance

5. Support Vector Machine (Radial Kernel)
Tuned hyperparameters (cost, gamma)
Excellent classification performance (AUC ≈ 0.95)
Slightly improved sensitivity compared to logistic regression

      Key Findings
Follicle count was the strongest numeric predictor.
Hair growth and skin darkening were powerful clinical indicators.
β-hCG showed no meaningful association.
Logistic regression provided strong interpretability.
SVM and Random Forest provided competitive predictive performance.

      Overall Conclusion

All models demonstrated excellent discrimination (AUC ≈ 0.95).
The logistic regression model is preferred for clinical interpretability, while SVM and Random Forest offer strong predictive alternatives for deployment-focused applications.

