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


---

## 🚀 How to Run
1. Open the notebook in [Google Colab](https://colab.research.google.com/).  
2. Upload the provided `.ipynb` file or copy the code from this repo.  
3. Run all cells.  
4. Observe:
   - Training loss curve
   - Evaluation metrics
   - Confusion matrix
   - ROC curve  

---

## 📖 Theory
- **XOR Problem**: A classic problem that is not linearly separable, requiring a non-linear model (like MLP).  
- **Activation Functions**: Hidden layer uses Sigmoid or ReLU; output layer uses Sigmoid.  
- **Loss Function**: Mean Squared Error (MSE).  
- **Backpropagation**: Gradient-based weight updates applied manually.  

---


