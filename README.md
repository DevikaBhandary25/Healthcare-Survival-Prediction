 Healthcare Survival Risk Prediction System

The Healthcare Survival Risk Prediction System is a machine-learning–driven project designed to estimate a patient’s 1-year survival probability using clinical and hospital-based indicators.
The model learns survival patterns from synthetic medical data and provides data-driven survival prediction, risk factor insights, and probability-based output for analytics and decision support.

This project integrates Survival Analysis, Statistical Modelling, and Machine Learning using Python libraries such as Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn, and Lifelines.

Features
1. Synthetic Patient Dataset Generation
- Randomly generates 1200 patient records.
- Includes real-world medical parameters like diabetes, heart disease, and treatment success score.
- Built-in survival logic creates realistic risk variations.

2. Exploratory Data Analysis (EDA)
- Visualizes survival trends based on medical conditions.
- Plots survival rate vs diabetes and heart disease.
-Identifies major impact parameters using coefficient comparison.

3. Kaplan–Meier Survival Estimation
- Calculates survival probability over time.
- Plots real-time survival curve based on hospital stay duration.
- Highlights impact of events (death vs survival) clearly.

4. Machine Learning-Based Survival Prediction
- Logistic Regression trained to classify 1-year survival outcome.
- Converts clinical parameters into probability-based risk output.
- Supports train-test split evaluation and comparison.

5. Performance Metrics
- Accuracy score
- Confusion matrix
- Precision, recall, and F1-score
- ROC curve and AUC score

6. Patient-Wise Survival Probability Export
-Predicts survival probability for every patient in the dataset.
- Saves output into a CSV file for external use or dashboard integration.
- CSV includes model probability as an added column.
