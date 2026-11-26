## Exploratory Data Analysis (EDA) & Noise Reduction

This module is responsible for analyzing the processed Azure Predictive Maintenance dataset and improving sensor signal quality before feature engineering and machine learning.

### Exploratory Data Analysis

The following analyses were performed on the processed dataset:

- Dataset overview and quality assessment
- Missing value analysis
- Class imbalance analysis
- Sensor distribution analysis
- Correlation heatmap
- Outlier analysis
- Failure vs healthy machine comparison
- Error frequency analysis
- Maintenance analysis
- Machine-wise failure analysis
- Time-series visualization

### Key Findings

- The dataset contains approximately 876,100 hourly observations collected from 100 industrial machines.
- The target variable (`failure_within_24h`) is highly imbalanced, with approximately 2% positive observations.
- Sensor variables exhibit weak correlations, indicating that each sensor contributes unique information.
- Machines approaching failure generally show increased voltage, pressure, and vibration readings, while rotational speed tends to decrease.
- Error events occur significantly more frequently before machine failures.

### Noise Reduction

To improve signal quality while preserving failure-related patterns, three denoising techniques were evaluated:

1. Moving Average (MA)
2. Exponential Moving Average (EMA)
3. Savitzky–Golay Filter

### Results

All three techniques successfully reduced high-frequency fluctuations in the sensor signals. However:

- Moving Average produced excessive smoothing and removed several important peaks.
- EMA improved smoothness but introduced slight lag.
- Savitzky–Golay filtering provided the best balance between noise reduction and preservation of sensor trends.

### Selected Method

Savitzky–Golay filtering was selected as the final denoising technique because it reduced random sensor noise while preserving degradation patterns that are important for predictive maintenance.

### Outputs

- EDA visualizations and observations
- Noise reduction comparison plots
- Denoised sensor dataset (`sensor_denoised.parquet`)
- Documentation and analysis reports
