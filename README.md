# Elevate Labs - Task 1: Data Cleaning

## Dataset: Customer Personality Analysis
- Source: [Kaggle - Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)
- This dataset contains customer-related attributes including demographics, purchase behavior, campaign responses, and more. It is ideal for customer segmentation and behavior analysis.
- 
## Objective
To clean and preprocess the dataset to make it ready for analysis and modeling. The focus was on handling missing values, correcting data types, and removing inconsistencies.

## Tools Used
- Python
- Pandas
- Jupyter Notebook
- 
## Steps Performed
### 1. **Handled Missing Values**
- Removed rows where the `Income` column was null (`NaN`) to ensure data reliability in financial-based analysis.

### 2. **Removed Duplicate Rows**
- Checked for and removed exact duplicate rows across all columns using `df.duplicated()` to avoid data bias.

### 3. **Standardized Column Names**
- Converted all column names to lowercase and replaced spaces with underscores for consistency and easier referencing in code.

### 4. **Cleaned Text Data**
- Stripped whitespace and ensured uniform casing in string-based columns for consistency.

### 5. **Converted Date Columns**
- Converted the `Dt_Customer` column to proper `datetime` format using `pd.to_datetime()` for further time-based analysis.

### 6. **Ensured Consistent Data Types**
- Verified and corrected data types across the dataset:
  - Numeric columns like `Income`, `Kidhome`, `Teenhome`, etc., were ensured to be of appropriate numeric types.
  - Categorical and object columns were properly encoded if needed in future tasks.

## Final Cleaned Dataset

- **Shape:** `2216 rows × 29 columns`
- The dataset is now clean, structured, and ready for exploratory data analysis (EDA) and modeling.
