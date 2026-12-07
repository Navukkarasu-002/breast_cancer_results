# Breast Cancer Classification using Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1OwMG5zCADekgKJHrrgOILXQwdpg1tQRp)

**Domain:** Healthcare
**Use case:** Classify breast tumours as **Benign** or **Malignant** using historical patient data, and visualise the results in a Power BI dashboard.

---

## Project Overview

Early detection of breast cancer improves treatment outcomes. This project builds a simple machine learning model that learns from historical tumour measurements and predicts whether a tumour is benign or malignant. The processed results are exported to Google Sheets and displayed in an interactive Power BI dashboard.

## ML Architecture

```
Data Ingestion -> Data Preparation -> Feature Engineering -> Model Training -> Model Evaluation -> Power BI Dashboard
```

| Step | What we do |
|---|---|
| **1. Data Ingestion** | Load the Breast Cancer Wisconsin (Diagnostic) dataset from scikit-learn (569 records, 30 features) |
| **2. Data Preparation** | Check for missing values, remove duplicates, encode the target (1 = Malignant, 0 = Benign) |
| **3. Feature Engineering** | Split into 80% training and 20% testing data, scale features with `StandardScaler` |
| **4. Model Training** | Train a Logistic Regression model |
| **5. Model Evaluation** | Measure accuracy and check the confusion matrix on unseen test data |
| **6. Export** | Save predictions to Google Sheets and connect the sheet to Power BI |

## Tech Stack

- **Language:** Python
- **Platform:** Google Colab
- **Libraries:** pandas, scikit-learn, gspread
- **Storage:** Google Sheets
- **Visualisation:** Power BI Desktop

## Results

| Metric | Value |
|---|---|
| Test records | 114 |
| Correct predictions | 111 |
| Accuracy | about 97% |

**Confusion matrix (test data)**

| | Predicted Benign | Predicted Malignant |
|---|---|---|
| **Actual Benign** | 70 | 1 |
| **Actual Malignant** | 2 | 41 |

## Power BI Dashboard

The dashboard reads the results table from Google Sheets and shows:

- Benign vs Malignant cases (pie chart)
- Actual vs Predicted diagnosis (clustered column chart)
- Model prediction accuracy (donut chart)
- Tumour size: mean radius vs mean area (scatter chart)
- Patient-wise prediction results (table)
- Diagnosis filter (slicer)

![Power BI Dashboard](images/dashboard.png)

## How to Run

1. Open the notebook in Google Colab using the badge at the top.
2. Run the cell. Click **Allow** when the Google sign-in pop-up appears.
3. The code prints a **Google Sheet URL** and a **Power BI URL** (it ends with `export?format=csv`).
4. In Power BI Desktop, click **Home -> Get data -> Web**, paste the Power BI URL, and click **OK**. Choose **Anonymous** if asked for credentials, then click **Load**.
5. Drag and drop the columns into charts to build the dashboard.

## Output Columns

| Column | Description |
|---|---|
| mean radius, mean texture, mean area | Tumour measurements |
| Actual | True diagnosis (Benign or Malignant) |
| Predicted | Diagnosis predicted by the model |
| Malignant_Probability | Model's probability that the tumour is malignant |
| Correct | Whether the prediction matched the actual diagnosis (Yes or No) |

## Project Structure

```
breast-cancer-classification/
|-- breast_cancer_classification.ipynb   # Colab notebook
|-- images/
|   `-- dashboard.png                    # Power BI dashboard screenshot
|-- BreastCancer_Dashboard.pbix          # Power BI file (optional)
`-- README.md
```

## Future Improvements

- Compare more models (Random Forest, SVM) and pick the best by recall
- Add cross-validation for more reliable results
- Use a larger real-world hospital dataset
- Deploy the model as a simple web app

## Disclaimer

This project is for learning purposes only. It is not a medical tool and must not be used for real diagnosis.

## Author

**Your Name**
GitHub: [your-username](https://github.com/your-username)
