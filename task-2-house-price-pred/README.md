# 📈📉 Housing Price Prediction

In this project, price prediction models are built and implemented using the Carlifonia dataset. Median house values are predicted using Ridge and Lasso models trained on multiple features.

The analysis and modeling are conducted using Python in a Jupyter Notebook, with final models saved in the `models/` folder for future use and evaluation.

## 📁 Project Structure

This will contain the file and folder setup for the project

<pre>
.
├── data/       # Dataset used (in .csv format) 
├── images/     # Model visualizations and screenshots
├── models/     # Saved trained models (pickle files)
├── notebooks/  # Jupyter Notebook for exploration and model building
└── README.md   # This file
</pre>

## 📊 Dataset

Kindly refer to `data` directory for details.

## 🚀 How to Run

1. **Clone the repository:**

```bash
git clone https://github.com/Mohammed-Hanan-Othman/datheon.git
cd datheon/task-2-house-price-pred
```

2. **Installation and Setup:**
   This assumes an anaconda environment.

3. **Open notebook**

```bash
jupyter notebook notebooks/housing-prediction.ipynb
```

4. **Run:**
   - Run all cells to reproduce the results.
   - Alternatively, create a new `.py` file and load the saved models from the `.models/` folder to make predictions.

## 🧠 Model Overview

Different models are considered as per the project:

| model_type | train_mae    | train_rmse   | train_r2 | test_mae     | test_rmse    | test_r2  |
| ---------- | ------------ | ------------ | -------- | ------------ | ------------ | -------- |
| ridge      | 49596.629672 | 68435.252585 | 0.649651 | 50757.215647 | 70263.164991 | 0.623254 |
| lasso      | 49595.220601 | 68433.968291 | 0.649665 | 50750.700769 | 70255.958249 | 0.623331 |

### Model Evaluation Visualization

1. Actual vs Predicted Values

   ![Actual vs Pred](./images/actual_vs_pred.png)

2. Residual Plots

   ![Residual Plots](./images/residual.png)

Models have been stored as pickle files in the models folder for reuse.

## 📄 License

This project is for educational purposes only. Feel free to use and share.

## 👨‍💻 Author

- GitHub: @Mohammed-Hanan-Othman
