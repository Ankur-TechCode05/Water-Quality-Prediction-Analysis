# Water Quality Prediction and Analysis
### VOIS–Edunet Foundation | AICTE Internship Project | Batch 2 (2026–2027)

## 1. Project Overview

Water quality is an important factor in protecting public health. Contaminated drinking water can cause several health problems, making water quality assessment essential.

This project, **Water Quality Prediction and Analysis**, is developed as part of the VOIS–Edunet Foundation AICTE Internship Programme (Batch 2, 2026–2027).

The project uses Python, Data Analysis, and Machine Learning techniques to analyze water quality parameters and predict whether a water sample is potable (suitable for drinking) or non-potable.

Multiple Machine Learning classification algorithms are trained and evaluated to compare their performance in predicting water potability.

## 2. Project Objectives

- Understand and analyze a real-world water quality dataset.
- Perform data cleaning and preprocessing.
- Handle missing values in the dataset.
- Conduct Exploratory Data Analysis (EDA).
- Identify relationships between water quality parameters.
- Build and train Machine Learning classification models.
- Evaluate and compare different models.
- Identify important features influencing water potability.
- Generate predictions for sample water quality measurements.
- Save trained models for future use.

## 3. Dataset Description

The project uses the `water_potability.csv` dataset.

**Dataset Information:**
- Total records: 3,276
- Total columns: 10
- Input features: 9
- Target variable: 1

### Input Features

| Feature | Description |
|---|---|
| pH | Measures the acidity or alkalinity of water |
| Hardness | Represents water hardness |
| Solids | Total dissolved solids |
| Chloramines | Chloramines concentration |
| Sulfate | Sulfate concentration |
| Conductivity | Electrical conductivity of water |
| Organic_carbon | Organic carbon concentration |
| Trihalomethanes | Trihalomethanes concentration |
| Turbidity | Measures water clarity |

### Target Variable

The target column is `Potability`.

- `0` – Non-potable water
- `1` – Potable water

## 4. Technologies and Tools Used

- **Programming Language:** Python
- **Platform:** Google Colab
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Model Saving:** Joblib
- **Version Control:** Git and GitHub

## 5. Project Methodology

The project follows these stages:

### Stage 1: Environment Setup
Set up the Python environment and imported the required libraries.

### Stage 2: Dataset Understanding
Loaded the dataset and examined its structure, dimensions, data types, statistical summary, and missing values.

### Stage 3: Data Cleaning and Preprocessing
- Checked and handled missing values.
- Checked duplicate records.
- Separated input features and target variable.
- Split the dataset into training and testing sets.
- Created preprocessing pipelines using median imputation.
- Applied feature scaling where appropriate.

### Stage 4: Exploratory Data Analysis (EDA)
Performed data analysis and visualization using:
- Potability distribution plots.
- Feature histograms.
- Correlation heatmap.
- Boxplots.
- Outlier analysis.

### Stage 5: Model Building and Training
Developed and trained the following classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

### Stage 6: Model Evaluation and Comparison
Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-score
- Classification Report
- Confusion Matrix

Compared the models to identify the best-performing classifier based on the evaluation results.

### Stage 7: Feature Importance and Sample Prediction
Analyzed feature importance using the Random Forest model and generated predictions for sample water quality measurements.

### Stage 8: Saving Trained Models
Saved the trained machine-learning pipelines using Joblib for future use.

### Stage 9: Final Project Documentation
Prepared the project documentation, organized the project files, and uploaded the completed project to GitHub.

## 6. Machine Learning Algorithms

| Algorithm | Type |
|---|---|
| Logistic Regression | Classification |
| Decision Tree | Classification |
| Random Forest | Ensemble Classification |

The models were trained and evaluated using the same dataset split to support a fair comparison.

## 7. Project Structure

```text
Water-Quality-Prediction-Analysis/
│
├── README.md
├── Water_Quality_Prediction.ipynb
├── water_potability.csv
└── water_quality_saved_models.zip
```

*Note: The notebook filename above should match the actual filename uploaded to this repository.*

## 8. How to Run the Project

1. Download or clone this repository.
2. Open Google Colab: https://colab.research.google.com/
3. Upload the project notebook.
4. Upload `water_potability.csv` when required by the notebook.
5. Install any missing libraries, if necessary.
6. Run the notebook cells in sequential order.
7. Review the analysis, visualizations, model evaluation, and predictions.

## 9. Saved Models

The trained model pipelines are available in:

`water_quality_saved_models.zip`

The ZIP file contains the saved model files, which can be extracted and loaded using Joblib.

## 10. Learning Outcomes

Through this project, I gained practical experience in:

- Python programming for data science.
- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Data visualization.
- Machine Learning classification.
- Model training and evaluation.
- Feature importance analysis.
- Making predictions using trained models.
- Saving and organizing trained models.
- Using GitHub for project documentation and version control.

## 11. Conclusion

The Water Quality Prediction and Analysis project demonstrates the application of Machine Learning techniques to a real-world classification problem.

By analyzing water quality parameters and comparing Logistic Regression, Decision Tree, and Random Forest models, this project explores how data-driven techniques can support water potability analysis.

The project provided valuable practical exposure to the complete Machine Learning workflow, from dataset understanding and preprocessing to model evaluation, prediction, and documentation.

**Important Note:** This project is developed for educational and analytical purposes. Machine Learning predictions are not a certification of drinking-water safety. Actual water safety must be confirmed through appropriate laboratory testing and applicable drinking-water standards.

## 12. Internship Information

- **Programme:** VOIS–Edunet Foundation AICTE Internship
- **Batch:** 2 (2026–2027)
- **Project Title:** Water Quality Prediction and Analysis
- **Domain:** Artificial Intelligence and Machine Learning
- **Project Platform:** Google Colab
- **Programming Language:** Python

## 13. Acknowledgement

I would like to express my gratitude to **VOIS, Edunet Foundation, and AICTE** for providing this learning opportunity and practical exposure to Artificial Intelligence and Machine Learning through the internship programme.

This project helped me strengthen my understanding of data analysis and machine-learning concepts through hands-on implementation.

---

**Thank you for visiting this project repository!**
