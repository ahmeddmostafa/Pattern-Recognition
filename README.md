# Used Cars Pricing and Vehicle Type Classification

## Project Overview
This project focuses on the analysis and modeling of a used cars dataset. The primary objectives are to clean the raw data and build machine learning classification models to predict the price category of a car (Underpriced, Fairly Priced, Overpriced) and its vehicle type.

## Repository Contents

* **`cleaning.ipynb`**: A Jupyter Notebook dedicated to data preprocessing and EDA. It handles missing values, removes duplicates, and drops irrelevant columns to prepare the raw `autos.csv` data. The output is saved as `cleaned_autos.csv`.
* **`price_classifier (1).ipynb`**: A machine learning pipeline that categorizes car prices into three classes (`Underpriced`, `Fairly Priced`, `Overpriced`) using quantile-based discretization. It utilizes Principal Component Analysis (PCA) for dimensionality reduction and a **Random Forest Classifier** for prediction.
* **`vechiletype_classifier (1).ipynb`**: A classification model designed to predict the `vehicleType` of a car based on its features (like powerPS, brand, model, etc.). It uses a **Gradient Boosting Classifier** and achieves an accuracy of approximately 77%.
* **`cleaned_autos.csv`**: The processed and cleaned dataset used for training the machine learning models.
* **`Report.pdf`**: A comprehensive document detailing the project's methodology, data insights, model evaluations, and conclusions.
* **`presentation.pptx`**: Presentation slides summarizing the key findings and results of the project.
* **`gitignore.txt`**: Specifies intentionally untracked files to ignore (can be renamed to `.gitignore`).

## Technologies & Libraries Used
* **Python 3**
* **Data Manipulation**: `pandas`, `numpy`
* **Machine Learning**: `scikit-learn` (RandomForestClassifier, GradientBoostingClassifier, PCA, StandardScaler, LabelEncoder)
* **Data Visualization**: `matplotlib`, `seaborn`

## How to Run
1. Clone the repository to your local machine.
2. Ensure you have the required libraries installed (`pip install pandas numpy scikit-learn matplotlib seaborn`).
3. Open the Jupyter notebooks sequentially:
   - Start with `cleaning.ipynb` to understand the data preparation steps.
   - Run `price_classifier (1).ipynb` to see the price classification model in action.
   - Run `vechiletype_classifier (1).ipynb` to explore the vehicle type prediction model.

## Key Results
- **Price Classification**: Successfully engineered a target variable to classify cars based on market value, allowing buyers and sellers to identify good deals.
- **Vehicle Type Classification**: The Gradient Boosting model effectively identified the most important features (such as `model`, `powerPS`, `brand`) to predict the vehicle type with reliable accuracy.
