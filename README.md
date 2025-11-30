# MNIST Handwritten Digit Classification using AI & Deep Learning Models

This repository contains the implementation of the research paper:
**"Application of Artificial Intelligence on MNIST Dataset for Handwritten Digit Classification for Evaluation of Deep Learning Models"**

The project demonstrates different AI and deep learning models for classifying handwritten digits from the MNIST dataset.

---

## 📚 Dataset

We use the **MNIST dataset** which contains:

* **Training set:** 60,000 grayscale images of size 28x28
* **Test set:** 10,000 grayscale images of size 28x28
* **Classes:** 10 digits (0–9)

**Preprocessing steps include:**

1. Flattening the 28x28 images to 784 features (for FFDNN & CHAID).
2. Normalizing pixel values from 0–255 to 0–1.
3. One-hot encoding labels for neural networks (FFDNN, GAN, CNN).
4. Splitting the training set into **training and validation sets** (60% train, 20% validation, 20% test).

---

## 🧠 Models Implemented

### 1️⃣ CHAID (Chi-Squared Automatic Interaction Detection)

* Decision tree model using **entropy criterion**.
* Continuous features discretized into 10 bins.
* **Max depth:** 5, min samples split: 100, min leaf: 50.
* **Pros:** Interpretable and simple.
* **Cons:** Performs poorly with image data.

**Performance:**

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.6891 |
| Precision | 0.6929 |
| Recall    | 0.6891 |
| F1-Score  | 0.6859 |

**Visualizations:**

* Top pixel feature importance
* Confusion matrix
* Accuracy per digit
* Tree structure metrics

---

### 2️⃣ FFDNN (Feedforward Deep Neural Network)

* **Architecture:**

  * Input layer: 784 neurons
  * Hidden Layer 1: 512 neurons, ReLU, Dropout 0.5
  * Hidden Layer 2: 256 neurons, ReLU, Dropout 0.5
  * Hidden Layer 3: 128 neurons, ReLU, Dropout 0.5
  * Output layer: 10 neurons, Softmax
* Optimizer: **Adam**
* Loss: **Categorical Crossentropy**
* Epochs: 10, Batch size: 128

**Performance:**

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.9756 |
| Precision | 0.9758 |
| Recall    | 0.9756 |
| F1-Score  | 0.9756 |

**Visualizations:**

* Accuracy & Loss curves
* Confusion matrix

---

### 3️⃣ GAN-based Classifier

* Uses **AC-GAN inspired CNN architecture**.
* Combines real and synthetic data for training.
* Data augmentation via GAN generator.
* **Architecture highlights:**

  * Convolutional layers with ReLU and MaxPooling
  * Dense layer with 64 neurons + Dropout
  * Output layer: 10-class Softmax

**Performance:**

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 0.9892 |
| Precision | 0.9892 |
| Recall    | 0.9892 |
| F1-Score  | 0.9892 |

**Visualizations:**

* Accuracy & Loss curves
* Sample generated MNIST-like images

---

### 4️⃣ CNN (Convolutional Neural Network)

* Deep CNN achieving **99%+ accuracy**.
* **Architecture:**

  * 3 Convolutional blocks with BatchNorm & Dropout
  * Fully connected layers (256 → 128) + Dropout
  * Output layer: 10-class Softmax
* **Optimizer:** Adam, learning rate: 0.001
* Early stopping & learning rate reduction callbacks used.

**Performance:**

| Metric    | Value   |
| --------- | ------- |
| Accuracy  | ~0.992+ |
| Precision | High    |
| Recall    | High    |
| F1-Score  | High    |

**Visualizations:**

* Accuracy & Loss curves
* Confusion matrix
* Sample correct & incorrect predictions

---

## 🔑 Key Findings

1. **Deep learning models (FFDNN, GAN, CNN)** significantly outperform CHAID.
2. **CHAID** is interpretable but struggles with image data.
3. **GAN** and **CNN** achieve highest accuracy (~98–99%).
4. Computational efficiency: GAN converges faster than FFDNN.
5. Practical implications:

   * Use FFDNN/GAN/CNN for high accuracy tasks.
   * CHAID suitable for small, interpretable datasets.

---

## 📊 Results Summary

| Model | Accuracy | Precision | Recall | F1-Score |
| ----- | -------- | --------- | ------ | -------- |
| CHAID | 0.6891   | 0.6929    | 0.6891 | 0.6859   |
| FFDNN | 0.9756   | 0.9758    | 0.9756 | 0.9756   |
| GAN   | 0.9892   | 0.9892    | 0.9892 | 0.9892   |
| CNN   | 0.992+   | High      | High   | High     |
