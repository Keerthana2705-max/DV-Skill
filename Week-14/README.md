# WEEK 14 – HOTEL BOOKING VISUALIZATION, REVENUE MANAGEMENT & HOSPITALITY INSIGHTS

## 1. Introduction

Hotel management uses data visualization to understand booking demand, cancellation behavior, seasonal changes, and room pricing. This project uses the preprocessed Hotel Booking Demand dataset from Week 13 to create meaningful visualizations and develop practical revenue management recommendations.

The analysis focuses on comparing cancellation rates, identifying monthly arrival trends, analyzing Average Daily Rate (ADR), and understanding the relationship between lead time and reservation cancellations.

## 2. Dataset Information

**Dataset Name:** Hotel Booking Preprocessed Dataset

**Dataset File:** `hotel_booking_preprocessed.csv`

**Dataset Size:** 87,396 rows and 34 columns.

Important columns used:

- `hotel` – City Hotel or Resort Hotel
- `is_canceled` – Reservation cancellation status
- `market_segment` – Booking market segment
- `arrival_date_year` – Arrival year
- `arrival_date_month` – Arrival month
- `lead_time` – Number of days between booking and arrival
- `adr` – Average Daily Rate
- `total_stay_duration` – Total nights stayed
- `total_guests` – Total number of guests

## 3. Objectives

- Compare booking demand and cancellation patterns between City Hotel and Resort Hotel.
- Analyze cancellation percentages across market segments.
- Visualize monthly arrival trends.
- Analyze monthly ADR fluctuations.
- Identify peak and low-demand periods.
- Compare lead time distributions for canceled and non-canceled reservations.
- Develop actionable revenue management recommendations.

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## 5. Tasks Performed

### Task 1: Comparative Cancellation Analysis

- Calculated cancellation percentages across different market segments.
- Compared cancellation rates between City Hotel and Resort Hotel.
- Created comparative bar charts.
- Identified the market segment with the highest cancellation percentage.
- Interpreted differences in cancellation behavior.

**Observation:**

City Hotel has a cancellation percentage of approximately 30.04%, while Resort Hotel has approximately 23.48%.

The Online TA market segment has a cancellation percentage of approximately 35.35% across both hotel types.

### Task 2: Monthly Arrival Trends

- Combined `arrival_date_year` and `arrival_date_month` to organize booking records chronologically.
- Calculated monthly reservation counts.
- Created a line chart to compare monthly arrival trends between City Hotel and Resort Hotel.
- Identified peak and low-demand months.
- Analyzed seasonal booking patterns.

**Observation:**

- Highest booking month: May 2017.
- Total reservations: 4,575.
- Lowest booking month: November 2015.
- Total reservations: 1,665.

The monthly arrival trend helps identify changes in hotel demand and supports better reservation planning.

### Task 3: Average Daily Rate (ADR) Analysis

- Calculated average ADR for each month.
- Compared monthly ADR fluctuations between City Hotel and Resort Hotel.
- Created a line chart to visualize pricing changes.
- Identified the highest and lowest monthly ADR.

**Observation:**

- Highest overall monthly ADR: August 2017 – 168.55.
- Lowest overall monthly ADR: November 2015 – 59.24.

ADR fluctuations indicate changes in room pricing across different months. Comparing ADR with monthly booking demand helps hotels understand seasonal pricing patterns.

### Task 4: Lead Time Distribution

- Created a box plot to compare lead time distributions for canceled and non-canceled reservations.
- Calculated median lead time for both reservation categories.
- Identified outliers using the IQR method.
- Analyzed the relationship between booking lead time and cancellation behavior.

**Observation:**

| Reservation Status | Median Lead Time |
|---|---:|
| Not Canceled | 38 Days |
| Canceled | 80 Days |

Canceled reservations have a higher median lead time than non-canceled reservations. This indicates that advance bookings may have a greater cancellation risk in this dataset.

### Task 5: Revenue Management Insights

Based on the analysis, the following recommendations were developed.

**1. Cancellation Risk Reduction**

- Monitor market segments with higher cancellation rates.
- Introduce appropriate cancellation policies.
- Send booking confirmation messages and reminders.
- Monitor online travel agency reservations carefully.

**2. Pricing Optimization**

- Increase room prices carefully during high-demand periods.
- Provide promotional offers during low-demand periods.
- Compare monthly ADR and booking demand before changing prices.
- Use seasonal pricing strategies.

**3. Reservation Management**

- Monitor monthly booking trends.
- Plan room availability according to expected demand.
- Improve staff and housekeeping planning.
- Maintain efficient room allocation.

**4. Overbooking Protection Strategies**

- Analyze historical cancellation patterns.
- Set cautious overbooking limits based on actual cancellation behavior.
- Monitor reservation changes regularly.
- Avoid excessive overbooking to prevent customer dissatisfaction.

**5. Customer Booking Behavior**

- Analyze advance booking patterns.
- Monitor lead time for canceled and non-canceled reservations.
- Provide suitable booking options.
- Use appropriate deposit and payment policies for higher-risk reservations.

## 6. Visualizations Generated

The following visualizations were created using Matplotlib.

| Chart | Description |
|---|---|
| Cancellation by Market Segment | Compares cancellation percentages across market segments and hotel types |

<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/b0a2acde-0026-491f-8fb7-58237b4c0684" />

| City vs Resort Cancellation | Compares cancellation rates between two hotel types |

<img width="1189" height="590" alt="image" src="https://github.com/user-attachments/assets/cbf1d47c-7a2a-45d5-80ef-fbe787cb925a" />

| Monthly Arrival Trends | Displays monthly reservation trends using a line chart |

<img width="1289" height="590" alt="image" src="https://github.com/user-attachments/assets/c47f5969-e79b-4c5b-b37d-ba37ca9b2cce" />

| Monthly ADR Analysis | Shows monthly ADR fluctuations for both hotel types |

<img width="1289" height="590" alt="image" src="https://github.com/user-attachments/assets/42769378-df3e-4dc5-b4b4-ea51da891539" />

| Lead Time Box Plot | Compares lead time distributions for canceled and non-canceled reservations |

<img width="790" height="590" alt="image" src="https://github.com/user-attachments/assets/8ff360c2-721d-41d3-b277-650ba52ab02e" />

## 7. Results and Findings

| Analysis | Result |
|---|---|
| Total Records Analyzed | 87,396 |
| City Hotel Cancellation | 30.04% |
| Resort Hotel Cancellation | 23.48% |
| Highest Market Segment Cancellation | Online TA – 35.35% |
| Peak Arrival Month | May 2017 |
| Lowest Arrival Month | November 2015 |
| Highest Monthly ADR | August 2017 |
| Lowest Monthly ADR | November 2015 |
| Median Lead Time – Canceled | 80 Days |
| Median Lead Time – Not Canceled | 38 Days |

## 8. Output Files

The project generates the following output files:

- `01_cancellation_by_market_segment.png`
- `02_city_vs_resort_cancellation.png`
- `03_monthly_arrival_trends.png`
- `04_monthly_adr_trends.png`
- `05_lead_time_boxplot.png`
- `market_segment_cancellation_summary.csv`
- `hotel_cancellation_summary.csv`
- `monthly_arrival_summary.csv`
- `monthly_adr_summary.csv`
- `lead_time_summary.csv`
- `lead_time_outlier_summary.csv`
- `week14_executive_revenue_management_report.md`

## 9. How to Run the Project

**Step 1: Install the required libraries**

```bash
pip install pandas numpy matplotlib
```

**Step 2: Keep the following files in the same folder**

- `week14_hotel_booking_visualization.py`
- `hotel_booking_preprocessed.csv`

**Step 3: Execute the Python program**

```bash
python week14_hotel_booking_visualization.py
```

**Step 4: Check the output folder**

After successful execution, a folder named `week14_outputs` will be created containing all generated charts, analytical summaries, and the executive report.

## 10. Conclusion

This project successfully analyzes hotel booking demand using Python and data visualization techniques. Comparative cancellation charts help identify high-risk market segments and differences between City Hotel and Resort Hotel. Monthly arrival and ADR visualizations provide insights into seasonal demand and pricing fluctuations. The lead time box plot highlights differences in advance booking behavior between canceled and non-canceled reservations.

The analysis provides useful recommendations for cancellation risk reduction, seasonal pricing optimization, reservation management, and room allocation. These insights can help hotel management improve operational planning and make better revenue management decisions.

## 11. Deliverables

- Python visualization code.
- Comparative cancellation bar charts.
- Monthly arrival trend line charts.
- Monthly ADR fluctuation line charts.
- Lead time distribution box plot.
- Executive revenue management report.
- Actionable recommendations based on analytical findings.
