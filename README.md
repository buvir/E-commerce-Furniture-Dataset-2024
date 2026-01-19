# E-commerce Furniture Sales Analysis & Demand Prediction (2024)

## 📌 Project Overview
This project analyzes an e-commerce furniture dataset scraped from AliExpress to understand
pricing patterns, shipping impact, and customer demand. The project also builds
machine learning models to predict the number of units sold based on product features.

## 📊 Dataset Description
- Source: AliExpress (Ethically collected)
- Records: ~2000 products
- Features:
  - productTitle
  - price
  - originalPrice (partially missing)
  - sold
  - tagText (shipping info)

## 🎯 Objectives
- Perform Exploratory Data Analysis (EDA)
- Clean and preprocess raw e-commerce data
- Analyze the impact of pricing and shipping on sales
- Build regression models to predict product sales
- Compare Linear Regression and Random Forest performance

## 🧠 Techniques Used
- Data Cleaning & Feature Engineering
- Label Encoding
- Exploratory Data Analysis (EDA)
- Machine Learning (Regression)
- Model Evaluation (MSE, R²)

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## 📈 Results Summary
- Products with Free Shipping sell significantly more
- Lower-priced items show higher sales volume
- Random Forest outperformed Linear Regression

## 📂 Project Structure

project/
│── data/
│ └── ecommerce_furniture_dataset_2024.csv
│── notebook/
│ └── ecommerce_furniture_analysis.ipynb
│── docs/
│ └── Project_Documentation.pdf
│── slides/
│ └── Project_Presentation.pptx
│── .gitignore
│── requirements.txt
│── README.md


project/
│── data/
│ └── ecommerce_furniture_dataset_2024.csv
│── notebook/
│ └── ecommerce_furniture_analysis.ipynb
│── docs/
│ └── Project_Documentation.pdf
│── slides/
│ └── Project_Presentation.pptx
│── .gitignore
│── requirements.txt
│── README.md

```
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter noteboo
```

📌 Conclusion

This project demonstrates how e-commerce data can be leveraged to extract business insights
and build predictive models for demand forecasting.
