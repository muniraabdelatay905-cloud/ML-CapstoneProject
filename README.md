# Hotel Booking Demand Analysis

## Project Overview
This project analyzes hotel booking data using machine learning techniques. The main goal is to understand booking patterns, predict hotel booking cancellations, estimate the Average Daily Rate (ADR), and identify groups of similar bookings.

## Dataset Description
- **Dataset:** Hotel Booking Demand
- **Original size:** 119,390 rows and 32 columns
- **Cleaned size:** 87,221 rows and 31 columns
- **Target variables:**
  - Regression: `adr`
  - Classification: `is_canceled`
  - Clustering: No target variable (unsupervised learning)

## Data Preprocessing
The preprocessing steps included:
- Handling missing values.
- Removing duplicate records.
- Investigating and handling invalid values and outliers.
- Converting date columns.
- Encoding categorical variables.
- Scaling numerical features where required.

## Machine Learning Tasks

### 1. Regression
**Goal:** Predict the Average Daily Rate (ADR).

Models:
- Linear Regression
- Random Forest Regressor
- Decision Tree Regressor

Best model: Random Forest Regressor

| Metric | Result |
|---|---:|
| MAE | 20.4161 |
| MSE | 915.0073 |
| RMSE | 30.25 |
| R² | 0.6657 |

### 2. Classification
**Goal:** Predict whether a hotel booking will be canceled.

Model: Logistic Regression

| Metric | Result |
|---|---:|
| Accuracy | 78.53% |
| Precision | 69.60% |
| Recall | 39.09% |
| F1-score | 50.06% |

### 3. Clustering
**Goal:** Group similar hotel bookings using K-Means clustering.

- Algorithm: K-Means
- Number of clusters: 6
- Silhouette Score: 0.2324

The clustering results show some grouping structure, although the clusters have limited separation and overlap.

## Exploratory Data Analysis
The project includes:
- ADR distribution analysis.
- Correlation heatmap.
- Booking cancellation distribution.
- Hotel type cancellation comparison.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Structure

```text
ML-CapstoneProject/
├── data/
│   ├── hotels.csv
│   ├── original_data.csv
│   └── cleaned_data.csv
├── notebooks/
│   └── hotel_booking_demand.ipynb
├── results/
│   ├── regression_results.csv
│   ├── classification_results.csv
│   ├── cluster_counts.csv
│   ├── cluster_profile.csv
│   ├── silhouette_score.csv
│   ├── regression_comparison.png
│   ├── confusion_matrix.png
│   ├── adr_distribution.png
│   ├── correlation_heatmap.png
│   ├── elbow_method.png
│   └── clustering_scatter.png
└── project_report.pdf
```

## Google Colab Notebook
[Open the Project Notebook](https://colab.research.google.com/drive/1I8HimcPdVGXVp0_MCXY2RT5R3KqQ3AOv?usp=sharing)

## Author
**Munira Abdelatay Elsayed**

Badr University in Assiut  
School of Artificial Intelligence & Data Management  
Academic Level: Level 3  
Academic Year: 2026
