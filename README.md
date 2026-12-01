<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/b92f5e0f-950b-4115-98dc-b6091b1f1de3" />

# 🍄 Mushroom Classification Web App

An interactive Machine Learning web application built using **Streamlit**, **scikit-learn**, and **pandas** that predicts whether a mushroom is **edible** or **poisonous** based on its physical characteristics.

---

## 📌 Features

- **Interactive Dataset Preview**: Toggle option in the sidebar to inspect the preprocessed mushroom dataset directly in the browser.
- **Multiple Machine Learning Classifiers**:
  - **Logistic Regression**: Adjust hyperparameters such as regularization strength ($C$) and maximum iterations.
  - **Random Forest Classifier**: Customize the number of trees (`n_estimators`) and maximum tree depth (`max_depth`).
- **Real-Time Evaluation Metrics**:
  - Displays classification metrics including **Accuracy**, **Precision**, and **Recall**.
- **Visual Analytics**: Interactive plotting for:
  - **Confusion Matrix**
  - **ROC Curve**
  - **Precision-Recall Curve**

---

## 🛠️ Tech Stack

- **Python 3.8+**
- **[Streamlit](https://streamlit.io/)**: Interactive web application framework
- **[scikit-learn](https://scikit-learn.org/)**: Model building, preprocessing (`LabelEncoder`), and evaluation metrics
- **[pandas](https://pandas.pydata.org/) & [NumPy](https://numpy.org/)**: Data manipulation and numerical operations
- **[Matplotlib](https://matplotlib.org/)**: Metric visualization plots

---

## 📂 Project Structure

```text
Mushroom-WebApp/
│
├── day_15AI_codes.py     # Main Streamlit web application code
├── mushrooms.csv          # Mushroom dataset (categorical features)
└── README.md              # Project documentation
```

## 🚀 Getting Started
1. Prerequisites
Ensure you have Python installed on your system. You will need the following libraries:
```bash
pip install streamlit numpy pandas matplotlib scikit-learn
```
2. Dataset Setup
Make sure your dataset file named mushrooms.csv is placed in the root directory alongside day_15AI_codes.py.

3. Run the Application
Launch the Streamlit app from your terminal or command line:
```bash 
streamlit run day_15AI_codes.py  
``` 
## 🎮 How to Use the AppExplore Data:
Check the "Display data" box in the sidebar to view the encoded dataset.Select Classifier: Use the sidebar dropdown to choose between Logistic Regression and Random Forest.Tune Hyperparameters: Adjust sliders and inputs to set parameters like $C$, max_iter, n_estimators, or max_depth.Choose Evaluation Metrics: Select the plots you want to view (Confusion Matrix, ROC Curve, or Precision-Recall Curve).Classify: Click the "Classify" button to train the model and view performance results instantly!
