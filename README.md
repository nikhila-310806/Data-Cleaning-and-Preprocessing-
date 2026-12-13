# Data-Cleaning-and-Preprocessing-
A Python project demonstrating data cleaning and preprocessing techniques using the Titanic dataset.
# Data Cleaning and Preprocessing Using Python

## 1. Project Overview

This project focuses on performing Data Cleaning and Data Preprocessing on the Titanic dataset using Python.

The main objective of this project is to understand how to handle missing values, convert categorical data into numerical data, scale numerical features, visualize outliers, and prepare a clean dataset for Machine Learning.

## 2. Dataset Information

- **Dataset:** Titanic Dataset
- **Original Records:** 891
- **Original Features:** 12
- **Target Column:** Survived

The dataset contains passenger information such as age, gender, passenger class, ticket fare, family members, and survival status.

## 3. Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 4. Tasks Performed

### Task 1: Data Loading and Exploration

- Imported the required Python libraries.
- Loaded the Titanic dataset into a Pandas DataFrame.
- Explored the dataset using `head()`, `tail()`, `info()`, and `describe()`.
- Checked the number of rows, columns, and data types.

### Task 2: Handling Missing Values

Identified missing values using `isnull().sum()`.

The following techniques were applied:

- **Age:** Filled missing values using the median.
- **Embarked:** Filled missing values using the mode.
- **Cabin:** Removed the column because it contained approximately 77% missing values.

Verified the dataset after handling missing values.

### Task 3: Categorical Data Encoding

Converted categorical values into numerical representations.

- **Label Encoding:** Converted the Sex column into numerical values.
- **One-Hot Encoding:** Converted the Embarked column into separate binary columns.
- Removed Name and Ticket from the encoded feature dataset because they contain high-cardinality text values.

### Task 4: Feature Scaling

Applied two feature scaling techniques to understand their differences.

**Normalization (MinMaxScaler):**
- Transformed Age and Fare values into a range between 0 and 1.

**Standardization (StandardScaler):**
- Transformed Age and Fare values to have a mean approximately equal to 0 and standard deviation approximately equal to 1.

Compared the results of both techniques.

### Task 5: Outlier Detection and Treatment

- Visualized potential outliers using boxplots.
- Used the Interquartile Range (IQR) method to identify potential outliers.
- Calculated Q1, Q3, IQR, lower limit, and upper limit.
- Removed selected outlier rows from the Age and Fare columns.

## 5. Final Output

Created a final preprocessed Titanic dataset after applying the selected cleaning and preprocessing operations.

The final dataset was saved as:

`titanic_cleaned_preprocessed.csv`

## 6. Key Learning Outcomes

Through this project, I learned:

- How to explore and understand a dataset.
- How to identify and handle missing values.
- How to perform Label Encoding and One-Hot Encoding.
- The difference between normalization and standardization.
- How to visualize outliers using boxplots.
- How to detect outliers using the IQR method.
- How to prepare data for Machine Learning.

## 7. Project Files

- `Data_Cleaning_and_Preprocessing.ipynb` – Contains the complete implementation, code, explanations, and outputs.
- `titanic_cleaned_preprocessed.csv` – Contains the final preprocessed dataset.
- `README.md` – Project documentation.

## 8. Conclusion

This project provided practical experience in Data Cleaning and Data Preprocessing using Python. I learned how to transform raw data into a structured format by handling missing values, encoding categorical variables, scaling numerical features, and treating potential outliers.

This project helped me build a foundation in data preprocessing, which is an important step in Machine Learning.
