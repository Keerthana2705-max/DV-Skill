# WEEK 13 – HOTEL BOOKING DEMAND UNDERSTANDING, CLEANING & RESERVATION ANALYTICS

## 1. Introduction

The Hotel Booking Demand project focuses on analyzing hotel reservation data to understand booking patterns, cancellation behavior, guest information, and room pricing. High cancellation rates can affect hotel revenue, room availability, and business planning. This project uses Python and Pandas to explore, clean, and analyze hotel booking records. It also involves feature engineering and outlier detection to identify useful patterns in reservation data.

## 2. Objectives

- Explore the Hotel Booking Demand dataset.
- Identify and handle missing values.
- Remove duplicate records.
- Create new features related to stay duration and guest count.
- Analyze canceled and non-canceled reservations.
- Calculate cancellation percentages for City Hotel and Resort Hotel.
- Study the relationship between lead time and cancellations.
- Detect outliers in lead time and Average Daily Rate (ADR).

## 3. Dataset Information

**Dataset Name:** Hotel Booking Demand Dataset

**Original Dataset Size:** 119,390 rows and 32 columns.

Important columns used:

- `hotel`
- `is_canceled`
- `lead_time`
- `country`
- `agent`
- `company`
- `adults`
- `children`
- `babies`
- `stays_in_weekend_nights`
- `stays_in_week_nights`
- `adr`
- `is_repeated_guest`

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook / Google Colab

## 5. Tasks Performed

### Task 1: Dataset Exploration

- Loaded the Hotel Booking Demand dataset using Pandas.
- Displayed the first five and last five records.
- Identified the number of rows and columns.
- Displayed column names and data types.
- Generated descriptive statistics for numerical columns.
- Analyzed reservation status using `is_canceled` and `is_repeated_guest`.
- Examined the distribution of `lead_time`.

### Task 2: Data Cleaning

- Identified missing values in all columns.
- Replaced missing values in `country` with "Unknown".
- Replaced missing values in `agent` and `company` with "Unknown".
- Replaced missing values in `children` with 0.
- Checked invalid and inconsistent numerical values.
- Corrected the negative ADR value using the median of valid ADR values.
- Identified and removed duplicate records.
- Verified the cleaned dataset.

### Task 3: Feature Engineering

Created two new columns.

**1. Total Stay Duration**

Calculated the total number of nights stayed by each guest.

Formula:

`total_stay_duration = stays_in_weekend_nights + stays_in_week_nights`

**2. Total Guests**

Calculated the total number of guests in each reservation.

Formula:

`total_guests = adults + children + babies`

Both features were added to the dataset and verified.

### Task 4: Reservation Analytics

Performed reservation analysis to understand hotel booking and cancellation patterns.

The following calculations were performed:

- Total number of reservations.
- Number of canceled reservations.
- Number of non-canceled reservations.
- Overall cancellation percentage.
- Cancellation percentage for City Hotel.
- Cancellation percentage for Resort Hotel.
- Comparison of booking patterns between hotel types.
- Relationship between lead time and reservation cancellations.

**Cancellation Percentage Formula:**

`Cancellation Percentage = (Canceled Reservations / Total Reservations) × 100`

### Task 5: Outlier Detection

Used the Interquartile Range (IQR) method to identify outliers in:

- `lead_time`
- `adr` (Average Daily Rate)

**IQR Formulas:**

- IQR = Q3 - Q1
- Lower Bound = Q1 - 1.5 × IQR
- Upper Bound = Q3 + 1.5 × IQR

Outliers were identified by comparing values with the calculated lower and upper bounds.

**Outlier Handling Decision:**

The detected outliers were retained because unusually long booking lead times and high ADR values may represent genuine hotel reservations. Removing these values could result in the loss of useful booking information.

## 6. Results and Findings

The following results were obtained from the supplied dataset after cleaning:

| Description | Result |
|---|---:|
| Original Records | 119,390 |
| Original Columns | 32 |
| Duplicate Records Removed | 31,994 |
| Records After Cleaning | 87,396 |
| Canceled Reservations | 24,025 |
| Non-Canceled Reservations | 63,371 |
| Overall Cancellation Percentage | 27.49% |

### Hotel-wise Cancellation Analysis

| Hotel Type | Cancellation Percentage |
|---|---:|
| City Hotel | 30.04% |
| Resort Hotel | 23.48% |

**Observation:** City Hotel has a higher cancellation percentage than Resort Hotel.

### Outlier Detection Results

| Column | Lower Bound | Upper Bound | Outliers |
|---|---:|---:|---:|
| Lead Time | -160 | 296 | 2,396 |
| ADR | -21 | 227 | 2,490 |

The outliers were retained for further analysis.

## 7. Output Files

The project generates the following output files:

1. `cleaned_hotel_bookings.csv` – Contains the cleaned dataset and newly created features.
2. `hotel_cancellation_summary.csv` – Contains hotel-wise reservation and cancellation statistics.
3. `outlier_detection_summary.csv` – Contains IQR bounds and outlier counts.

## 8. Conclusion

This project successfully explores, cleans, and analyzes the Hotel Booking Demand dataset using Python. Missing values and duplicate records were handled, and two new features, `total_stay_duration` and `total_guests`, were created. Reservation analytics helped identify cancellation patterns across City Hotel and Resort Hotel. The IQR method was used to detect outliers in lead time and Average Daily Rate. Overall, this analysis provides useful insights into hotel reservation behavior and helps understand cancellation patterns for better hotel management and planning.

## 9. Deliverables

- Python analysis code.
- Cleaned Hotel Booking Demand dataset.
- Feature-engineered columns.
- Hotel-wise cancellation percentage analysis.
- Outlier detection results.
- Project findings and conclusion.
