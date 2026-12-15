# SEC-DIP--Coin-Detection-using-OpenCV-in-Python

## Aim

To develop an AI-based image processing system that can automatically detect and count coins in an image using Python and OpenCV, while visualizing all the intermediate processing steps such as grayscale conversion, blurring, edge detection, and contour detection.


## Objective

1. To apply fundamental computer vision techniques to identify circular objects (coins).

2. To understand the use of image preprocessing and feature extraction using OpenCV.

3. To display all intermediate outputs to explain how detection is achieved.

4. To count and label the number of coins accurately.


## Algorithm

1. Start

2. Input the image (coins image file).

3. Convert the image to grayscale to simplify analysis.

4. Apply Gaussian Blur to reduce image noise and smooth edges.

5. Apply Canny Edge Detection to find edges of coins.

6. Find Contours in the edge-detected image.

7. Filter Contours based on area (to remove small noise).

8.Draw circles around detected coins and assign serial numbers.

9.Count the total number of coins detected.

10. End.


## Program
```
import cv2
import matplotlib.pyplot as plt
import numpy as np
image = cv2.imread('Coins.jpeg')
imageCopy = image.copy()
plt.imshow(image[:,:,::-1]);
plt.title("Original Image")
plt.show()
```

## Output

<img width="656" height="566" alt="Screenshot 2026-12-13 104423" src="https://github.com/user-attachments/assets/d3f8c869-fc75-4988-a805-59212825590d" />

## Program
```
imageGray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```
```
plt.figure(figsize=(12,12))
plt.subplot(121);plt.imshow(image[:,:,::-1]);plt.title("Original Image")
plt.subplot(122); plt.imshow(imageGray,cmap='gray');plt.title("Grayscale Image"); plt.show()
```

## Output

<img width="833" height="420" alt="Screenshot 2026-12-13 104541" src="https://github.com/user-attachments/assets/56d58701-da2a-44f6-bb48-7d46ab59811a" />

## Program
```
imageRGB = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
imageR, imageG, imageB = cv2.split(imageRGB)

plt.figure(figsize=(20,12))
plt.subplot(141);plt.imshow(image[:,:,::-1]);plt.title("Original Image")
plt.subplot(142);plt.imshow(imageB,cmap='gray');plt.title("Blue Channel")
plt.subplot(143);plt.imshow(imageG,cmap='gray');plt.title("Green Channel")
plt.subplot(144);plt.imshow(imageR,cmap='gray');plt.title("Red Channel");
plt.show()
```

## Output

<img width="900" height="245" alt="Screenshot 2026-12-13 104632" src="https://github.com/user-attachments/assets/77cc2b50-7170-40d8-96b8-e3eb26bbc43f" />

## Program
```
threshold_value = 50
# Binary inverse threshold
_, thresh = cv2.threshold(imageGray,threshold_value,255,cv2.THRESH_BINARY_INV)
# Display the thresholded image
plt.figure(figsize=(8, 7))
plt.imshow(thresh, cmap='gray')
plt.title("Threshold Binary Inverse")
plt.axis("on")
plt.show()
 ```

## Output

<img width="742" height="753" alt="Screenshot 2026-12-13 104722" src="https://github.com/user-attachments/assets/035ff6a4-0e7d-44ec-a44d-16d76eb17f26" />











