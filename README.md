# Assignment 1 - Advanced Mathematics

## What This Project Does

This assignment involves working with NO2 (nitrogen dioxide) concentration data from a CSV file. The main goal is to transform the data using a sinusoidal function and then calculate some statistical parameters.

## About the Data

The data comes from `data.csv` and contains NO2 concentration measurements. I'm using the 'no2' column for this analysis, and any missing values are dropped before doing calculations.

## How It Works

### 1. Loading the Data
First, I load the CSV file using pandas and extract the NO2 column. Missing values get dropped automatically.

### 2. Calculating Transformation Parameters
Based on my registration number (102303784), I calculate two parameters:
- a_r = 0.05 * (r % 7) = 0.1
- b_r = 0.3 * ((r % 5) + 1) = 1.5

These values determine how the transformation is applied.

### 3. Transforming the Data
The original data (x) gets transformed using this formula:
```
z = x + a_r * sin(b_r * x)
```
This basically adds a sine wave pattern to the original NO2 values.

### 4. Calculating Statistics
From the transformed data, I calculate:
- Mean (μ): average value
- Variance (σ²): how spread out the data is
- Lambda (λ): calculated as 1/(2*σ²), used for distribution modeling
- Constant (c): calculated as sqrt(λ/π)

## The Code

Here's the main code used in the notebook:

```python
import pandas as pd
import numpy as np

# Load data
df = pd.read_csv("data.csv", encoding="latin1")
x = df["no2"].dropna().values

# My registration number
r = 102303784

# Calculate parameters
a_r = 0.05 * (r % 7)
b_r = 0.3 * ((r % 5) + 1)

print(f"a_r = {a_r}")
print(f"b_r = {b_r}")

# Transform the data
z = x + a_r * np.sin(b_r * x)

# Calculate statistics
mu = np.mean(z)
sigma_sq = np.var(z)
lam = 1 / (2 * sigma_sq)
c = np.sqrt(lam / np.pi)

print("\nEstimated Parameters:")
print(f"mu     = {mu}")
print(f"lambda = {lam}")
print(f"c      = {c}")
```

## Results

When I ran the code, here's what I got:

**Transformation Parameters:**
- a_r = 0.10
- b_r = 1.50

**Statistical Parameters:**
- μ (mean) = 25.813
- λ (lambda) = 0.001461
- c (constant) = 0.021565

### What These Numbers Mean

The mean value of 25.813 µg/m³ represents the average NO2 concentration after transformation. The variance is pretty high (around 342), which means the data is quite spread out - NO2 levels vary a lot in the dataset.

The lambda parameter (0.001461) is quite small, suggesting the data has a heavy-tailed distribution. This makes sense for pollution data since there can be occasional extreme values.

## Required Libraries

You'll need these Python packages:
- pandas (for reading CSV files)
- numpy (for math operations)

To install them:
```bash
pip install pandas numpy
```

If you want to create visualizations later, you might also want:
```bash
pip install matplotlib scipy
```

## Running the Code

1. Make sure `data.csv` is in the same folder as the notebook
2. Open `Assignment1_PA (1).ipynb` in Jupyter
3. Run all cells
4. The results will be printed out

## Notes

- The registration number (102303784) determines the transformation parameters
- If you use a different registration number, you'll get different a_r and b_r values
- The sinusoidal transformation adds a wave-like pattern to the data
