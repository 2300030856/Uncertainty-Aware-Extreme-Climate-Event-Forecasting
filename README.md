# Uncertainty-Aware Extreme Climate Event Forecasting

### Heatwave Intelligence System

A machine learning-based research prototype for next-day heatwave prediction using historical weather data and a comparative analysis of CNN, LightGBM, and Hybrid CNN–LightGBM models.

---

## 1. Project Overview

Extreme heat events, particularly heatwaves, have significant effects on human health, agriculture, energy consumption, and the environment. Predicting these events is challenging because heatwaves are relatively rare compared with normal weather conditions.

**Uncertainty-Aware Extreme Climate Event Forecasting** focuses on developing and evaluating machine learning models for next-day heatwave prediction using historical Bangladesh weather data.

The project implements three prediction approaches:

- Convolutional Neural Network (CNN)
- LightGBM
- Hybrid CNN–LightGBM

The system processes historical weather observations, generates seven-day input sequences, predicts the probability of a heatwave on the following day, and provides model performance comparisons through a web-based interface.

The project also investigates probability calibration and prediction reliability, particularly for rare extreme climate events.

## 2. Project Objectives

- Prepare and preprocess historical weather data for heatwave prediction.
- Develop CNN, LightGBM, and Hybrid CNN–LightGBM models.
- Predict next-day heatwave probabilities using seven consecutive days of weather observations.
- Compare model performance using classification and evaluation metrics.
- Investigate probability calibration and prediction reliability.
- Develop a web interface for uploading datasets, selecting models, and viewing predictions.

## 3. Research Problem and Motivation

Machine learning models can produce inaccurate or poorly calibrated probabilities when predicting rare extreme climate events. Class imbalance and changes in weather patterns can affect prediction reliability.

This project focuses on comparing different machine learning approaches and investigating whether probability calibration can improve the reliability of predicted heatwave probabilities.

## 4. System Architecture

The system consists of three main components:

1. **Data Processing:** Historical weather data is cleaned, prepared, and transformed into seven-day sequences.
2. **Machine Learning Models:** CNN, LightGBM, and Hybrid CNN–LightGBM models generate next-day heatwave predictions.
3. **Web Application:** A React frontend communicates with a Flask backend to process uploaded data and display prediction results and model comparisons.

### Overall Workflow

Historical Weather Data → Data Preprocessing → Seven-Day Sequence Generation → Model Prediction → Performance Evaluation → Web Dashboard

## 5. Machine Learning Models

### 5.1 CNN

The CNN model processes sequential weather observations containing seven days and 18 features per day.

**Input Shape:** 7 × 18

### 5.2 LightGBM

LightGBM uses gradient boosting decision trees to predict heatwave events using flattened weather input features.

**Input Features:** 126

### 5.3 Hybrid CNN–LightGBM

The hybrid model combines features extracted by the CNN with the original weather features. The resulting feature representation is passed to LightGBM for final prediction.

- CNN-extracted features: 32
- Original weather features: 126
- Total input features: 158

## 6. Dataset and Preprocessing

The project uses historical Bangladesh weather data covering approximately 2020–2024.

The dataset contains 18 weather-related input features, including:

- Minimum, maximum, and average temperature
- Wind speed and wind direction
- Relative humidity
- Surface pressure
- Specific humidity
- Precipitation
- Solar radiation-related features
- Seasonal features

Dry and humid heatwave labels are combined into a single heatwave target.

### Data Preparation

- Missing-value and duplicate-record checks
- Weather feature preparation
- Heatwave target generation
- Seven-day sequence construction
- Feature scaling
- Class-weighting techniques to address class imbalance

### Chronological Data Split

| Dataset | Period |
|---|---|
| Training | 2020–2021 |
| Validation | 2022 |
| Testing | 2023–2024 |

The feature scaler is fitted using training data to prevent data leakage.

## 7. Performance Evaluation

The implemented models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average Precision
- False-alarm counts

Probability calibration and reliability analysis are additional research components.

Planned reliability evaluation includes:

- Platt Scaling
- Isotonic Regression
- Brier Score
- Expected Calibration Error (ECE)
- Reliability diagrams

These calibration and reliability analyses should be considered ongoing until their implementation and evaluation are completed.

## 8. Technology Stack

### Machine Learning and Data Processing
- Python
- TensorFlow / Keras
- LightGBM
- Scikit-learn
- Pandas
- NumPy
- Jupyter Notebook

### Backend
- Python
- Flask
- Flask-CORS

### Frontend
- React.js
- Vite
- JavaScript
- Chart.js

### Development Tools
- Visual Studio Code
- Git
- GitHub

## 9. Project Structure

```text
capstone_project/
│
├── heatwave_artifacts/
│   ├── cnn_model.keras
│   ├── hybrid_cnn_feature_extractor.keras
│   ├── hybrid_lightgbm_model.txt
│   ├── lightgbm_model.txt
│   └── notebook_artifacts.joblib
│
├── Heatwave_React_Vite_Frontend/
│   ├── frontend/
│   └── backend/
│
├── CNN_LightGBM_Heatwave_Bangladesh.ipynb
│
├── Weather_Forecasting_C2R-99_CLIMATE-44.pdf
│
├── .gitignore
└── README.md
```

## 10. Application Features

- CSV weather dataset upload
- Selection of individual prediction models
- CNN, LightGBM, and Hybrid CNN–LightGBM predictions
- Next-day heatwave probability generation
- Predicted heatwave classification
- Model performance comparison
- Charts and tabular result presentation
- Backend connection status and error handling

## 11. Installation and Execution

### Prerequisites

Install the following before running the application:

- Python
- Node.js and npm
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone https://github.com/2300030856/Uncertainty-Aware-Extreme-Climate-Event-Forecasting.git
```

Navigate into the project:

```bash
cd Uncertainty-Aware-Extreme-Climate-Event-Forecasting
```

### Step 2: Start the Python Backend

Open a terminal and navigate to the backend directory:

```bash
cd Heatwave_React_Vite_Frontend/backend
```

Install the required Python packages using the project's dependency file, if provided:

```bash
pip install -r requirements.txt
```

Start the Flask backend:

```bash
python app.py
```

### Step 3: Start the React Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd Heatwave_React_Vite_Frontend/frontend
```

Install frontend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal to access the application.

**Note:** The backend and frontend must both be running for the complete application workflow.

## 12. Backend API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Checks backend availability. |
| GET | `/api/metadata` | Provides model and system information. |
| GET | `/api/comparison` | Retrieves model comparison information. |
| POST | `/api/predict` | Generates heatwave predictions. |

## 13. Project Limitations

- The current experiments focus on Bangladesh weather data.
- The system uses historical weather observations rather than live weather feeds.
- Class imbalance and prediction uncertainty remain important challenges.
- Detailed probability calibration and temporal reliability analysis are ongoing.
- The application is a local research prototype and is not deployed as a production forecasting service.
- Predictions are not official meteorological warnings.

## 14. Future Enhancements

- Complete probability calibration and reliability evaluation.
- Perform detailed temporal distribution-shift analysis.
- Evaluate the models using additional regional climate datasets.
- Improve model reproducibility and prediction performance.
- Integrate live weather data after appropriate validation.
- Explore cloud deployment and improved system scalability.
- Extend the framework to other extreme climate events, such as heavy rainfall.

## 15. Research Significance

The project explores the use of machine learning for extreme climate event forecasting, with particular attention to rare-event prediction and probability reliability.

By comparing CNN, LightGBM, and Hybrid CNN–LightGBM approaches, the system provides an experimental framework for studying next-day heatwave prediction and the reliability of model-generated probabilities.

## 16. Team Members

| Name | Role |
|---|---|
| ADDEPALLI MANOGHNA | Team Lead |
| KOLA ROSHINI DEVI | Team Member |
| C. KIRAN KUMAR | Team Member |

**Institution:** Koneru Lakshmaiah Education Foundation (KL University)

**Academic Year:** 2026–2027

---

## 17. Disclaimer

This project is developed for academic and research purposes. The predictions generated by the system should not be treated as official weather forecasts or used as the sole basis for public safety decisions.
