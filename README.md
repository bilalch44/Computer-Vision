# 📌 Computer Vision Assignment 01

**Course:** Introduction to Computer Vision\
**Department:** Electrical Engineering

------------------------------------------------------------------------

# 📂 Project Overview

This project implements fundamental image processing techniques from
scratch using Python, NumPy, and OpenCV.

The assignment covers: - Image Enhancement (Histogram Equalization,
Contrast Stretching, Gamma Correction) - Image Filtering and
Convolution - Edge Detection and Canny Implementation

All major algorithms were implemented manually and verified against
OpenCV built-in functions.

------------------------------------------------------------------------

# 🛠 i. Environment Setup

## 1️⃣ Install Python

Ensure Python 3.8 or above is installed.

Check version:

``` bash
python --version
```

## 2️⃣ Create Virtual Environment (Recommended)

``` bash
python -m venv cv_env
```

Activate environment:

Windows:

``` bash
cv_env\Scripts\activate
```

Mac/Linux:

``` bash
source cv_env/bin/activate
```

## 3️⃣ Install Required Libraries

``` bash
pip install numpy
pip install opencv-python
pip install matplotlib
```

------------------------------------------------------------------------

# ▶ ii. How to Run Each Script

Make sure all test images are in the same folder as the script.

## Question 1 -- Image Enhancement

``` bash
python q1_image_enhancement.py
```

Performs: - Histogram Equalization (custom + OpenCV) - Contrast
Stretching - Gamma Correction

------------------------------------------------------------------------

## Question 2 -- Convolution and Filtering

``` bash
python q2_convolution_filtering.py
```

Performs: - 2D convolution (from scratch) - Padding strategies -
Gaussian filtering - Separable filtering - Execution time comparison

------------------------------------------------------------------------

## Question 3 -- Edge Detection

``` bash
python q3_edge_detection.py
```

Performs: - Gradient computation (Central, Sobel, Prewitt, Roberts) -
Full Canny implementation - Edge comparison - Noise robustness testing

------------------------------------------------------------------------

# 🖼 iii. Description of Test Images Used

1.  Low-Contrast Image\
    Used to test histogram equalization and contrast stretching.

2.  Dark / Underexposed Image\
    Used to evaluate brightness enhancement techniques.

3.  Standard Grayscale Image\
    Used for convolution and edge detection testing.

4.  Noisy Image (Generated)\
    Gaussian noise added using:

    ``` python
    noise = np.random.normal(0, 20, img.shape)
    ```

------------------------------------------------------------------------

# ⚙ iv. Assumptions Made

1.  All images are grayscale.
2.  Pixel intensity range is 0--255.
3.  Images are stored in the same directory as scripts.
4.  Kernel sizes are odd numbers.
5.  Canny thresholds set to low=50 and high=150.
6.  Floating-point precision used during normalization.
7.  CPU execution only (no GPU acceleration).

------------------------------------------------------------------------

# 📊 Results Summary

-   Custom implementations closely matched OpenCV results.
-   Separable Gaussian filtering improved execution speed.
-   Canny edge detection provided the most robust performance.
-   Noise significantly affected simple gradient methods.

------------------------------------------------------------------------

# 📎 Author

Student ID: 22F-3453\
Course: Introduction to Computer Vision\
Assignment: 01
