
# Smart City Traffic Flow Prediction

## Project Overview
An academic Data Science group project focused on analyzing urban traffic patterns and predicting traffic congestion levels using R and machine learning techniques.

## Project Objectives
- Analyze urban traffic patterns.
- Identify factors associated with traffic congestion.
- Classify traffic congestion levels.
- Compare machine learning model performance.
- Generate data-driven insights for smart city traffic management.

## Dataset
- Source: Kaggle
- Total Observations: 218,400
- Total Variables: 15
- Target Variable: Congestion Level (Low and Medium)

## Tools and Technologies
- R Programming
- R Markdown
- tidyverse
- ggplot2
- dplyr
- caret
- randomForest
- factoextra
- corrplot
- skimr

## Project Methodology
1. Data Acquisition and Initial Inspection
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Feature Engineering and Feature Selection
5. Principal Component Analysis (PCA)
6. Logistic Regression
7. Random Forest Classification
8. Cross-Validation and Hyperparameter Tuning
9. Model Evaluation and Data Visualization

## Key Findings
- Higher vehicle counts are associated with increased congestion.
- Average vehicle speed decreases as congestion increases.
- Occupancy rate is positively associated with traffic volume.

## Reported Model Performance

| Model | Test Accuracy |
|---|---:|
| Logistic Regression | 99.90% |
| Random Forest | 99.88% |

## Limitations
The reported results are based on the original academic workflow. Further validation using training-only preprocessing and time-based data splitting is recommended before real-world deployment.

## Academic Information
- University: American International University-Bangladesh (AIUB)
- Course: Data Science
- Project Type: Final Group Project
- Group: 11
- Section: G
- Year: 2026

## Project Files
- [R Markdown Source Code](Traffic_Flow_Prediction.Rmd)
- [HTML Project Report](Traffic_Flow_Prediction.html)
