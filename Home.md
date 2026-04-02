Welcome to the ML-data-for-reliability- wiki!
## Code Overview

This repository includes a complete workflow for training, evaluating, and analyzing machine learning models on photonic device reliability data. Each script has a specific purpose as described below:

### 1. `run_experiment.py`
This is the main script to run:
- Trains and tunes multiple models on different feature sets
- Evaluates performance using regression metrics
- Tracks the best model
- Saves results including plots and summary reports

---

### 2. `feature_sets.py`
Defines and groups all input feature sets used for model training and evaluation. Features are organized by focus area.  

| Feature Name           | Description             | Manuscript Reference |
|------------------------|------------------------|--------------------|
| `location_wafer`       | Wafer location          | LC                 |
| `Milestone`            | Measurement milestone   | tstress            |
| `Ith0`                 | Ith at time 0 hrs       | Ith0               |
| `Ith24`                | Ith at time 24 hrs      | Ith24              |
| `Ith48`                | Ith at time 48 hrs      | Ith48              |
| `current stress`       | Applied stress          | Jstress            |
| `ParameterID`          | Gain medium length      | LG                 |
| `Current stress factor`| Stress factor           | CCS                |

---

### 3. `split_strategies.py` (in `utils/`)
Provides methods for splitting data into train/test sets:
- Random splits with stratification
- Group-based splits preserving laser ID

---

### 4. `data_prep.py`
- Ensures the output directory exists
- Loads CSV data into a clean DataFrame
- Includes basic error handling

---

### 5. `metrics.py`
- Computes regression metrics
- Provides `scikit-learn` compatible scorers for model evaluation and hyperparameter tuning

---

### 6. `models.py`
- Defines standard regression models:
  - Tree-based (Random Forest, Gradient Boosting)
  - Neural Networks
  - Linear Regression
- Defines hybrid ensemble models
- Includes scaling and parameter grids for both local testing and HPC hyperparameter tuning

---

### 7. `plotting.py`
- Creates regression plots
- Generates milestone-based relative error plots
- Color-codes deviations
- Differentiates train/test datasets in the plots

---

### 8. `reporting.py`
- Saves the best model
- Generates CSV and text summaries comparing models:
  - Feature sets
  - Metrics
  - Rankings
  - Hyperparameters

---

### Note on Data
- `data.csv` is **synthetically generated** for demonstration purposes  
- Feel free to replace it with your own dataset 😊
