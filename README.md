# House Prices – Advanced Regression Techniques

## 📌 Project Overview
This project focuses on predicting house prices using advanced regression techniques
on the Kaggle House Prices dataset. The goal is to preprocess the data, apply regression
models, and evaluate their performance.

## 🧠 Methodology
- Data cleaning and preprocessing
- Feature engineering
- Model training using regression algorithms
- Performance evaluation

## 🛠 Tools & Libraries
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## 📂 Project Structure
- `ADREG.ipynb` – Main Jupyter notebook
- `train.csv` – Training dataset
- `test.csv` – Test dataset
- `output.csv` – Model predictions
- `data_description.txt` – Dataset description

## 📊 Results
The trained regression model successfully predicts house prices with reasonable accuracy.
Further tuning and ensemble methods can improve performance.

## 🚀 How to Run
1. Clone the repository
2. Open `ADREG.ipynb`
3. Install required libraries
4. Run all cells

## 👤 Author
**Abdurrab Nizamuddeen**  
Data Science Enthusiast

---

## Project Overview
This project aims to predict house prices using advanced regression techniques on the
Kaggle House Prices dataset. The dataset contains various features about the houses,
and the challenge is to build a model that can accurately predict the price of a house
based on these features.

## Prerequisites
Before running the project, ensure you have the following installed:
- Python 3.6 or higher
- Pip package manager

## Installation
To install the required libraries, run the following command:
```
pip install -r requirements.txt
```

## Usage
To use this project, follow these steps:
1. Download the dataset from Kaggle and place the `train.csv` and `test.csv` files in the
   project directory.
2. Open the `ADREG.ipynb` notebook.
3. Run the cells in order to preprocess the data, train the model, and make predictions.
4. The predictions will be saved in the `output.csv` file.

🧠 Feature Engineering

Key engineered features include:

House age & renovation age

Total square footage (basement + floors)

Weighted bathroom count

Binary amenity flags (garage, basement, pool)

Ordinal quality mappings

Neighborhood price encoding

Log transformation of skewed numerical features



🧪 Models & Validation
| Model                | CV RMSE     |
| -------------------- | ----------- |
| Ridge Regression     | ~0.1279     |
| Lasso Regression     | ~0.1269     |
| XGBoost (tuned)      | ~0.1230     |
| **CatBoost (tuned)** | **~0.1207** |

🗂 Project Structure
house-prices/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│
├── src/
│   ├── preprocessing.py
│   ├── features.py
│   ├── train.py
│
├── notebooks/
│   └── eda.ipynb
│
├── models/
├── requirements.txt
└── README.md
