# PRODIGY_ML_01
House Price Prediction using Linear Regression and Random Forest – Prodigy InfoTech ML Internship Task 01
# PRODIGY_ML_01 – House Price Prediction

## Prodigy InfoTech Machine Learning Internship – Task 01

### Project Overview
This project implements machine learning regression models to predict house prices using housing characteristics from the Kaggle House Prices dataset.

### Objective
Implement a Linear Regression model to predict house prices based on:
- Above-ground living area
- Number of bedrooms
- Number of full bathrooms

Additional regression models are implemented to compare predictive performance.

### Dataset
**Source:** [Kaggle – House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

The training dataset contains 1,460 records and 81 columns.

### Technologies Used
- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

### Models Implemented
1. Basic Linear Regression
2. Improved Linear Regression
3. Random Forest Regression

### Model Performance

| Model | R² Score | MAE | RMSE |
|---|---:|---:|---:|
| Basic Linear Regression | 0.6341 | 35788.06 | 52975.72 |
| Improved Linear Regression | 0.8723 | 20466.13 | 31294.99 |
| Random Forest | 0.8923 | 17483.58 | 28738.55 |

Random Forest achieved the best performance among the evaluated models.

### Project File
`PRODIGY_ML_01_House_Price_Prediction.ipynb`

### How to Run
1. Download the notebook.
2. Open it in Google Colab.
3. Download the training dataset from Kaggle.
4. Upload `train.csv` to your Google Drive folder named `PRODIGY_ML_01`.
5. Run the notebook cells in order.

### Conclusion
The project demonstrates house price prediction using Linear Regression and Random Forest Regression. Random Forest achieved the highest R² score of 0.8923 on the selected test split.

---
**Completed as part of the Prodigy InfoTech Machine Learning Internship.**
