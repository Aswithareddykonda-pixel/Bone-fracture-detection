# 🦴 Bone Fracture Detection Using Deep Learning

## 📌 Project Overview

Bone Fracture Detection is a deep-learning-based image classification project that analyzes X-ray images and classifies them into two categories:

* **Fracture**
* **Normal**

The project uses a Convolutional Neural Network (CNN) implemented with TensorFlow/Keras.

> **Disclaimer:** This project is intended for educational and research purposes. It is not a medical diagnostic system and should not be used to make clinical decisions.

---

## 🎯 Objectives

* Detect possible bone fractures from X-ray images.
* Apply deep learning to medical image classification.
* Build an easy-to-use Python prediction system.
* Evaluate the model using accuracy, precision, recall, F1-score, and confusion matrix.
* Provide a foundation for future explainable-AI and web-based applications.

---

## 🧠 How It Works

```text
X-Ray Image
     ↓
Image Preprocessing
     ↓
Resize + Normalization
     ↓
Data Augmentation
     ↓
CNN Model
     ↓
Feature Extraction
     ↓
Binary Classification
     ↓
Normal / Fracture
```

---

## 📂 Project Structure

```text
bone-fracture-detection/
│
├── dataset/
│   ├── train/
│   │   ├── fracture/
│   │   └── normal/
│   ├── validation/
│   │   ├── fracture/
│   │   └── normal/
│   └── test/
│       ├── fracture/
│       └── normal/
│
├── models/
│   └── fracture_model.keras
│
├── results/
│   ├── accuracy.png
│   ├── confusion_matrix.png
│   └── sample_prediction.png
│
├── train.py
├── predict.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🛠 Technologies Used

* Python
* TensorFlow
* Keras
* Convolutional Neural Networks
* NumPy
* Matplotlib
* Scikit-learn
* Pillow
* GitHub

---

## 📊 Dataset

The dataset should contain labeled X-ray images organized into:

```text
train/
    fracture/
    normal/

validation/
    fracture/
    normal/

test/
    fracture/
    normal/
```

Use a publicly available dataset whose license permits your intended educational use, and document the dataset source in this README.

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/bone-fracture-detection.git
```

Move into the project:

```bash
cd bone-fracture-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🚀 Training

Run:

```bash
python train.py
```

The training program:

1. Loads X-ray images.
2. Resizes images.
3. Normalizes pixel values.
4. Applies data augmentation.
5. Trains the CNN.
6. Evaluates the test dataset.
7. Generates accuracy and confusion-matrix plots.
8. Saves the trained model.

The trained model is saved as:

```text
models/fracture_model.keras
```

---

## 🔍 Prediction

To classify an individual X-ray:

```bash
python predict.py test_xray.jpg
```

Example:

```text
Prediction Result
------------------
Result: FRACTURE
Model score: 91.34%
```

The displayed score is a model output and should not be interpreted as a clinical probability.

---

## 📈 Results

The project evaluates the model using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

Example result format:

```text
Test Accuracy : XX.XX%
Precision      : XX.XX%
Recall         : XX.XX%
F1 Score       : XX.XX%
```

Replace these values with the metrics obtained from your actual dataset and training run.

---

## 🧪 Simulation

### Input

An X-ray image is provided to the prediction program.

```text
X-Ray Image
     ↓
Preprocessing
     ↓
CNN
     ↓
Prediction
```

### Output

```text
Result: FRACTURE
Model score: XX.XX%
```

or

```text
Result: NORMAL
Model score: XX.XX%
```

---

## 💡 Applications

* Medical AI research
* Educational demonstrations
* X-ray image classification research
* Preliminary image screening research
* Deep-learning experimentation
* Healthcare AI prototyping

---

## ✅ Advantages

* Automated image classification
* Fast inference
* Easy Python implementation
* CNN-based feature extraction
* Supports quantitative model evaluation
* Can be extended to a web application

---

## ⚠️ Limitations

* Dataset quality strongly affects model performance.
* Performance may vary across hospitals, devices, and patient populations.
* False negatives and false positives are possible.
* Accuracy alone is insufficient to establish clinical reliability.
* The system has not been clinically validated.

This project must not be used as a standalone diagnostic system.

---

## 🔮 Future Improvements

1. Use transfer learning with ResNet, DenseNet, or EfficientNet.
2. Add Grad-CAM for explainable predictions.
3. Develop a Streamlit web interface.
4. Add FastAPI for model serving.
5. Support multiple fracture locations.
6. Improve preprocessing and augmentation.
7. Handle class imbalance.
8. Perform cross-validation.
9. Evaluate sensitivity and specificity.
10. Validate the model on independent datasets.

---

## 👩‍💻 Author

**Aswitha**

AI & Data Science Student

---

## ⭐ Conclusion

This project demonstrates how deep learning and computer vision can be applied to X-ray image classification. The system provides a foundation for further research into fracture detection, explainable AI, and healthcare-oriented machine-learning applications.

**For educational and research purposes only.**
