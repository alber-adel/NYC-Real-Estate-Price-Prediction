# NYC Real Estate Price Prediction 
This repository contains a comprehensive data science notebook focused on analyzing and predicting real estate prices in New York City. The project follows a complete machine learning pipeline, from raw data processing to model evaluation.

 ## Project Workflow
The notebook is structured into several key phases:

### 1. Data Cleaning & Preparation
Handling Missing Values: Identification and treatment of null values in the NYC property dataset.

Feature Engineering: Dropping redundant columns (like address and zip_code) to reduce noise and improve model focus.

Data Transformation: Converting data types and formatting columns for analysis.

### 2. Exploratory Data Analysis (EDA)
Correlation Analysis: Using Heatmaps to identify which features (like gross_square_feet) have the strongest impact on sale_price.

Visualizations: Using Seaborn and Matplotlib to visualize property distributions across different NYC boroughs.

### 3. Feature Encoding
Categorical Encoding: Applied LabelEncoder and One-Hot Encoding to transform categorical variables (like boroughs and building categories) into numerical formats suitable for machine learning models.

### 4. Machine Learning Modeling
Data Splitting: Using train_test_split to create training and testing sets.

Linear Regression: Building a baseline model to predict sale prices.

Polynomial Regression: Implementing PolynomialFeatures to capture non-linear relationships in the real estate market for better accuracy.

### 5. Model Evaluation
The performance was evaluated using standard regression metrics:

Mean Squared Error (MSE)

R-squared (R2) Score

Mean Absolute Error (MAE)

Tools & Libraries
Language: Python

Libraries: Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib.

### File Structure
housing.ipynb: The main notebook containing all the code, visualizations, and model results.

(Note: The raw dataset is not included in this repository).

###  Author
Alber Adel
Computer Science Student | Software Engineering & AI
