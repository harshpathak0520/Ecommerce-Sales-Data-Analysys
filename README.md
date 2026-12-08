# 🛒 E-Commerce Sales Data Analysis & Profit Prediction

## 📌 Overview

E-Commerce Sales Data Analysis & Profit Prediction is a Machine Learning project that analyzes historical e-commerce sales data and predicts whether an order will generate High Profit or Low Profit.

The project uses customer information, product categories, order quantities, discounts, shipping costs, delivery time, and other relevant features to identify factors affecting business profitability.

An interactive Streamlit application allows users to enter order details and receive profit predictions.

## 🎯 Objectives

- Analyze e-commerce sales data.
- Identify sales and profitability trends.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Build Machine Learning classification models.
- Predict High Profit and Low Profit orders.
- Support better business decisions through data analysis.

## 🚀 Features

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Outlier Detection
- Feature Engineering
- Feature Scaling and Encoding
- Machine Learning Model Training
- Model Evaluation and Comparison
- Feature Importance Analysis
- Interactive Streamlit Dashboard
- Real-Time Profit Prediction

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data Analysis |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Joblib | Model Serialization |
| Streamlit | Web Application |

## 🤖 Machine Learning Models

The project explores different classification algorithms:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting Classifier

**Final Prediction Model:** Gradient Boosting Classifier.

## 📂 Dataset

The project uses the `shopkart_sales_dataset.csv` dataset.

Important features include:

- Customer Age
- Gender
- City
- Product Category
- Quantity
- Unit Price
- Discount
- Shipping Cost
- Delivery Days
- Customer Rating
- Order Date

**Target Variable:** `Profit_Category`

The model classifies orders into:

- High Profit
- Low Profit

## 📁 Project Structure

```text
Ecommerce-Sales-Data-Analysys/
│
├── shopkart_sales_dataset.csv
├── shopkart_sales_dataset.py
├── gradient_boosting_model.pkl
├── scaler.pkl
├── requirements.txt
├── Project Requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/harshpathak0520/Ecommerce-Sales-Data-Analysys.git
```

### Step 2: Open the Project Directory

```bash
cd Ecommerce-Sales-Data-Analysys
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Run the Application

```bash
streamlit run shopkart_sales_dataset.py
```

### Step 7: Open in Browser

```text
http://localhost:8501
```

## 🖥️ Application Workflow

1. Open the Streamlit application.
2. Enter customer and order information.
3. Select product category and other relevant details.
4. Enter discount, shipping cost, and delivery days.
5. Submit the information.
6. Get the predicted profit category.

## 📊 Model Evaluation

Machine Learning models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

These metrics help assess the classification performance of the models.

## 🔮 Future Scope

- Improve model performance through hyperparameter tuning.
- Add interactive sales analytics dashboards.
- Implement sales forecasting.
- Add customer segmentation.
- Integrate real-time e-commerce data.
- Deploy the application online.
- Add SHAP-based model explainability.

## 👨‍💻 Author

**Harsh Pathak**

GitHub: [harshpathak0520](https://github.com/harshpathak0520)

Project Repository: [E-Commerce Sales Data Analysis](https://github.com/harshpathak0520/Ecommerce-Sales-Data-Analysys)

## ⭐ Show Your Support

If you find this project useful, please give it a ⭐ on GitHub!

----

**Developed with Python, Machine Learning & Streamlit.**
