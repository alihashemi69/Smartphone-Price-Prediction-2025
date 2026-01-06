# Smartphone Fair Price Prediction using Ensemble Learning

This repository contains the dataset and source code for the research paper:  
**"Applying Neural Network and Ensemble Modeling to Mobile Pricing: A Hedonic Pricing Approach to Estimating Smartphone Fair Value"**.

##  Repository Contents

* **`data/`**: Contains the cleaned dataset of 980 smartphone models used for training and testing.
* **`code/`**: Includes the Python implementation of Gradient Boosting (GBM), Random Forest, and MLP models, along with SHAP feature importance analysis.

##  Data Source and Preprocessing

The raw data utilized in this research was aggregated from **Kaggle** and **GSMArena**.

* **Original Source:** Publicly available datasets on Kaggle and GSMArena.
* **Processed Data:** The file `Smartphones_cleaned_dataset.csv` in this repository represents the **cleaned and preprocessed version** of the data, specifically prepared for this study.

**Preprocessing steps applied by the authors:**
1.  **Outlier Removal:** Applied the Interquartile Range (IQR) method to filter out pricing anomalies.
2.  **Imputation:** Handled missing values using median (for numerical features) and mode (for categorical features).
3.  **Feature Engineering:** Created new hedonic variables such as "Performance Index" (RAM × Processor Speed) and "Charging Efficiency".
4.  **Normalization:** Applied Min-Max normalization for neural network training.

##  Requirements

To run the analysis code, you need Python 3.x and the following libraries:

```bash
pip install pandas numpy scikit-learn shap matplotlib seaborn
