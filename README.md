# Health Prediction Models Portfolio

This repository showcases two healthcare prediction projects demonstrating applied machine learning and deep learning techniques on real-world datasets. Both projects illustrate data preprocessing, model development, evaluation, and insights for practical healthcare applications.

---

## Project 1: Disease Outcome Prediction with Classification Models

**Description:**  
Acted as a Data Scientist to predict disease outcomes using structured healthcare datasets, including diabetes and breast cancer. Built classification models using Logistic Regression and Decision Trees, focusing on data preprocessing, exploratory analysis, feature selection, and predictive modelling.

**Key Features:**
- Data cleaning and preprocessing using Python (Pandas, NumPy)  
- Exploratory Data Analysis (EDA) and visualisation of patterns  
- Developed Logistic Regression and Decision Tree models  
- Evaluated model performance using accuracy, precision, recall, and F1-score  
- Iterative feature engineering to improve predictive performance  

**File:**  
- `classification_model.ipynb` – Jupyter Notebook containing the full workflow from data preprocessing to model evaluation.

---

## Project 2: Brain Tumor Classification using CNN

**Description:**  
Designed and implemented a deep learning model using Convolutional Neural Networks (CNNs) to classify brain tumors from medical images. The model was built with TensorFlow and Keras, achieving high accuracy in detecting tumor types.

**Key Features:**
- Image preprocessing and data augmentation for robust training  
- CNN architecture design with multiple convolutional and pooling layers  
- Model training and evaluation using relevant metrics  
- Visualisation of learning curves and model performance  
- Emphasis on reproducibility and explainable outputs  

**File:**  
- `cnn_brain_tumor.ipynb` – Jupyter Notebook demonstrating the full CNN workflow from image preprocessing to evaluation.

---

## Technologies Used

- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, scikit-learn, TensorFlow, Keras  
- **Tools:** Jupyter Notebook

---

## How to Run

1. Clone the repository:
```bash
git clone <your-repo-url>
```

Navigate to the repository:
```
cd health-prediction-models
```

Open the notebook you wish to explore in Jupyter Notebook or JupyterLab:
```
jupyter notebook classification_model.ipynb
```
or
```
jupyter notebook cnn_brain_tumor.ipynb
```
Ensure all dependencies are installed (Python 3.8+ recommended):
```
pip install -r requirements.txt
```

**Notes**

- Each project is self-contained with all steps from preprocessing to evaluation.
- The classification project demonstrates handling structured datasets, while the CNN project focuses on unstructured medical images.
- These projects highlight applied machine learning and deep learning skills, reproducibility, and a focus on generating actionable insights in healthcare.

