MLP From Scratch (XOR Classification)

This project implements a **2-2-1 Multilayer Perceptron (MLP)** from scratch using NumPy to solve the XOR classification problem.  
It includes **forward propagation, backpropagation, training with manual weight updates, and evaluation metrics** implemented without using high-level ML libraries.

---

## 📌 Features
- Custom implementation of **2-2-1 MLP**
  - Input: 2 nodes  
  - Hidden: 2 nodes (Sigmoid / ReLU)  
  - Output: 1 node (Sigmoid)  
- **Backpropagation** with Mean Squared Error (MSE) loss  
- Tunable hyperparameters:
  - Learning rate: {0.01, 0.1, 0.5}  
  - Iterations: {500, 1000, 5000}  
- **Evaluation Metrics** (implemented from scratch):
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion Matrix
  - ROC Curve + AUC

---

## 📊 Results
- The MLP successfully learns the XOR function.  
- Accuracy reaches **100%** with proper learning rate and sufficient iterations.  
- ROC curve shows good separability.

Example outputs:
- **Loss Curve** during training  
- **Confusion Matrix**  
- **ROC Curve with AUC score**

---

## 📂 File Structure
