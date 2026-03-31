# Supervised vs Unsupervised Learning

Machine Learning models are generally divided into two main categories:

- **Supervised Learning**
- **Unsupervised Learning**

---

# 1. Supervised Learning

In **Supervised Learning**, the model learns from **labeled data**.

Each training example includes:
- **Input (features)**
- **Output (target / label)**

The goal is to learn a function:
---

f(x) → y

---

## Types of Supervised Learning

### 1. Regression

Used to predict **continuous values**.

#### Examples:
- House price prediction
- Temperature prediction
- Stock price estimation

```python
# Example (conceptual)
x = [size_of_house]
y = [price]

model learns: price = f(size)
---

2. Classification

Used to predict categories (labels).

Examples:
Spam vs Not Spam
Disease detection (Yes / No)
Image classification (cat, dog, car)
```
```python
# Example (conceptual)
x = [email_text]
y = [spam or not spam]
```

2. Unsupervised Learning

In Unsupervised Learning, the model works with unlabeled data.

There is no target (y) — the model tries to discover patterns.

Types of Unsupervised Learning
1. Clustering

Grouping similar data points together.

Example:
Customer segmentation

```python
# Concept
customers → grouped into clusters
```

2. Dimensionality Reduction

Reducing the number of features while preserving important information.

Example:
PCA (Principal Component Analysis)

Used for:

visualization
noise reduction
faster training
3. Anomaly Detection

Finding unusual or rare data points.

Examples:
Fraud detection
Network intrusion detection
Core Concepts in Machine Learning
Training Set

The dataset used to train the model.

```python
X = features
y = targets
```
---
Features
---
Input variables used by the model.

```python
# Example
house_size = feature
number_of_rooms = feature
```
---
Targets (Labels)
---
The output the model tries to predict.

```python
price = target
spam/not spam = target
```
---
Learning Algorithm
---
The method used to learn the function f.

Examples:

Linear Regression
Decision Tree
Neural Network
Model Function (f)

The function that maps input to output:
```txt
f(features) → prediction
```

Example:
```python
size = 100
prediction = model(size)
```
---
Linear Regression Model
---
Used for regression problems.

Goal:
Fit a line to the data.

```txt
y = w*x + b
```

Example:
```python
# Concept
house_price = w * size + b
```
---
Classification Model
---
Used for predicting categories.

Example:

Logistic Regression
Decision Trees
Neural Networks

```python
# Concept
if model(x) > threshold:
    class = 1
else:
    class = 0
```
---
Cost Function
---
The cost function measures how wrong the model is.

Squared Error Cost Function

Used in regression:

```txt
Cost = (predicted - actual)²
```

Example:
```python
y_true = 100
y_pred = 90

cost = (y_pred - y_true) ** 2
print(cost)   # 100
```
Why Cost Function Matters
Helps evaluate model performance
Guides the learning process
Used in optimization (Gradient Descent)
---
Summary
---
| Concept               | Description                     |
| --------------------- | ------------------------------- |
| Supervised Learning   | Learn from labeled data         |
| Regression            | Predict numbers                 |
| Classification        | Predict categories              |
| Unsupervised Learning | Find patterns in unlabeled data |
| Clustering            | Group similar data              |
| Cost Function         | Measure model error             |
---
Why This Matters for Machine Learning
---
These are the foundations of ML:

Understanding data
Choosing the right model
Evaluating performance
Building intelligent systems
