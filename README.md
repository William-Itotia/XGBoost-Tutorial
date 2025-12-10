# XGBoost Tutorial

This notebook walks through a complete machine-learning workflow using XGBoost for regression. It shows how to clean data, prepare features, train an XGBoost model, and evaluate its performance. Below is a summary of everything covered.


### 1. Importing Libraries

The notebook begins by importing:

1. pandas, numpy for data handling

2. matplotlib, seaborn for visualization

3. scikit-learn tools for preprocessing, splitting, and metrics

4. XGBRegressor from the XGBoost library

5. Feature selection tools like SelectFromModel


### 2. Loading and Inspecting the Dataset

The notebook loads a dataset (containing smartphone specs and used and brand new prices) and performs early checks:

1. Viewing the data types

2. Checking for missing values

3. Getting a general idea of the structure of the dataset


### 3. Handling Missing Values

A key part of the notebook is cleaning the dataset.
For several numeric columns (e.g., camera megapixels, memory, battery), missing values are filled using:

#### Brand-specific medians

For each phone brand, missing values are replaced with the median value of that brand.

This is smarter than simply filling with a single global median because it preserves brand-related differences.


### 4. Encoding Categorical Features

The notebook applies:

1. One-Hot Encoding for categorical variables with many categories

2. Ordinal Encoding where appropriate

3. A ColumnTransformer to combine numerical and categorical preprocessing steps

4. A Pipeline to connect preprocessing and model training

This ensures clean, consistent data preparation.


### 5. Feature Selection

Using SelectFromModel, the notebook identifies the most important features before training the final model.
This step can:

1. Reduce noise

2. Improve model performance

3. Speed up training


### 6. Train–Test Split

The data is split into:

Training set

Testing (validation) set

This allows the model to be evaluated on unseen data.



### 7. Training the XGBoost Model

The notebook trains an XGBRegressor on the processed dataset.
It may include parameters such as:

1. n_estimators

2. learning_rate

3. max_depth

4. subsample, etc.

This section shows how gradient boosting learns patterns in the data.



### 8. Model Evaluation

The performance of the trained model is checked using metrics such as:

1. Mean Squared Error (MSE)

2. Mean Absolute Error (MAE)

3. R² Score

These metrics reveal how accurate the predictions are.



### 9. Visualizations

Plots are included to give deeper insights into:

1. Feature importance

2. Distribution of errors

3. Model performance trends

These help interpret how the model behaves.
