# 🔍 Surface Fault Detection using Deep Learning (VGG16)

A deep learning-based image classification project that detects surface defects from industrial images using **Transfer Learning with VGG16**. The model is trained to classify products into different fault categories, enabling automated quality inspection in manufacturing environments.

---

## 📖 Project Overview

Manual inspection of industrial products is time-consuming and prone to human error. This project leverages **Convolutional Neural Networks (CNNs)** with a pre-trained **VGG16** architecture to automatically identify defects from product images.

The model extracts high-level visual features from images and classifies them into predefined defect classes with high accuracy.

---

## ✨ Features

- Image-based fault detection
- Transfer Learning using VGG16
- Data Augmentation for improved generalization
- Automatic feature extraction
- Model training and evaluation
- Saved trained model for future predictions

---

## 🖼️ Sample Image

Example of an industrial component inspected by the model:

<p align="center">
  <img src="Product1.jpg" width="350" alt="Surface Fault Detection Sample">
</p>

---

## 📂 Dataset

The dataset consists of industrial product images categorized into different classes representing normal and defective components.

The images are automatically loaded using TensorFlow's image preprocessing utilities.

---

## 🛠️ Tech Stack

- Python
- TensorFlow
- Keras
- VGG16 (Transfer Learning)
- NumPy
- Matplotlib
- Google Colab

---

## 🧠 Model Architecture

- Pre-trained **VGG16**
- ImageDataGenerator for preprocessing
- Feature Extraction
- Flatten Layer
- Fully Connected Dense Layers
- Softmax Output Layer

---

## 📁 Project Structure

```
Surface-Fault-Detection/
│
├── Fault_Detection_Model_Training.ipynb
├── Product1.jpg
├── Vgg16_97.h5
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Surface-Fault-Detection.git
```

Move into the project folder:

```bash
cd Surface-Fault-Detection
```

Install dependencies:

```bash
pip install tensorflow numpy matplotlib pillow
```

---

## ▶️ Training

Run the notebook:

```bash
jupyter notebook Fault_Detection_Model_Training.ipynb
```

or open it in **Google Colab**.

---

## 🚀 Prediction

Load the trained model:

```python
from tensorflow.keras.models import load_model

model = load_model("Vgg16_97.h5")
```

Predict on a new image after preprocessing it to the required input size.

---

## 📊 Workflow

1. Load Dataset
2. Preprocess Images
3. Perform Data Augmentation
4. Load Pre-trained VGG16 Model
5. Train the Classification Head
6. Validate Model Performance
7. Save the Trained Model
8. Predict Fault Classes on New Images

---

## 🎯 Applications

- Manufacturing Quality Inspection
- Surface Defect Detection
- Automated Visual Inspection
- Industrial Automation
- Smart Factory Solutions
- AI-based Quality Control

---

## 🔮 Future Improvements

- Real-time defect detection using a webcam
- Streamlit or Flask deployment
- Support for multiple industrial datasets
- Object detection with YOLO
- Explainable AI using Grad-CAM
- Edge deployment on embedded devices

---

## 📦 Requirements

- Python 3.9+
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Pillow

Install all dependencies:

```bash
pip install tensorflow keras numpy matplotlib pillow
```

---

## 👩‍💻 Author

**Divyanshi Nigam**

B.Tech Computer Science Engineering Student

---

## ⭐ Support

If you found this project useful, please consider **starring ⭐ the repository** and sharing your feedback!
