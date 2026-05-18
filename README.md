# Handwritten Digit Classification using CNN

## Project Overview

This project is a Handwritten Digit Classification web application built using:

* TensorFlow
* Streamlit
* Convolutional Neural Networks (CNN)
* MNIST Dataset

The application predicts handwritten digits (0–9) from uploaded images.

---

# Features

* Upload handwritten digit images
* Image preprocessing for better accuracy
* CNN-based digit prediction
* Confidence score display
* Real-time prediction using Streamlit

---

# Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pillow
* Streamlit

---

# Dataset

This project uses the MNIST handwritten digit dataset.

Dataset contains:

* 60,000 training images
* 10,000 testing images
* 28×28 grayscale images

---

# CNN Architecture

The model contains:

* Conv2D Layer
* MaxPooling2D Layer
* Flatten Layer
* Dense Hidden Layer
* Output Layer with Softmax Activation

---

# Image Preprocessing Steps

The following preprocessing techniques improved prediction accuracy:

1. Grayscale conversion
2. Image resizing to 28×28
3. Color inversion
4. Noise reduction using thresholding
5. Image normalization
6. Image reshaping for CNN input

---

# Project Structure

```text
project/
│
├── app.py
├── digit_model.h5
├── requirements.txt
└── README.md
```

---

# Installation

Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

Move into project folder:

```bash
cd project_name
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# Run the Application

```bash
streamlit run app.py
```

---

# Requirements

```txt
streamlit==1.45.1
tensorflow==2.19.0
numpy==2.1.3
pillow==11.2.1
```

---

# Model Performance

* Training Accuracy: ~95%
* Testing Accuracy: ~98%

---

# Future Improvements

* Real-time drawing canvas
* Better preprocessing using OpenCV
* Deployment using Streamlit Cloud
* Support for custom datasets

---

# Deployment

The application can be deployed using:

* [Streamlit Community Cloud](https://streamlit.io/cloud?utm_source=chatgpt.com)
* [GitHub](https://github.com?utm_source=chatgpt.com)

---

# Author

Kavi Bharathi
