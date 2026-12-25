# Bengaluru House Price Prediction

## Project Overview

This project is a Machine Learning-based web application that predicts residential property prices in Bengaluru using housing data and a trained Ridge Regression model.

The application allows users to enter property details such as location, BHK, number of bathrooms, and total square footage to obtain an estimated house price.

The project demonstrates the complete workflow of building a machine learning application, from data preparation and model training to deployment through a Flask web interface.

## Features

- House price prediction based on property characteristics.
- Location-based price estimation.
- Data cleaning and preprocessing.
- Machine Learning model training using Ridge Regression.
- Interactive web interface built with Flask.
- Integration of a saved model for real-time predictions.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Scikit-learn | Machine Learning |
| Flask | Web application and backend |
| HTML / CSS | Frontend interface |
| Jupyter Notebook | Model development and experimentation |
| uv | Python package and dependency management |

## Machine Learning Workflow

1. **Data Collection:** Load the Bengaluru housing dataset.
2. **Data Cleaning:** Prepare the dataset for model training.
3. **Data Preprocessing:** Process housing features for machine learning.
4. **Model Training:** Train a Ridge Regression model.
5. **Model Serialization:** Save the trained model for later use.
6. **Web Application:** Integrate the trained model with Flask.
7. **Prediction:** Accept user inputs and return estimated house prices.

## Project Structure

```text
ML-house-price-prediction/
│
├── src/
│   └── ml_house_price_prediction/
│
├── templates/
│   └── index.html
│
├── Bengaluru_House_Data.csv
├── Cleaned_data.csv
├── RidgeModel.pkl
│
├── training.ipynb
├── main.py
│
├── pyproject.toml
├── uv.lock
├── requirements.txt
├── .python-version
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/SoumyaJain1407/ML-house-price-prediction.git
```

### 2. Navigate to the project directory

```bash
cd ML-house-price-prediction
```

### 3. Install dependencies using uv

```bash
uv sync
```

This creates the virtual environment and installs the dependencies specified in the project configuration.

### 4. Run the application

```bash
uv run python main.py
```

### 5. Open the application

Visit the following URL in your browser:

```text
http://127.0.0.1:5001
```

## Input Features

The application accepts the following inputs:

| Feature | Description |
|---|---|
| Location | Location of the property in Bengaluru |
| BHK | Number of bedrooms |
| Bath | Number of bathrooms |
| Total Sqft | Total area of the property in square feet |

## Model Information

- **Problem Type:** Supervised Machine Learning
- **Learning Task:** Regression
- **Algorithm:** Ridge Regression
- **Model Storage:** Pickle (`RidgeModel.pkl`)
- **Prediction Output:** Estimated house price

Ridge Regression is a regularized version of Linear Regression that uses L2 regularization to reduce the impact of large model coefficients.

## Dependency Management

This project uses uv to manage Python dependencies.

- `pyproject.toml` – Project configuration and dependency declarations.
- `uv.lock` – Exact resolved dependency versions.
- `requirements.txt` – Conventional Python dependency list.
- `.venv` – Local virtual environment.

Useful commands:

```bash
uv add package_name
uv remove package_name
uv sync
uv lock
uv run python main.py
```

## Learning Outcomes

- Understanding the Machine Learning project lifecycle.
- Data cleaning and preprocessing.
- Implementing Ridge Regression.
- Working with Pandas and NumPy.
- Saving and loading trained ML models using Pickle.
- Integrating Machine Learning models with Flask.
- Building a web interface for ML predictions.
- Managing Python environments and dependencies using uv.

## Future Improvements

- Compare multiple regression algorithms.
- Perform hyperparameter tuning.
- Improve model evaluation and prediction accuracy.
- Add visualizations for housing data analysis.
- Improve frontend design and user experience.

---

**Repository:** [ML-house-price-prediction](https://github.com/SoumyaJain1407/ML-house-price-prediction)
