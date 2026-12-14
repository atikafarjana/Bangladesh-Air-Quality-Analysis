# Bangladesh Air Quality Analysis (2000–2025)

## Project Overview

This project explores air quality patterns across Bangladesh using daily air quality data from 2000 to 2025. The analysis focuses on major air pollutants, seasonal variations, monthly trends, city-wise differences, and relationships among pollutants.

The project uses Python-based data analysis and statistical methods to identify patterns and understand air quality variations.

## Dataset Information

- **Dataset:** Bangladesh Air Quality Daily Cleaned
- **Time Period:** January 2000 – November 2025
- **Number of Records:** 132,947
- **Number of Cities:** 103
- **Data Frequency:** Daily
- **Data Source:** Open-Meteo-based air quality data

### Key Variables

- PM2.5
- PM10
- Carbon Monoxide (CO)
- Nitrogen Dioxide (NO2)
- Sulphur Dioxide (SO2)
- Ozone (O3)
- Air Quality Index (AQI)
- City, Date, Season, and Location Coordinates

## Project Objectives

1. Explore the overall air quality situation in the dataset.
2. Analyze monthly and seasonal air quality variations.
3. Examine long-term trends in AQI and air pollutants.
4. Compare average AQI across cities.
5. Investigate correlations among air pollutants.
6. Apply statistical hypothesis testing to examine seasonal differences.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

## Project Workflow

1. Data loading and inspection
2. Data quality assessment
3. Date and time processing
4. Descriptive statistical analysis
5. Univariate analysis
6. Time series analysis
7. Monthly and seasonal analysis
8. City-wise comparison
9. Correlation analysis
10. Friedman statistical test
11. Result interpretation and visualization

## Key Findings

- The overall mean AQI was approximately **110.16**.
- The mean PM2.5 concentration was approximately **45.37**.
- January had the highest monthly average AQI, while July had the lowest.
- Winter had the highest average AQI among the three seasons.
- Dhaka had the highest average AQI among the cities included in this dataset.
- PM2.5 and PM10 showed a strong positive correlation (approximately 0.95).
- AQI and PM2.5 also showed a strong positive correlation (approximately 0.91).
- The Friedman test indicated statistically significant seasonal differences in AQI and PM2.5.

## Visualizations

### 1. Monthly Average AQI
![Monthly Average AQI](plots/monthly_aqi.png)

### 2. Seasonal Average AQI
![Seasonal Average AQI](plots/seasonal_aqi.png)

### 3. Top 10 Cities by Average AQI
![Top 10 Cities](plots/top_10_cities.png)

### 4. Pollutant Correlation Heatmap
![Pollutant Correlation Heatmap](plots/correlation_heatmap.png)

## Important Limitations

- The dataset contains daily aggregated observations based on hourly data.
- The year 2025 contains partial-year data, ending on November 23.
- City coverage varies substantially over time. The dataset includes only one city in the earlier years, while coverage expands to 103 cities from 2022 onward.
- Therefore, long-term changes in AQI should not automatically be interpreted as nationwide improvements or deterioration.
- City-wise rankings represent only the cities available in this dataset and should not be treated as official national rankings.
- Correlation does not establish causation.
- The AQI may be calculated from pollutant measurements; therefore, its correlation with individual pollutants should be interpreted carefully.

## Conclusion

This project provides an exploratory analysis of air quality patterns in Bangladesh. The findings highlight seasonal variations, differences among cities, and relationships between major air pollutants.

The analysis also demonstrates the importance of considering data coverage and limitations when interpreting long-term environmental trends.

## Author

**Atika Farjana**

Statistics Graduate | Data Analysis and Machine Learning Enthusiast

- GitHub: [atikafarjana](https://github.com/atikafarjana)
- LinkedIn: [Atika Farjana](https://www.linkedin.com/in/atika-farjana-03534b37a/)
