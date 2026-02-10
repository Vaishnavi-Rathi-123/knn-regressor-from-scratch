# knn-regressor-from-scratch

## **KNN Regressor From Scratch**

## **📌 Problem Statement**
Implement a **K-Nearest Neighbors (KNN) Regressor from scratch** using **Python**, **without using scikit-learn**.

Given a dataset with input features and **continuous target values**, the algorithm should:
1. **Compute distances** between data points  
2. **Find the k nearest neighbors** using **Euclidean distance**  
3. **Predict the output** as the **average of the neighbors’ target values**

---

## **📊 Dataset Used**

## **Training Data**
```python
X_train = [[1], [2], [3], [4], [5]]
y_train = [2, 4, 6, 8, 10]
```

## **Testing Data**
X_test = [[1.5], [3.5], [6]]

## ⚙️ Algorithm Workflow

* Store training data (lazy learning)
* Compute Euclidean distance between a test point and all training points
* Sort distances and select the k nearest neighbors
* Calculate the mean of their target values
* Return the predicted continuous output

## 🛠 Technologies Used

* Python
* NumPy
* Jupyter Lab

## 🎯 Learning Objective

* The objective of this project is to understand the workflow of KNN regression, including:
* Distance computation
* Neighbor selection
* Prediction mechanism for regression problems
* This implementation focuses on learning the algorithm’s flow rather than relying on pre-built libraries.

## 👩‍💻 Author
### **Vaishnavi Rathi**
