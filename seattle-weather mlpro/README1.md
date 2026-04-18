# Seattle Weather Prediction: Multi-Class Classification

## 📌 Project Overview
This project focuses on predicting daily weather conditions in Seattle using historical meteorological data. It is a **Multi-Class Classification** task where the model categorizes a day into one of several weather types: **Sun, Rain, Fog, Snow, or Drizzle.**

The goal was to build a robust predictive tool that translates raw environmental inputs—like temperature and precipitation—into accurate daily forecasts.

## 📊 Dataset Features
The model utilizes essential weather indicators:
* **Precipitation:** The amount of daily rainfall/snowfall.
* **Temp Max & Temp Min:** Daily temperature extremes.
* **Wind:** Average wind speed for the day.
* **Target Variable:** `weather` (Sun, Fog, Rain, etc.)

## 🛠️ Machine Learning Workflow
1. **Data Preprocessing:** - Handled categorical targets using `LabelEncoder`.
   - Cleaned date-time features to ensure model compatibility.
2. **Exploratory Data Analysis (EDA):**
   - Visualized correlations to see how temperature and precipitation drive specific weather patterns.
3. **Modeling:**
   - Implemented a **Random Forest Classifier**, an ensemble method that excels at identifying non-linear patterns in weather systems.
4. **Evaluation:**
   - Evaluated the model using **Accuracy** and **Weighted F1-Score** to ensure performance was consistent even for rare weather events like snow.



## 📈 Key Conclusions
* **Feature Importance:** Precipitation and Maximum Temperature were identified as the strongest predictors for Seattle's weather types.
* **Model Reliability:** The Random Forest approach successfully managed the multi-class nature of the target, providing a reliable automated forecasting tool.

