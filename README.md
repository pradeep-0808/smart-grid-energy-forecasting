# ⚡ ML-Based Smart Grid Energy Consumption Forecasting and Analysis System

An intelligent machine learning-based system designed to analyze historical electricity consumption patterns, compare multiple machine learning algorithms, forecast future energy demand, and monitor electricity consumption through historical and live energy readings.

The system combines data preprocessing, time-series analysis, machine learning, interactive visualization, and REST API integration to provide insights into energy consumption and support better energy management.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Problem Statement](#-problem-statement)
- [Objectives](#-objectives)
- [Key Features](#-key-features)
- [Dataset Description](#-dataset-description)
- [System Architecture](#-system-architecture)
- [Project Workflow](#-project-workflow)
- [Data Preprocessing](#-data-preprocessing)
- [Feature Engineering](#-feature-engineering)
- [Machine Learning Algorithms](#-machine-learning-algorithms)
- [Model Evaluation](#-model-evaluation)
- [Energy Forecasting](#-energy-forecasting)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Running the Application](#-running-the-application)
- [API Endpoints](#-api-endpoints)
- [Results and Analysis](#-results-and-analysis)
- [Advantages](#-advantages)
- [Limitations](#-limitations)
- [Future Enhancements](#-future-enhancements)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

Electricity consumption is continuously increasing due to population growth, industrial development, urbanization, and the increasing use of electrical appliances.

Traditional electricity management systems mainly depend on historical consumption records and conventional forecasting techniques. These approaches may not adequately capture complex consumption patterns or changing energy demand.

To address this challenge, this project introduces an **ML-Based Smart Grid Energy Consumption Forecasting and Analysis System**.

The system uses historical electricity consumption data to train and evaluate machine learning models. It analyzes consumption patterns, identifies trends, compares prediction performance, and generates future electricity consumption forecasts.

It also provides an interactive dashboard where users can upload datasets, explore historical consumption, compare machine learning models, view forecasts, and monitor energy readings.

The primary goal is to demonstrate how machine learning can be applied to smart grid data to improve electricity consumption analysis and forecasting.

## 🎯 Problem Statement

Accurate electricity demand forecasting is an important requirement for efficient power grid management.

However, predicting future electricity consumption is challenging because demand changes over time due to several factors, including:

- Daily and weekly consumption patterns.
- Seasonal variations.
- Weather conditions.
- Population and industrial activities.
- Unexpected changes in electricity usage.

Without proper analysis and forecasting, energy providers may face difficulties in planning electricity generation, distribution, and resource allocation.

Therefore, there is a need for a system that can process historical electricity consumption data, identify consumption patterns, compare prediction algorithms, and estimate future energy requirements.

This project addresses the problem using machine learning techniques and time-series analysis.

## 🎯 Objectives

1. To collect and process historical electricity consumption datasets.
2. To clean and transform raw energy consumption data.
3. To identify daily, weekly, and monthly electricity consumption patterns.
4. To implement multiple machine learning algorithms.
5. To compare model performance using evaluation metrics.
6. To forecast future electricity consumption.
7. To visualize historical and predicted energy consumption.
8. To provide dataset upload and analysis functionality.
9. To integrate a FastAPI backend for prediction and energy monitoring.
10. To provide an interactive dashboard for understanding energy consumption.

## ✨ Key Features

### 1. Dataset Management

- Upload electricity consumption datasets.
- Supports CSV and Excel dataset formats.
- Preview uploaded datasets.
- View dataset information and statistics.
- Supports historical energy consumption analysis.

### 2. Data Preprocessing

- Missing-value handling.
- Duplicate record removal.
- Date and timestamp processing.
- Data aggregation and resampling.
- Chronological sorting.
- Time-series feature generation.

### 3. Machine Learning Model Training

Implements and compares three machine learning algorithms:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

### 4. Model Comparison

- Compare multiple machine learning algorithms.
- Evaluate prediction performance.
- Display MAE, RMSE, and R² scores.
- Identify the best-performing model based on Mean Absolute Error.

### 5. Energy Consumption Forecasting

- Predict future electricity consumption.
- Generate a 7-day energy consumption forecast.
- Compare historical and predicted consumption.
- Display forecast results graphically.

### 6. Historical Energy Analysis

- Daily consumption analysis.
- Weekly consumption analysis.
- Monthly consumption analysis.
- Historical consumption trends.
- Actual versus predicted energy consumption.

### 7. Live Energy Monitoring

- Receive energy readings through API endpoints.
- Display sample or submitted meter readings.
- Generate predictions using trained models.

### 8. Interactive Dashboard

The dashboard provides different sections for:

- Dataset Upload
- ML Predictions
- Model Comparison
- Future Forecast
- Historical Analysis
- Live Monitoring
- Reports
- About Project

---

## 📂 Dataset Description

The system is designed to work with historical electricity consumption datasets.

The project has explored the following data sources:

**1. CEEW Smart Meter Dataset**

Source: Council on Energy, Environment and Water (CEEW).

The project uses aggregated Indian smart meter consumption data associated with Mathura and Bareilly.

Dataset reference:

[https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/GOCHJH](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/GOCHJH)

**2. AEP Hourly Energy Consumption Dataset**

Source: Kaggle.

Dataset: AEP Hourly Energy Consumption.

The dataset contains historical hourly electricity consumption observations.

Dataset reference:

[https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption)

**Dataset format**

The system works with datasets containing date/time information and electricity consumption values.

Example:

| Date       | Energy Consumption |
| ---------- | -----------------: |
| 2021-01-01 |             150.25 |
| 2021-01-02 |             162.40 |
| 2021-01-03 |             158.75 |
| 2021-01-04 |             171.20 |
| 2021-01-05 |             165.80 |

*The values above are illustrative examples, not actual dataset observations.*

The application processes the uploaded dataset according to its available columns and time frequency.

---

## 🏗️ System Architecture

The system follows a modular architecture consisting of a frontend, backend, data processing engine, machine learning models, database, and visualization components.

```text
             USER
               |
               v
       INTERACTIVE DASHBOARD
          (HTML, CSS, JS)
               |
               v
          FASTAPI BACKEND
               |
       +-------+--------+
       |                |
       v                v
 DATA MANAGEMENT   ENERGY ANALYSIS
       |                |
       v                v
 DATA PREPROCESSING  FEATURE ENGINEERING
       |                |
       +-------+--------+
               |
               v
       MACHINE LEARNING
               |
       +-------+--------+
       |       |        |
       v       v        v
      LR      DT       RF
       |       |        |
       +-------+--------+
               |
               v
        MODEL EVALUATION
               |
               v
        BEST MODEL SELECTION
               |
               v
       ENERGY FORECASTING
               |
       +-------+--------+
       |                |
       v                v
 HISTORICAL ANALYSIS  FUTURE PREDICTION
       |                |
       +-------+--------+
               |
               v
       CHARTS AND REPORTS
               |
               v
        USER DASHBOARD
```

---

## 🔄 Project Workflow

The project follows these major stages:

1. **Data Collection:** Obtain historical electricity consumption data from the available datasets or user uploads.

2. **Data Loading:** Read the uploaded CSV or Excel file and identify the relevant date and energy consumption columns.

3. **Data Preprocessing:** Handle missing values, duplicates, invalid records, and inconsistent timestamps.

4. **Data Transformation:** Aggregate the consumption data according to its natural time frequency.

5. **Feature Engineering:** Generate calendar-based features, lag features, and rolling statistical features.

6. **Data Splitting:** Divide the dataset into training and testing sets chronologically to preserve time order.

7. **Model Training:** Train Linear Regression, Decision Tree, and Random Forest models.

8. **Model Evaluation:** Evaluate the models using MAE, RMSE, and R².

9. **Model Selection:** Select the best-performing model based on evaluation results.

10. **Forecasting:** Generate future electricity consumption predictions.

11. **Visualization:** Display historical consumption, model comparisons, and future forecasts through interactive charts.

12. **API Integration:** Expose prediction and monitoring functionality through FastAPI endpoints.

---

## 🧹 Data Preprocessing

Data preprocessing is an important stage because raw electricity consumption datasets may contain missing values, duplicate records, inconsistent timestamps, and invalid consumption values.

The following operations are performed:

- Loading CSV and Excel files.
- Identifying date/time and energy consumption columns.
- Converting timestamps into appropriate datetime formats.
- Removing duplicate records.
- Handling missing and invalid values.
- Sorting records chronologically.
- Aggregating consumption according to the dataset frequency.
- Resampling and interpolating time-series observations when appropriate.

After preprocessing, the dataset is transformed into a structured format suitable for machine learning.

## ⚙️ Feature Engineering

Feature engineering helps machine learning models understand historical consumption patterns.

The system generates features such as:

**1. Calendar Features**

- Year
- Month
- Day
- Day of the week
- Weekend information

**2. Lag Features**

Lag features represent previously observed electricity consumption.

Examples:

- Lag 1: Previous day's consumption.
- Lag 2: Consumption from two days earlier.
- Lag 3: Consumption from three days earlier.
- Lag 7: Consumption from seven days earlier.
- Lag 14: Consumption from fourteen days earlier.

**3. Rolling Statistical Features**

Rolling features help identify recent consumption patterns.

Examples:

- Rolling Mean
- Rolling Standard Deviation
- Rolling Maximum

These features provide information about recent energy consumption trends and variations.

---

## 🤖 Machine Learning Algorithms

The project implements three supervised machine learning regression algorithms.

### 1. Linear Regression

Linear Regression is a supervised machine learning algorithm that establishes a linear relationship between input features and the target variable.

It is used as a baseline regression model for predicting electricity consumption.

**Advantages:**

- Simple to implement.
- Computationally efficient.
- Easy to interpret.
- Suitable for identifying linear relationships.

### 2. Decision Tree Regression

Decision Tree Regression uses a tree-based structure to make predictions based on feature conditions.

It divides the dataset into smaller regions and predicts energy consumption based on learned decision rules.

**Advantages:**

- Captures nonlinear relationships.
- Easy to understand and visualize.
- Handles different types of feature interactions.

### 3. Random Forest Regression

Random Forest Regression is an ensemble learning algorithm that combines multiple decision trees to produce more stable predictions.

It reduces the dependency on an individual decision tree and can capture complex relationships in electricity consumption data.

**Advantages:**

- Captures nonlinear patterns.
- Reduces overfitting compared with a single decision tree in many settings.
- Handles multiple engineered features.
- Provides feature importance information.

---

## 📊 Model Evaluation

The models are evaluated using the following performance metrics.

### Mean Absolute Error (MAE)

MAE calculates the average absolute difference between actual and predicted values.

[
MAE = \frac{1}{n}\sum\_{i=1}^{n}|y_i-\hat{y}\_i|
]

A lower MAE indicates better prediction performance.

### Root Mean Squared Error (RMSE)

RMSE calculates the square root of the average squared prediction errors.

[
RMSE = \sqrt{\frac{1}{n}\sum\_{i=1}^{n}(y_i-\hat{y}\_i)^2}
]

A lower RMSE indicates better prediction performance and gives greater weight to larger errors.

### R² Score

R² measures how well the model explains the variation in the target variable.

[
R^2 = 1-\frac{\sum(y_i-\hat{y}\_i)^2}{\sum(y_i-\bar{y})^2}
]

A higher R² generally indicates better explanatory performance.

---

## 🔮 Energy Consumption Forecasting

The system generates future electricity consumption predictions using the trained machine learning models.

The forecasting process involves:

1. Loading the trained model.
2. Retrieving the latest available historical consumption data.
3. Generating the required input features.
4. Predicting the next time-step consumption.
5. Updating historical features with the predicted value.
6. Repeating the process to generate future predictions.

The project includes a 7-day forecasting functionality.

Forecast results can be compared with historical consumption to identify potential increases or decreases in electricity demand.

---

## 💻 Technology Stack

| Category                | Technologies                     |
| ----------------------- | -------------------------------- |
| Programming Language    | Python                           |
| Machine Learning        | Scikit-learn                     |
| Data Processing         | Pandas, NumPy                    |
| Backend Framework       | FastAPI                          |
| Database                | SQLite                           |
| Frontend                | HTML, CSS, JavaScript            |
| UI Framework            | Bootstrap                        |
| Data Visualization      | Chart.js                         |
| Model Storage           | Pickle                           |
| Development Environment | Google Colab, Python Environment |
| API Testing             | FastAPI Swagger UI               |

---

## 📁 Project Structure

The application is organized into separate modules to improve maintainability and simplify development.

```text
Smart-Grid-Energy-Forecasting/
│
├── data/
│   ├── datasets/
│   ├── processed/
│   └── forecasts/
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   ├── js/
│   │   └── app.js
│   └── images/
│
├── main.py
├── engine.py
├── db.py
├── location.py
├── reports.py
├── serve.py
│
├── requirements.txt
├── run.sh
├── tests.py
│
├── smart_grid_model.pkl
├── smart_grid_energy_random_forest.pkl
│
├── smart_grid_daily_processed_data.csv
├── smart_grid_history.csv
├── smart_grid_energy_7_day_forecast.csv
│
└── README.md
```

*The structure illustrates the project's modules and generated artifacts. Include only files and directories present in your final repository.*

---

## ⚙️ Installation and Setup

Follow these instructions to run the project locally.

### Prerequisites

Install the following software:

- Python 3.9 or above.
- pip (Python package manager).
- Git.
- A code editor such as Visual Studio Code.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Smart-Grid-Energy-Forecasting
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

If dependencies are not already listed in the requirements file, the main packages include:

```bash
pip install pandas numpy scikit-learn fastapi uvicorn sqlite3
```

Note: SQLite is included with Python's standard library; it does not need to be installed using pip.

---

## 🚀 Running the Application

Start the backend application using:

```bash
python3 serve.py
```

On Windows, you can also use:

```bash
python serve.py
```

After starting the application, open the following address:

```text
http://localhost:8000
```

### API Documentation

FastAPI automatically provides interactive API documentation.

Swagger UI:

```text
http://localhost:8000/docs
```

Alternative API documentation:

```text
http://localhost:8000/redoc
```

---

## 🔗 API Endpoints

The backend provides REST API endpoints for dataset management, preprocessing, model training, prediction, forecasting, and energy monitoring.

### Dataset Management

| Method | Endpoint           | Description                          |
| ------ | ------------------ | ------------------------------------ |
| POST   | `/upload-dataset/` | Upload an energy consumption dataset |
| GET    | `/datasets`        | Retrieve available datasets          |
| GET    | `/dataset/info`    | Retrieve dataset information         |
| GET    | `/dataset/preview` | Preview dataset records              |
| POST   | `/preprocess/`     | Preprocess uploaded data             |
| POST   | `/seed-dataset`    | Load a bundled sample dataset        |

### Machine Learning

| Method | Endpoint                          | Description                              |
| ------ | --------------------------------- | ---------------------------------------- |
| POST   | `/train-models/`                  | Train machine learning models            |
| GET    | `/model-comparison/`              | Retrieve model comparison results        |
| POST   | `/predict/`                       | Generate energy consumption predictions  |
| POST   | `/forecast/`                      | Generate future energy forecasts         |
| GET    | `/forecast/history-vs-prediction` | Retrieve historical and predicted values |

### Live Energy Monitoring

| Method | Endpoint             | Description                               |
| ------ | -------------------- | ----------------------------------------- |
| GET    | `/live-api/readings` | Retrieve energy readings                  |
| POST   | `/live-api/predict`  | Generate predictions through the live API |

*These endpoints describe the project API functionality discussed during development. Check the running FastAPI application's `/docs` page for the exact request parameters and response schemas.*

---

## 📈 Results and Analysis

The following results were obtained from the reported 885-row daily-data experiment using 17 engineered features and a chronological training/testing split.

### Model Performance Comparison

| Algorithm         |     MAE | R² Score |
| ----------------- | ------: | -------: |
| Linear Regression | 52.0078 |   0.6920 |
| Decision Tree     | 80.0945 |   0.3609 |
| Random Forest     | 55.5424 |   0.6593 |

### Performance Analysis

**Linear Regression**

- Achieved the lowest MAE of 52.0078.
- Obtained the highest R² score of 0.6920.
- Delivered the best overall performance among the three evaluated models in this experiment.

**Decision Tree Regression**

- Achieved an MAE of 80.0945.
- Obtained an R² score of 0.3609.
- Performed less effectively than the other two models in this experiment.

**Random Forest Regression**

- Achieved an MAE of 55.5424.
- Obtained an R² score of 0.6593.
- Demonstrated competitive prediction performance.

### Best Performing Model

Based on the reported evaluation results, **Linear Regression** achieved the best performance because it produced the lowest Mean Absolute Error and the highest R² score.

However, model performance can change depending on the dataset, preprocessing methods, selected features, and training configuration.

---

## 🌟 Advantages

- Supports historical electricity consumption analysis.
- Provides machine learning-based energy forecasting.
- Compares multiple regression algorithms.
- Uses time-series feature engineering.
- Provides interactive data visualization.
- Supports dataset uploading and preprocessing.
- Offers historical and future consumption analysis.
- Integrates REST APIs through FastAPI.
- Uses SQLite for lightweight database management.
- Helps understand energy demand patterns.

---

## ⚠️ Limitations

- Prediction performance depends on the quality and availability of historical data.
- Unexpected changes in energy consumption may affect forecasting accuracy.
- Forecasts based on historical observations cannot guarantee actual future demand.
- The quality of predictions depends on the selected features and training data.
- Live monitoring functionality depends on receiving actual or sample energy readings through the API.
- The system is primarily designed as an academic forecasting and analysis prototype rather than a production-grade electricity grid management platform.

---

## 🔮 Future Enhancements

The following improvements can extend the capabilities of the system:

1. Integrate real-time smart meter data.
2. Add weather-related features such as temperature and humidity.
3. Implement advanced forecasting algorithms such as XGBoost and LSTM.
4. Improve forecasting accuracy through hyperparameter tuning.
5. Introduce explainable AI techniques for understanding model predictions.
6. Add location-based energy consumption analysis.
7. Implement user authentication and role-based access.
8. Generate downloadable PDF and Excel reports.
9. Deploy the application on a cloud platform.
10. Integrate larger smart grid datasets for improved analysis.

---

## 📝 Conclusion

The **ML-Based Smart Grid Energy Consumption Forecasting and Analysis System** demonstrates the application of machine learning and time-series analysis in electricity consumption forecasting.

The system processes historical energy consumption data, performs feature engineering, trains multiple regression algorithms, compares their performance, and generates future electricity demand predictions.

By integrating Linear Regression, Decision Tree Regression, and Random Forest Regression with an interactive dashboard and FastAPI backend, the project provides a unified environment for energy consumption analysis and forecasting.

The experimental results demonstrate that machine learning techniques can identify useful patterns in historical electricity consumption data and support data-driven energy demand analysis.

This project provides a foundation for developing more advanced intelligent energy management and smart grid forecasting systems.

---

## 👨‍💻 Author

**Your Name**

GitHub: [https://github.com/pradeep-0808](https://github.com/pradeep-0808)

Deployment-link: https://smart-grid.pradeepgartam.workers.dev

---

## 📜 License

This project is developed for academic and educational purposes.

A license can be added to define the terms under which others may use, modify, and distribute this project.

---

⭐ If you find this project interesting, consider giving the repository a star!
