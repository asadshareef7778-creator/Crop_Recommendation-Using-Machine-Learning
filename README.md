# AI-Based Crop Recommendation System

An intelligent Machine Learning-based Crop Recommendation System that predicts the most suitable crop for cultivation using soil nutrients and environmental conditions.

The system uses the XGBoost Classifier to recommend crops based on:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Soil pH
- Rainfall

This project helps farmers and researchers make data-driven agricultural decisions for improved productivity and efficient resource management.

------------------------------------------------------------

# Features

- Crop recommendation using Machine Learning
- Multi-class crop classification
- High accuracy with XGBoost
- Label encoding for crop categories
- Model saving using Joblib
- Simple prediction function for real-world usage
- Performance evaluation with classification metrics

------------------------------------------------------------

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Joblib

------------------------------------------------------------

# Dataset Features

N             -> Nitrogen content in soil
P             -> Phosphorus content in soil
K             -> Potassium content in soil
temperature   -> Temperature in °C
PH            -> Soil pH value
rainfall      -> Rainfall in mm

Target Variable:
- Crop Name

------------------------------------------------------------

# Machine Learning Model

The project uses the XGBoost Classifier for multi-class crop prediction.

Model Parameters:

- n_estimators = 300
- max_depth = 6
- learning_rate = 0.1
- subsample = 0.8
- colsample_bytree = 0.8
- objective = multi:softmax

------------------------------------------------------------

# Project Workflow

1. Load dataset using Pandas
2. Remove unnecessary columns
3. Split features and target labels
4. Encode crop labels using LabelEncoder
5. Split data into training and testing sets
6. Train the XGBoost model
7. Evaluate model performance
8. Predict suitable crops
9. Save trained model and encoder

------------------------------------------------------------

# Installation

Clone the repository:

git clone https://github.com/your-username/crop-recommendation-system.git

Move into the project folder:

cd crop-recommendation-system

Install dependencies:

pip install pandas numpy scikit-learn xgboost joblib

------------------------------------------------------------

# Run the Project

python crop_recommendation.py

------------------------------------------------------------

# Example Prediction

Input:

N = 90
P = 42
K = 43
Temperature = 20.8
PH = 6.5
Rainfall = 202.9

Output:

Recommended Crop: rice

------------------------------------------------------------

# Model Evaluation

The model performance is evaluated using:

- Accuracy Score
- Classification Report

------------------------------------------------------------

# Saved Files

The trained model and label encoder are saved as:

- crop_recommendation_xgb.pkl
- crop_label_encoder.pkl

These files can later be used for deployment in web or mobile applications.

------------------------------------------------------------

# Future Improvements

- Flask/Django web application
- Streamlit dashboard
- Real-time weather API integration
- Mobile application support
- Deep Learning models for better accuracy

------------------------------------------------------------

# Applications

- Smart Farming
- Precision Agriculture
- Crop Planning
- Agricultural Research
- Decision Support Systems

------------------------------------------------------------

# Author

Asad Shareef
