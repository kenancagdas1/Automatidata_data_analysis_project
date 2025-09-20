# Automatidata Taxi Fare Prediction Project

## 📊 Project Overview

This project analyzes 2017 Yellow Taxi Trip Data from New York City to build a machine learning model for predicting taxi fare amounts. The analysis includes comprehensive data exploration, feature engineering, and linear regression modeling.

## 🎯 Objectives

- Analyze NYC taxi trip data to understand fare patterns
- Build a predictive model for taxi fare amounts
- Identify key factors that influence taxi fares
- Create visualizations to understand data relationships

## 📈 Key Findings

- **Model Performance**: R² score of 0.845 on the full dataset
- **Key Predictors**: Mean distance, mean duration, and rush hour indicators
- **Data Quality**: 22,699 trips with no missing values after preprocessing
- **Outlier Handling**: Implemented IQR-based outlier imputation

## 🛠️ Technical Approach

### Data Preprocessing
- Converted datetime columns to proper format
- Created duration feature from pickup/dropoff times
- Engineered mean distance and duration features by pickup/dropoff location pairs
- Implemented rush hour detection (6-10 AM, 4-8 PM weekdays)
- Applied outlier imputation using IQR method

### Feature Engineering
- **Mean Distance**: Average trip distance for each pickup/dropoff combination
- **Mean Duration**: Average trip duration for each pickup/dropoff combination
- **Rush Hour**: Binary indicator for peak travel times
- **Vendor ID**: One-hot encoded taxi vendor information

### Model Development
- **Algorithm**: Linear Regression with StandardScaler
- **Train/Test Split**: 80/20 split with random state for reproducibility
- **Evaluation Metrics**: R², MAE, MSE, RMSE
- **Cross-validation**: Model performance validated on test set

## 📊 Results

### Model Performance Metrics
- **R² Score**: 0.845 (84.5% variance explained)
- **Mean Absolute Error**: $2.18
- **Root Mean Square Error**: $4.14

### Key Insights
- For every 1 mile traveled, fare increases by approximately $2.00
- Rush hour trips show different fare patterns
- Distance and duration are highly correlated predictors
- Model performs well with minimal overfitting

## 📁 Project Structure

```
automatidata-taxi-fare-prediction/
├── Automatidata_data_analysis_project.ipynb  # Main analysis notebook
├── README.md                                  # Project documentation
├── requirements.txt                           # Python dependencies
└── .gitignore                                # Git ignore file
```

## 🚀 Getting Started

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- Required Python packages (see requirements.txt)

### Installation
1. Clone this repository
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset: `2017_Yellow_Taxi_Trip_Data.csv`
4. Open and run the Jupyter notebook

### Usage
1. Place the CSV data file in the same directory as the notebook
2. Run all cells in the notebook sequentially
3. The model will be trained and evaluated automatically

## 📊 Data Description

The dataset contains 22,699 taxi trips with the following key features:
- **Trip Information**: Pickup/dropoff times, locations, distance
- **Fare Details**: Fare amount, tips, tolls, taxes
- **Passenger Info**: Passenger count, payment type
- **Vendor Info**: Taxi vendor identification

## 🔍 Analysis Highlights

### Data Quality
- No missing values in the dataset
- No duplicate records found
- Outliers handled using IQR-based imputation

### Feature Relationships
- Strong positive correlation between distance and fare amount
- Duration shows moderate correlation with fare amount
- Rush hour indicator provides additional predictive power

### Model Validation
- Residual analysis shows normal distribution around zero
- No clear patterns in residual plots indicating good model fit
- Predictions vs actual values show strong linear relationship

## 📈 Visualizations

The notebook includes comprehensive visualizations:
- Box plots for outlier detection
- Correlation heatmaps
- Scatter plots with regression lines
- Residual analysis plots
- Pair plots for feature relationships

## 🤝 Contributing

This project was developed as part of a data analysis course. Feel free to:
- Fork the repository
- Submit issues or suggestions
- Create pull requests for improvements

## 📄 License

This project is for educational purposes. Please ensure you have proper permissions for any commercial use of the data or code.

## 👨‍💻 Author

Developed as part of the Automatidata data analysis project.

---

*For questions or feedback, please open an issue in this repository.*
