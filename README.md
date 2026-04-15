# fetal-health-classification
Fetal Health Classification using Random Forest   This project predicts fetal health conditions (Normal, Suspect, Pathological) using fetal_health.csv. Data is scaled, trained with RandomForestClassifier, evaluated via confusion matrix &amp; classification report, visualized with a heatmap, and results saved in report.txt.
# Fetal Health Classification using Random Forest

## 📌 Project Overview
This project applies machine learning to predict fetal health conditions (Normal, Suspect, Pathological) using the `fetal_health.csv` dataset.  
The goal is to build a reliable classification model that can assist in identifying fetal health status and support healthcare professionals.

---

## ⚙️ Steps

1. **Libraries Used**
   - pandas, numpy → data handling
   - scikit-learn → preprocessing, training, evaluation
   - matplotlib, seaborn → visualization

2. **Dataset**
   - File: `fetal_health.csv`
   - Target variable: `fetal_health` (3 classes)

3. **Preprocessing**
   - Train-test split (80:20)
   - Feature scaling using StandardScaler

4. **Model Training**
   - Algorithm: RandomForestClassifier
   - Random state fixed for reproducibility

5. **Evaluation**
   - Confusion Matrix
   - Classification Report (Precision, Recall, F1-score)

6. **Visualization**
   - Confusion Matrix Heatmap using seaborn

7. **Documentation**
   - Results saved in `report.txt`

---

## 📊 Results
- High accuracy (~94–96%)
- Balanced performance across all three classes
- Confusion Matrix and Classification Report show strong precision and recall

---

## 🖼️ Example Output
Confusion Matrix Heatmap:

