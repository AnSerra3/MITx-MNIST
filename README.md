# 🧠 MITx MNIST Classifiers — From Linear Models to Softmax and PCA

This project is part of the **MITx 6.86x — Machine Learning with Python: from Linear Models to Deep Learning** course (offered by edX/MIT).  
The goal is to progressively build a classification system for the **MNIST** dataset by implementing several supervised learning models **from scratch**, without using high-level libraries such as TensorFlow or Keras.

---

## 📚 Project Overview

This project explores a series of **machine learning algorithms** applied to handwritten digit recognition:

1. **Linear Regression (Closed-form Solution)**  
   - A simple baseline approach to the classification problem.  
   - Implemented with L2 regularization (λ).  

2. **Support Vector Machine (SVM)**  
   - Includes both **One-vs-Rest** and **Multiclass SVM** approaches.  
   - Used to compare performance against the linear model.

3. **Softmax Regression**  
   - Implemented using **gradient descent** with a temperature parameter and regularization.  
   - Includes cost function visualization over training iterations.

4. **Feature Engineering & PCA**  
   - Dimensionality reduction via **Principal Component Analysis (PCA)**.  
   - Image reconstruction from reduced representations.  
   - Visualization of MNIST digits in the space of the first two principal components.

5. **Kernel Methods**  
   - Feature expansion using a **cubic (polynomial) kernel**.  
   - Softmax regression applied to the transformed features.

---

## 📦 Dataset

The **MNIST dataset** consists of:
- 60,000 training images  
- 10,000 test images  
- Each image: 28×28 grayscale pixels  
- Labels from `0` to `9`

Data loading is handled by the `get_MNIST_data()` function in `utils.py`.

---

## ⚙️ Requirements

This project only depends on basic Python libraries:

```bash
python >= 3.9
numpy
matplotlib
