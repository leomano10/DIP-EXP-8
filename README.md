# Image Segmentation Using Thresholding Techniques in OpenCV

### Reg. No: 212225040227

### Name: manorajapriyan.l.e

## Aim

To segment an image using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques using Python and OpenCV.

The program performs the following operations:

* Global Thresholding
* Adaptive Gaussian Thresholding
* Otsu's Thresholding

## Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (`cv2`)
* NumPy
* Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

* Select a fixed threshold value of `127`.
* Apply global thresholding to separate foreground and background pixels.
* Display the thresholded image.

### Step 5: Adaptive Thresholding

* Calculate threshold values for small regions of the image.
* Apply Adaptive Gaussian Thresholding.
* Display the segmented image.
* This method is suitable for images with uneven illumination.

### Step 6: Otsu's Thresholding

* Automatically determine the optimal threshold value.
* Apply Otsu's thresholding technique.
* Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

```python
import os
os.environ["OPENBLAS_NUM_THREADS"] = "1"

import cv2
import numpy as np
import matplotlib.pyplot as plt

### Image Segmentation Using Thresholding Techniques in OpenCV
### reg.no: 212225040227
### name: manorajapriyan.l.e

# Step 2: Read the image and convert to grayscale
image = cv2.imread('passport.jpeg')
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Original Image
plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')

# Step 3: Global Thresholding
_, global_thresholded = cv2.threshold(
    gray_image, 127, 255, cv2.THRESH_BINARY
)

# Step 4: Adaptive Gaussian Thresholding
adaptive_thresholded = cv2.adaptiveThreshold(
    gray_image,
    255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11,
    2
)

# Step 5: Otsu's Thresholding
_, otsu_thresholded = cv2.threshold(
    gray_image,
    0,
    255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Display all results
plt.tight_layout()
plt.show()
```

## Output

### Original Image

The original input image is displayed and used as the reference image for comparison.

<img width="181" height="252" alt="image" src="https://github.com/user-attachments/assets/fcdc995c-f769-417f-a5f7-7a30623b5a36" />


### Global Thresholding

A fixed threshold value of `127` is used to classify pixels into foreground and background regions.

<img width="270" height="280" alt="image" src="https://github.com/user-attachments/assets/95d3bcec-1943-43ae-b66b-eda4b33bd6fd" />


### Adaptive Thresholding

Adaptive Gaussian Thresholding calculates different threshold values for different regions of the image. It is useful for images with uneven illumination.

<img width="265" height="300" alt="image" src="https://github.com/user-attachments/assets/0e87cd45-93dd-4d36-9aa7-4a354079ecd3" />


### Otsu's Thresholding

Otsu's method automatically calculates the optimal threshold value and performs image segmentation.

<img width="236" height="286" alt="image" src="https://github.com/user-attachments/assets/a0f53218-c125-4ac2-bb2d-1784dd5519af" />


## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Gaussian Thresholding, and Otsu's Thresholding techniques** using Python and OpenCV.
