# 😀 Face Recognition using Gaussian Naive Bayes

A Machine Learning project that performs **face recognition** using the **Gaussian Naive Bayes** algorithm on the **Olivetti Faces Dataset** from Scikit-learn.

---

## 📌 Project Overview

This project classifies grayscale facial images into one of **40 different individuals** using the Gaussian Naive Bayes classifier.

The project includes:

- Dataset loading
- Face visualization
- Data preprocessing
- Model training
- Prediction
- Accuracy evaluation
- Confusion Matrix
- Misclassified image visualization

---

## 📂 Dataset

**Dataset:** Olivetti Faces Dataset

- 400 grayscale face images
- 40 individuals
- 10 images per person
- Image Size: **64 × 64 pixels**
- Flattened Feature Size: **4096**

Dataset is automatically downloaded using:

```python
from sklearn.datasets import fetch_olivetti_faces
```

---

## 🛠 Technologies Used

- Python
- NumPy
- Matplotlib
- Scikit-learn

---

## 🤖 Machine Learning Algorithm

- Gaussian Naive Bayes

---

## 📊 Workflow

1. Load Olivetti Faces Dataset
2. Display Sample Faces
3. Split Dataset into Train/Test Sets
4. Train Gaussian Naive Bayes Model
5. Predict Test Images
6. Calculate Accuracy
7. Generate Confusion Matrix
8. Display Misclassified Faces

---

## 📈 Results

The project evaluates the model using:

- ✅ Accuracy Score
- ✅ Confusion Matrix
- ✅ Prediction Results
- ✅ Misclassified Images

---

## 📷 Sample Output

The program displays:

- Sample Faces
- Accuracy Percentage
- Confusion Matrix
- Misclassified Images with True and Predicted Labels

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Face-Recognition-Naive-Bayes.git
```

Move into the project

```bash
cd Face-Recognition-Naive-Bayes
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the project

```bash
python naive_bayes_faces.py
```


---

## ⭐ If you found this project useful, consider giving it a star!
