# CNN-Image-Classification-FashionMNIST


Fashion-MNIST is a grayscale image dataset consisting of 70,000 images of various clothing items, each with a resolution of 28×28 pixels. The dataset is divided into 60,000 training images and 10,000 test images. It includes 10 distinct classes such as T-shirt/top, trouser, pullover, dress, coat, sandal, shirt, sneaker, bag, and ankle boot. Each image is labeled with a single class, making it suitable for multi-class image classification tasks. The dataset serves as a more challenging alternative to the original MNIST dataset and is widely used for benchmarking machine learning and deep learning models, especially convolutional neural networks (CNNs).

## 📌 Project Overview

- 🔍 **Goal:** Classify grayscale images of clothing into 10 categories  
- 🧠 **Model:** Convolutional Neural Network (CNN)  
- 📊 **Dataset:** FashionMNIST  [ https://www.kaggle.com/datasets/zalando-research/fashionmnist ]
- ⚙️ **Framework:** PyTorch  

---

## 📂 Dataset Details

- Training Images: **60,000**
- Testing Images: **10,000**
- Image Size: **28 × 28 (Grayscale)**
- Classes: **10 categories** (e.g., T-shirt, Trouser, Sneaker, etc.)

---

## 🏗️ Model Architecture

The CNN model consists of:

- 2 Convolutional Layers (ReLU activation)
- Batch Normalization
- Max Pooling Layers
- Dropout (0.5) for regularization
- Fully Connected Layers

---

## ⚙️ Training Configuration

- Epochs: **10**
- Optimizer: **Adam**
- Learning Rate: **0.001**
- Loss Function: **CrossEntropyLoss**

---

## 📈 Performance Metrics

| Metric                | Value        |
|---------------------|-------------|
| Training Accuracy    | **93.3%**   |
| Validation Accuracy  | **92.0%**   |
| Training Loss        | **0.18**    |
| Validation Loss      | **0.23**    |

---

## 🧠 Model Complexity

- Total Trainable Parameters: **421,834**

---

## ⚠️ Overfitting Analysis

- Slight gap between training and validation accuracy
- Regularization techniques used:
  - ✔ Dropout
  - ✔ Batch Normalization
  - ✔ Learning Rate Scheduler

👉 Result: **Minimal overfitting and good generalization**

---

## 📊 Training Visualization

The model shows:
- Increasing accuracy over epochs
- Decreasing loss
- Stable validation performance


