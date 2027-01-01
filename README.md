# 🚗 Ford Car Price Prediction

A Machine Learning project that predicts the selling price of used Ford cars using **Linear Regression**. The project uses Python, Pandas, NumPy and Scikit-learn to explore vehicle data, preprocess features, train a regression model and estimate car prices.

## 📌 Project Overview

The objective of this project is to predict the price of a used Ford car based on its specifications and condition-related features.

The project covers:

- Dataset exploration and analysis (EDA)
- Data preprocessing
- Categorical feature encoding using One-Hot Encoding
- Numerical feature scaling using StandardScaler
- Model training using Linear Regression
- Model evaluation using regression metrics
- Prediction of prices for new Ford car details

## 📊 About the Dataset

The project uses the **Ford Used Car Dataset (`ford.csv`)**.

The dataset contains information about used Ford vehicles, including their model, manufacturing year, mileage, transmission, fuel type and selling price.

**Dataset details:**

| Attribute | Details |
|---|---|
| Dataset name | Ford Used Car Dataset |
| File format | CSV |
| Total records | 17,966 |
| Total columns | 9 |
| Target variable | `price` |
| Problem type | Regression |

### Dataset Features

| Feature | Description |
|---|---|
| `model` | Ford vehicle model |
| `year` | Manufacturing year |
| `price` | Selling price (target variable) |
| `transmission` | Transmission type |
| `mileage` | Distance driven by the vehicle |
| `fuelType` | Fuel type |
| `tax` | Vehicle road tax |
| `mpg` | Miles per gallon |
| `engineSize` | Engine capacity in litres |

### Independent and Dependent Variables

- **Independent variables (X):** model, year, transmission, mileage, fuelType, tax, mpg and engineSize.
- **Dependent variable (y):** price.

## 🛠️ Tools and Technologies Required

| Tool / Library | Purpose |
|---|---|
| Python 3.9+ | Programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and preprocessing |
| Git and GitHub | Version control and project hosting |

## ⚙️ Machine Learning Workflow

1. Load the Ford dataset using Pandas.
2. Explore the dataset using `head()`, `info()` and `describe()`.
3. Perform Exploratory Data Analysis (EDA).
4. Separate independent and dependent variables.
5. Apply One-Hot Encoding to categorical features.
6. Apply StandardScaler to numerical features.
7. Split the dataset into training and testing sets.
8. Train the Linear Regression model.
9. Evaluate model performance.
10. Predict the selling price of a new Ford car.

## 📈 Model Evaluation

The Linear Regression model is evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted prices.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving more weight to larger errors.
- **R² Score:** Measures how much variation in car prices is explained by the model.
- **Adjusted R² Score:** Adjusts R² based on the number of features and observations.

## 🚀 Setup and Installation Guide

Follow these steps to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Azhar9076/ford_car_price_predication.git
```

### 2. Navigate to the Project Folder

```bash
cd ford_car_price_predication
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 6. Run the Project

1. Open the Ford Car Price Prediction notebook.
2. Ensure `ford.csv` is in the same project directory.
3. Run the notebook cells sequentially.
4. Explore the analysis, model evaluation and price predictions.

## 📁 Project Structure

```text
ford_car_price_predication/
│
├── ford.csv
├── ford-car-price-predication.ipynb
└── README.md
```

*Note: The notebook filename above is illustrative. Use the actual filename present in your repository.*

## 🔮 Future Improvements

- Experiment with Random Forest Regressor.
- Compare multiple regression algorithms.
- Perform hyperparameter tuning.
- Improve model accuracy and reduce prediction error.
- Develop a user interface for car price prediction.

## 👨‍💻 Author

**Azahar Patel**

GitHub: [Azahar9076](https://github.com/Azahar9076)

---

⭐ If you find this project useful, consider giving the repository a star!
