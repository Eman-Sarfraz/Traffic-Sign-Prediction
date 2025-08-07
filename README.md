# 🚦 Traffic Sign Recognition Using Deep Learning

## 🎯 Objective

The goal of this project is to develop an accurate deep learning model
capable of recognizing traffic signs from images. This task is based on
the German Traffic Sign Recognition Benchmark (GTSRB), a widely-used
dataset in computer vision for multi-class image classification.

## 📂 Dataset: GTSRB

-   **Source**: [German Traffic Sign Recognition Benchmark
    (GTSRB)](https://benchmark.ini.rub.de/gtsrb_news.html)
-   **Classes**: 43 types of traffic signs
-   **Data Format**: RGB images with varying resolutions
-   **Use Case**: Real-time traffic sign classification for autonomous
    driving and advanced driver assistance systems

## 🧠 Approach

1.  **Data Preprocessing**:
    -   Image resizing and normalization
    -   Label encoding and one-hot encoding
    -   Train-validation-test split
2.  **Model Architecture**:
    -   Convolutional Neural Network (CNN)
    -   Batch Normalization and Dropout layers to improve generalization
    -   Softmax output layer for multi-class classification
3.  **Training**:
    -   Loss Function: Categorical Crossentropy
    -   Optimizer: Adam
    -   Evaluation Metrics: Accuracy, Precision, Recall
4.  **Evaluation & Visualization**:
    -   Confusion Matrix
    -   Classification Report
    -   Sample predictions with actual vs. predicted labels

## 🛠 Tools & Libraries

-   Python, NumPy, Pandas
-   TensorFlow / Keras
-   OpenCV (for image handling)
-   Matplotlib & Seaborn (for visualization)

## 📈 Results

-   Achieved high accuracy on validation and test sets
-   Generalized well across unseen traffic sign categories

## ✅ Key Takeaways

-   Deep learning is highly effective for image-based classification
    tasks like traffic sign recognition
-   Proper preprocessing and model tuning are essential for robust
    performance
-   Visualization helps to understand model behavior and data insights

------------------------------------------------------------------------

📁 This README accompanies the `gtsrb.ipynb` notebook.
