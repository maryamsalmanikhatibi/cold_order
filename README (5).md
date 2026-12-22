# Cold Order Prediction

## Project Overview
This project uses machine learning to predict the quantity of cold drink orders based on the number of visitors and the temperature.

## Dataset
The notebook loads the dataset from a file named `drinks.csv`.

The code uses these columns:
- `visitors`: number of visitors
- `temp_c`: temperature in Celsius
- `cold_orders`: actual number of cold drink orders (prediction target)

Make sure `drinks.csv` is in the same working directory as the notebook before running it.

## Methodology
- Load and inspect the dataset using Pandas.
- Check for missing values and calculate basic statistics for `cold_orders`.
- Visualize the relationship between temperature and cold drink orders.
- Split the data into training and testing sets.
- Train a Linear Regression model.
- Evaluate predictions using Mean Absolute Error (MAE) and R².
- Use the `predict_orders(visitors, temp_c)` function to estimate cold drink orders for new inputs.

## Requirements
Install the Python packages listed in `requirements.txt`.

## How to Run
1. Download or clone this repository.
2. Place `drinks.csv` in the same directory as the notebook.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Open and run `cold_order (1).ipynb` in Jupyter Notebook or JupyterLab.

## Notes
This repository documents the notebook as provided. The project code has not been modified.
