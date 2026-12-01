# Week 12: Automobile Data Visualization – Performance & Pricing Trade-Offs

## 1. Project Overview
This project focuses on analyzing and visualizing automobile data to understand the relationship between vehicle performance, fuel efficiency, technical specifications, and pricing.

Using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn, different visualizations and statistical analyses are performed to identify patterns and relationships in automobile characteristics.

## 2. Dataset
**Dataset Name:** Automobile Dataset (Preprocessed)

The dataset contains automobile specifications and features such as:
- Manufacturer (Make)
- Fuel Type
- Engine Type
- Engine Size
- Horsepower
- Curb Weight
- Body Style
- City MPG
- Highway MPG
- Price

## 3. Objectives
- Analyze the relationship between horsepower and automobile price.
- Compare automobile prices across different body styles.
- Examine average prices based on fuel type and engine type.
- Calculate combined fuel efficiency (MPG).
- Calculate the power-to-weight ratio.
- Identify correlations between automobile technical specifications.
- Compare automobile manufacturers based on average price, horsepower, and fuel efficiency.
- Understand the trade-off between vehicle performance and fuel efficiency.

## 4. Technologies and Libraries Used
- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical calculations
- Matplotlib – Data visualization
- Seaborn – Statistical data visualization
- Google Colab – Development environment

## 5. Data Analysis and Visualizations

### 5.1 Dataset Overview
Displays the first five records, dataset dimensions, column names, data types, numerical columns, categorical columns, and feature availability.


 #   Column                 Non-Null Count  Dtype  
---  ------                 --------------  -----  
 0   symboling              205 non-null    int64  
 1   normalized-losses      164 non-null    float64
 2   make                   205 non-null    object 
 3   fuel-type              205 non-null    object 
 4   aspiration             205 non-null    object 
 5   num-of-doors           203 non-null    object 
 6   body-style             205 non-null    object 
 7   drive-wheels           205 non-null    object 
 8   engine-location        205 non-null    object 
 9   wheel-base             205 non-null    float64
 10  length                 205 non-null    float64
 11  width                  205 non-null    float64
 12  height                 205 non-null    float64
 13  curb-weight            205 non-null    int64  
 14  engine-type            205 non-null    object 
 15  num-of-cylinders       205 non-null    object 
 16  engine-size            205 non-null    int64  
 17  fuel-system            205 non-null    object 
 18  bore                   205 non-null    float64
 19  stroke                 205 non-null    float64
 20  compression-ratio      205 non-null    float64
 21  horsepower             205 non-null    int64  
 22  peak-rpm               205 non-null    float64
 23  city-mpg               205 non-null    int64  
 24  highway-mpg            205 non-null    int64  
 25  price                  205 non-null    float64
 26  power_to_weight_ratio  205 non-null    float64
 27  combined_mpg           205 non-null    float64
dtypes: float64(12), int64(6), object(10)

### 5.2 Horsepower vs Price
A scatter plot is used to analyze the relationship between automobile horsepower and price, with different fuel types represented using colors.
<img width="602" height="455" alt="image" src="https://github.com/user-attachments/assets/4ccb416f-def2-43b0-b499-350a6460753d" />

### 5.3 Price Distribution Across Body Styles
A box plot compares automobile prices across different body styles and helps identify price variations.
<img width="589" height="455" alt="image" src="https://github.com/user-attachments/assets/9bb2cbd1-1d89-4ed8-9b88-90a8e1709a10" />

### 5.4 Average Price by Fuel Type and Engine Type
A bar chart displays the average automobile price based on fuel type and engine type.
<img width="868" height="547" alt="image" src="https://github.com/user-attachments/assets/b74a1f19-7b97-4c50-8036-90f665bd472f" />

### 5.5 Combined MPG and Power-to-Weight Ratio
Two new features are calculated:

**Combined MPG:**
Average of city MPG and highway MPG.

**Power-to-Weight Ratio:**
Horsepower divided by curb weight.

### 5.6 Correlation Heatmap
A correlation heatmap is created to understand the relationships between engine size, horsepower, vehicle dimensions, weight, fuel efficiency, power-to-weight ratio, and price.
<img width="1199" height="979" alt="image" src="https://github.com/user-attachments/assets/8dd1e6ac-d85c-44e9-8a2d-90132df510be" />

### 5.7 Brand-Level Analysis
Automobile manufacturers are compared based on:
- Average Price
- Average Horsepower
- Average Combined MPG

A bar chart visualizes the average automobile price by manufacturer.
<img width="1029" height="618" alt="image" src="https://github.com/user-attachments/assets/c33acb3d-ffa1-47da-97ae-1559c919945c" />

### 5.8 Performance vs Fuel Efficiency
A scatter plot compares power-to-weight ratio and combined MPG. Fuel types are represented using different colors, while bubble sizes represent automobile prices.
<img width="1162" height="624" alt="image" src="https://github.com/user-attachments/assets/283fb0a1-2ce0-47f5-baf0-9360acfae76a" />

## 6. Key Outcomes
- Identified the relationship between horsepower and automobile pricing.
- Compared price variations across different body styles.
- Analyzed pricing differences based on fuel and engine types.
- Calculated additional performance and fuel-efficiency features.
- Examined correlations among automobile specifications.
- Compared manufacturers based on pricing and performance.
- Visualized the trade-off between vehicle performance and fuel efficiency.

## 7. How to Run the Project
1. Open Google Colab.
2. Upload the Python file.
3. Upload the preprocessed Automobile dataset.
4. Update the dataset file path if required.
5. Install the required libraries if they are not already available.
6. Run all cells to generate the analysis and visualizations.

## 8. Conclusion
This project provides a detailed analysis of automobile performance, fuel efficiency, and pricing using data visualization techniques. The visualizations help understand how different automobile specifications are related to price and efficiency. The analysis also provides insights into manufacturer-level pricing and performance comparisons, supporting a better understanding of automobile market characteristics.
