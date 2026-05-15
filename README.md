# 6130G11

Bank Customer Churn Prediction Analysis.

This repository contains a complete Jupyter notebook for a bank customer churn prediction project. The notebook covers data preprocessing, feature engineering, and multiple machine learning models, including logistic regression, decision tree, gradient boosting, and random forest.

## Project Structure

- `6130_group_project.ipynb`: Main analysis notebook
- `botswana_bank_customer_churn.csv`: Raw dataset
- `train_data.csv`: Training split data
- `test_data.csv`: Test split data
- `processed_data.csv`: Processed dataset used in the workflow

## Main Workflow

1. Load and inspect the customer churn dataset
2. Clean redundant columns and handle missing values
3. Perform feature engineering, including region and age features
4. Encode categorical variables and prepare the modeling dataset
5. Train and compare classification models
6. Evaluate model performance with classification metrics and visualizations

## Requirements

Recommended Python packages:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- statsmodels
- scipy
- joblib

## How to Run

1. Open `6130_group_project.ipynb` in Jupyter Notebook or VS Code.
2. Make sure the CSV files remain in the repository root so the notebook can load them directly.
3. Install the required Python packages if they are not already available.
4. Run the notebook cells from top to bottom.

## Notes

- The notebook currently expects the dataset files to be available locally in the project root.
- Some file paths may need to be adjusted if you move the data to another directory.

## License

No license has been specified yet.