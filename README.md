Stroke Prediction Analysis Project Overview

This project explores a stroke prediction dataset using Exploratory Data Analysis (EDA) and unsupervised machine learning techniques. The primary objective is to identify patterns and relationships between patient health indicators and stroke-related risk factors through data visualization and clustering methods.

The analysis focuses on understanding how features such as age, BMI, glucose levels, hypertension, heart disease, smoking status, and marital status may group together within the dataset.

Methods
The project includes:
- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Correlation and distribution visualisations
- K-Means clustering
- DBSCAN clustering
- Cluster evaluation using Silhouette and Davies-Bouldin scores

Technologies Used
- Python
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn
- Jupyter Notebook

Key Findings

- The average BMI within the dataset was 30.4 kg/m², placing the average patient within the obesity classification range.
- The average glucose level of 107.7 mg/dL fell within the pre-diabetic range, suggesting elevated stroke-related health risks across the dataset.
- Patients with hypertension generally showed:
  - Higher BMI
  - Higher glucose levels
  - Older age distributions
- Correlation analysis revealed weak positive relationships between:
  - Age and glucose level
  - BMI and glucose level
- K-Means clustering outperformed DBSCAN in grouping patient profiles within the dataset.
- The optimal K-Means configuration produced 8 clusters with:
  - Silhouette Score: 0.299
  - Davies-Bouldin Index: 1.148
- Scatterplot analysis showed weak separation between clusters, suggesting that patient characteristics overlapped considerably across groups.
- The analysis demonstrated how exploratory data analysis and unsupervised learning techniques can be applied to identify patterns within healthcare datasets.
