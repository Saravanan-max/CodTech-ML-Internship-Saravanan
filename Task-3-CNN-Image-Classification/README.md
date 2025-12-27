# 📘 CODTECH Machine Learning Internship  
## **Task 3 – Image Classification using CNN (TensorFlow/Keras)**

### 👤 Author: **Saravanan**  
### 📚 Domain: Machine Learning  
### 📝 Task: Build a Convolutional Neural Network (CNN) for Image Classification  
### 🛠️ Tools Used: Python, TensorFlow/Keras, NumPy, Matplotlib

---

## 📌 **Objective**
The objective of Task 3 is to build and train a **Convolutional Neural Network (CNN)** to classify handwritten digits from the **MNIST dataset**.  
This model learns to recognize the digits 0–9 from pixel image data.

---

## 📂 **Dataset**
**Dataset:** MNIST Handwritten Digits  
- 60,000 training images  
- 10,000 testing images  
- Image size: 28 × 28 pixels  
- Grayscale  
- 10 classes (0–9)

The dataset loads automatically using:
```python
tf.keras.datasets.mnist.load_data()

⚙️ Workflow Steps

1.Import required deep learning libraries
2.Load the MNIST dataset
3.Normalize pixel values
4.Reshape images for CNN input
5.One-hot encode labels
6.Build a CNN model using:
  -Conv2D
  -MaxPooling2D
  -Flatten
  -Dense
  -Dropout
7.Compile model (Adam optimizer)
8.Train with 10 epochs
9.Evaluate on test dataset
10.Plot accuracy & loss graphs
11.Predict on sample images

🛠️ Libraries Used

-TensorFlow / Keras
-NumPy
-Matplotlib

🧠 Model Architecture

1.The CNN model contains:
2.Conv2D (32 filters, 3×3) – feature extraction
3.MaxPooling2D (2×2) – reduce spatial size
4.Conv2D (64 filters) – deeper features
5.MaxPooling2D
6.Flatten layer
7.Dense (128 neurons) – fully connected
8.Dropout (0.3) – reduce overfitting
9.Dense (10 neurons, softmax) – output layer

📈 Model Evaluation

1.The notebook includes:
2.Training & Validation Accuracy
3.Training & Validation Loss
4.Final Test Accuracy
5.Predictions on random test images

These results help verify the CNN's performance.

📄 Notebook File

The full implementation is available in:

👉 task3_cnn.ipynb