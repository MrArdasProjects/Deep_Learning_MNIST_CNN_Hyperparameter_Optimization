# 🧠 Deep Learning MNIST CNN – Hyperparameter Optimization

A comprehensive Convolutional Neural Network (CNN) project for handwritten digit recognition using the **MNIST dataset**, with extensive **hyperparameter optimization** and **real-world handwritten digit validation**.

This repository presents a complete academic assignment developed at **MSc (Thesis) level**, focusing on model design, optimization, evaluation, and robustness analysis.

---

## 🎯 Project Overview

This project was developed as part of the  
**Deep Learning Methods and Applications** course (MSc Computer Engineering).

Key objectives:
- Design an effective CNN for handwritten digit recognition
- Systematically explore and optimize hyperparameters
- Evaluate performance using quantitative metrics
- Validate the trained model on **custom handwritten digits**

---

## 🛠️ Technology Stack

- **Framework:** TensorFlow / Keras  
- **Model Type:** Convolutional Neural Network (CNN)  
- **Dataset:** MNIST Handwritten Digit Database  
- **Environment:** Google Colab & Python  
- **Evaluation:** Accuracy, Loss, Confusion Matrix, k-Fold Cross Validation  

---


---

## 🔍 Experiments and Hyperparameter Optimization

The following experiments were conducted systematically throughout the project:

- Training with different epoch values
- Learning rate tuning
- Filter size and number analysis
- Different numbers of hidden layers and neurons
- Optimizer comparisons (Adam, SGD, etc.)
- Regularization and Dropout experiments
- Batch size trials
- k-Fold cross validation with averaged results

All experimental results are supported with quantitative analysis and visualizations.

---

## 📊 Model Evaluation

The project includes detailed evaluation using:
- Training and validation accuracy curves
- Training and validation loss curves
- Model comparison tables
- Confusion matrix analysis

All graphs and evaluation screenshots are provided in `Screenshots.pdf`.

---

## ✍️ Real-World Handwritten Digit Evaluation

To evaluate real-world robustness, the optimized CNN model was tested using handwritten digits written manually on paper.

- Handwritten images were preprocessed and normalized
- Predictions were generated using the trained CNN
- Results were recorded and analyzed

Evaluation results are available in `handwritten_results.csv`.

This step demonstrates the model’s ability to generalize beyond the MNIST dataset.

---

## 🎓 Course Information

Course: Deep Learning Methods and Applications

Program: MSc (Thesis) Computer Engineering

Assignment Type: Course Assignment

Focus: CNN-based handwritten digit recognition with hyperparameter optimization

## 📄 Notes

MNIST dataset is included for reproducibility

The best performing model is saved as best_model.keras

Handwritten digit validation improves real-world applicability
