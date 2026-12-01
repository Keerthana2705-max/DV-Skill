# Week 11 – Automobile Dataset Cleaning and Feature Engineering

## Project Overview

The Automobile Dataset contains technical specifications, engine characteristics, fuel consumption details, and pricing information about different automobile models.

The main purpose of this project is to clean and preprocess the Automobile Dataset, handle missing values, convert incorrect data types, and create new performance-related features. Statistical analysis is also performed to understand the differences between automobile body styles and engine locations.

## Objectives

1. Understand the structure and characteristics of the Automobile Dataset.
2. Identify missing values and invalid character markers.
3. Replace non-standard missing values with proper null values.
4. Handle missing numerical values using category-wise median imputation.
5. Convert technical specification columns into suitable numerical data types.
6. Create new features such as power-to-weight ratio and combined MPG.
7. Generate statistical summaries based on body styles and engine locations.
8. Validate and export the cleaned dataset.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Dataset Information

**Dataset Name:** Automobile Dataset

**Input File:** `Automobile_data.csv`

The dataset contains automobile information such as:

- Make
- Fuel Type
- Body Style
- Drive Wheels
- Engine Location
- Engine Size
- Horsepower
- Peak RPM
- Curb Weight
- City MPG
- Highway MPG
- Price

## Tasks Performed

### Task 1: Import Libraries and Load the Dataset
- Imported the required Python libraries.
- Loaded the Automobile Dataset using Pandas.
- Displayed the first five and last five records.
- Identified the number of rows and columns.
- Displayed the column names.

### Task 2: Understand Dataset Structure
- Examined the dataset using `info()`.
- Generated statistical summaries using `describe()`.
- Identified categorical and numerical columns.
- Checked the data types of different attributes.

### Task 3: Detect and Replace Non-Standard Missing Values
- Identified invalid missing-value markers such as `?`.
- Replaced `?` with NumPy `NaN`.
- Calculated missing values in each column.
- Identified columns containing missing information.

### Task 4: Handle Missing Values Using Category Medians
- Identified missing values in horsepower, peak-rpm, bore, stroke, and price.
- Grouped automobiles based on their make.
- Calculated category-wise median values.
- Replaced missing values using the corresponding median.
- Used the overall column median when a category median was unavailable.

### Task 5: Convert Columns into Numerical Data Types

Converted the selected columns into appropriate numerical data types.

| Column | Data Type |
|---|---|
| Horsepower | Integer |
| Peak RPM | Float |
| Price | Float |
| Bore | Float |
| Stroke | Float |

### Task 6: Feature Engineering – Power-to-Weight Ratio

Created a new feature named `power_to_weight_ratio`.

**Formula:**

`Power-to-Weight Ratio = (Horsepower / Curb Weight) × 1000`

This feature helps compare the engine power of automobiles relative to their weight.

### Task 7: Feature Engineering – Combined Fuel Consumption

Created a new feature named `combined_mpg`.

**Formula:**

`Combined MPG = (City MPG + Highway MPG) / 2`

This feature represents the average fuel efficiency of an automobile based on city and highway mileage.

Note: This is a simple arithmetic average, not an official EPA combined fuel-economy calculation.

### Task 8: Statistical Summary Across Body Styles

Grouped automobiles based on their body styles and calculated:

- Average Horsepower
- Average Engine Size
- Average Curb Weight
- Average Price
- Average Combined MPG
  <img width="889" height="490" alt="image" src="https://github.com/user-attachments/assets/594e828e-b8e6-4b89-80cd-539f3fa10911" />

### Task 9: Statistical Summary Across Engine Locations

Grouped automobiles based on engine locations and calculated:

- Average Horsepower
- Average Engine Size
- Average Curb Weight
- Average Price
<img width="790" height="490" alt="image" src="https://github.com/user-attachments/assets/0f7a5ab1-fbc0-4de8-a15a-d505afef2b35" />

Compared the characteristics of front-engine and rear-engine vehicles.

### Task 10: Final Data Validation and Export

- Checked remaining missing values.
- Verified numerical data types.
- Checked duplicate records.
- Validated newly created features.
- Reviewed the final dataset structure.
- Exported the cleaned dataset as `automobile_cleaned.csv`.


## Conclusion

This project demonstrates the importance of data cleaning, preprocessing, and feature engineering in Data Science. Missing values were handled using category-wise median imputation, incorrect data types were converted into appropriate numerical formats, and new performance-related features were created. Statistical analysis helped compare automobile characteristics across different body styles and engine locations. The final cleaned dataset can be used for further data visualization and analysis.

---
