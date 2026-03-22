1. Smart Irrigation Prediction

 Overview
This project predicts whether irrigation is required for crops based on soil and environmental conditions using machine learning.  
The primary model is **Random Forest**, with **Logistic Regression** and **Decision Tree** included for comparison.  

The goal is to support **data-driven irrigation decisions**, improve water efficiency, and promote sustainable farming.

---

 Dataset
  - Records: 3000  
  - Features: 
  - `Soil_Moisture` (%)  
  - `Temperature` (°C)  
  - `Humidity` (%)  
  - `Rainfall` (mm)  
  - `Soil_Type` (Sandy, Loamy, Clay)  
  - `Crop_Type` (Rice, Wheat, Maize)  
  - `Irrigation_Needed` (0 = No, 1 = Yes)  

 Cleaned dataset:_ `cleaned_irrigation_data.csv`

  Installation
1. Clone the repository:
```bash
git clone <your-repo-url>

2.Navigate to the project folder:
   cd Irrigation-Prediction-Project

3. Install dependencies:
     pip install -r requirements.txt

4. Usage
Open the notebook:
jupyter notebook src/Irrigation_Prediction.ipynb
Run cells to:
Load & preprocess data
Train and evaluate models
Generate visualizations (confusion matrix, feature importance, accuracy comparison, feature distributions, correlation heatmap)

Make predictions on new data

Example prediction:
sample = [[40, 30, 60, 5, 1, 2]]  # [Soil_Moisture, Temp, Humidity, Rainfall, Soil_Type, Crop_Type]
prediction = rf_model.predict(sample)

Output: Irrigation Required ✅ or No Irrigation Needed ❌

Features
 - Random Forest (primary)
 - Logistic Regression & Decision Tree (comparison)
 - Evaluation metrics: Accuracy, Precision, Recall, F1-Score
 - Confusion Matrix analysis
 - Feature Importance visualization
 - Cross-validation for robust performance

8 professional visualizations
 Folder Structure
Irrigation-Prediction-Project/
│
├── src/
│   └── Irrigation_Prediction.ipynb
├── data/
│   └── cleaned_irrigation_data.csv
├── README.md
└── requirements.txt
License

Open source for educational purposes.

