# Environmental Sensor Telemetry Analysis

## Project Overview

This project analyzes environmental sensor telemetry data collected from multiple IoT devices. The dataset includes measurements of various environmental variables such as CO (carbon monoxide), LPG, humidity, temperature, light, motion, and smoke over time. The goal of the analysis is to:

- Explore and clean the data.
- Identify patterns and correlations between variables.
- Detect anomalies and unusual readings.
- Visualize sensor readings over time and per device.
- Provide actionable insights for environmental monitoring.

---

## Dataset

The dataset contains the following columns:

| Column   | Description                                |
|----------|--------------------------------------------|
| ts       | Timestamp (Unix time)                       |
| device   | Unique device identifier                    |
| co       | Carbon monoxide measurement                 |
| humidity | Humidity percentage                          |
| light    | Light sensor (TRUE/FALSE)                   |
| lpg      | LPG gas measurement                          |
| motion   | Motion detection (TRUE/FALSE)               |
| smoke    | Smoke detection (TRUE/FALSE)                |
| temp     | Temperature in Celsius                       |

---

## Analysis Steps

The analysis followed these main steps:

1. **Load Data:** Import CSV dataset into Python using pandas.
2. **Clean Data:** Handle missing values, remove duplicates, and ensure correct data types.
3. **Convert Timestamp:** Convert Unix timestamp to human-readable datetime format.
4. **Summary Statistics:** Calculate mean, standard deviation, min, max, and quartiles.
5. **Group by Device:** Compare sensor readings per device to identify differences.
6. **Correlation Analysis:** Explore relationships between variables using correlation matrices.
7. **Anomaly Detection:** Detect outliers using Z-score method for CO, LPG, and other numeric variables.
8. **Visualization:** Create line plots, box plots, and heatmaps to visualize trends, distributions, and correlations.
9. **Interpretation & Pipeline:** Identify devices or readings that are unusual, and suggest a monitoring pipeline.
10. **Report Conclusions:** Summarize findings and provide recommendations.

---

## Key Findings

- Device `00:0f:00:70:91:0a` showed consistently higher CO and LPG readings, possibly due to environmental factors or sensor calibration issues.
- Other devices (`b8:27:eb:bf:9d:51` and `1c:bf:ce:15:ec:4d`) reported stable and expected ranges for temperature and humidity.
- A significant number of anomalies were detected: 2149 for CO and 1278 for LPG using Z-score > 3.
- Correlation analysis indicated moderate relationships between some gases and environmental conditions, but no extreme dependency was observed.

---

## Visualization

- **Line plots**: Show trends in CO, LPG, and temperature over time for each device.
- **Box plots**: Highlight distribution and outliers per device.
- **Heatmaps**: Display correlation among all numeric variables.

---

## Recommendations

- Investigate the location or calibration of device `00:0f:00:70:91:0a`.
- Continue monitoring CO and LPG readings in real-time.
- Implement automated anomaly detection pipeline for early warnings.
- Consider cross-checking environmental data with external factors (e.g., room occupancy, ventilation).

---

## Tools & Libraries

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy (for Z-score calculation)

---

## How to Use

1. Clone the repository:

```bash
git clone https://github.com/yourusername/Environmental-Sensor-Analysis.git
