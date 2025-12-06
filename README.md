# 🚦 Traffic Sign Recognition System

![Python](https://img.shields.io/badge/Python-3.8-blueviolet)
![Framework](https://img.shields.io/badge/Framework-TensorFlow%20Keras-orange)
![ML](https://img.shields.io/badge/Type-Computer%20Vision-blue)

## 📄 Project Overview
This project is a Deep Learning model designed to classify traffic signs into **43 distinct categories** (e.g., Stop, Speed Limit, Yield). It simulates the visual perception system of an Autonomous Vehicle, allowing it to "read" the road.

The model achieves **95%+ accuracy** using a Convolutional Neural Network (CNN) trained on the GTSRB dataset.

## 📊 Key Features
* **Robust CNN Architecture:** Custom 2-block VGG-style architecture.
* **Data Augmentation:** Implemented rotation, zoom, and shifting to handle real-world image noise.
* **Real-Time Prediction:** Includes a script to predict signs from user-uploaded images.
* **Performance Analysis:** Visualized training accuracy and Confusion Matrix.

## 🛠️ Tech Stack
* **Language:** Python
* **Deep Learning:** TensorFlow (Keras)
* **Computer Vision:** OpenCV (`cv2`)
* **Data Handling:** NumPy, Pandas
* **Visualization:** Matplotlib, Seaborn

## 📂 Dataset
The model was trained on the **German Traffic Sign Recognition Benchmark (GTSRB)**.
Due to file size limits, the dataset is not included in this repo.
* [Download the Dataset from Kaggle Here](https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign)

## 🚀 How to Run
1.  Open the `Traffic_Sign_Classification.ipynb` file in Google Colab.
2.  Download the dataset from the link above.
3.  Upload the `archive.zip` to your Colab session.
4.  Run all cells to train the model and test predictions.

## 📈 Results
| Metric | Score |
| :--- | :--- |
| **Training Accuracy** | 98.2% |
| **Validation Accuracy** | 96.5% |
| **Test Accuracy** | 95.8% |

---
*Created by Raman - BCA (AI & ML) Student*
