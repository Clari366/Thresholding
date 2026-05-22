# Thresholding

# Image Thresholding Using OpenCV

## 📌 Overview
This project demonstrates different image thresholding techniques using OpenCV and Python. Thresholding is used in image processing to separate objects from the background by converting grayscale images into binary images.

---

## 🎯 Aim
To perform image segmentation using:
- Global Thresholding
- Adaptive Thresholding
- Otsu’s Thresholding

---

## 🛠️ Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

---

## 📂 Files
- `thresholding.py` → Main Python program
- `thres.png` → Input image
- `README.md` → Project documentation

---

## ⚙️ Process
1. Read the input image
2. Convert image into grayscale
3. Apply Global Thresholding
4. Apply Adaptive Thresholding
5. Apply Otsu’s Thresholding
6. Display all output images using Matplotlib

---

## 🔍 Thresholding Methods

### 1. Global Thresholding
Uses a fixed threshold value for the entire image.

### 2. Adaptive Thresholding
Calculates threshold values for smaller regions of the image.

### 3. Otsu’s Thresholding
Automatically determines the optimal threshold value.

---

## ▶️ How to Run
1. Install required libraries:
```bash
pip install opencv-python numpy matplotlib
