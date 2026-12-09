# EXP-10-DIPT
# Experiment: Image Morphological Operations – Opening and Closing Using OpenCV

# DEVELOPED BY:
## Name: Manikandan G
## Reg.No:212225040224

## Aim
To implement and study morphological operations, namely **Opening and Closing**, on a grayscale image using OpenCV, NumPy, and Matplotlib.

## Objectives
- To create a grayscale image using NumPy.
- To insert text into the image using OpenCV.
- To create a structuring element (kernel).
- To perform morphological opening and closing operations.
- To compare the original, opened, and closed images.

## Requirements

**Software Requirements:**
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Matplotlib
- Jupyter Notebook / Google Colab

## Theory

Morphological image processing is a technique used in digital image processing to analyze and modify the shapes of objects in an image. It uses a structuring element (kernel) to perform operations on image pixels.

### 1. Morphological Opening

Opening is a morphological operation that consists of **Erosion followed by Dilation**.

**Formula:**

Opening = Dilation(Erosion(Image))

**Applications:**
- Removes small white noise from images.
- Removes small foreground objects.
- Separates objects connected by thin regions.
- Smooths object boundaries.

### 2. Morphological Closing

Closing is a morphological operation that consists of **Dilation followed by Erosion**.

**Formula:**

Closing = Erosion(Dilation(Image))

**Applications:**
- Fills small holes inside foreground objects.
- Closes small gaps and breaks.
- Connects nearby foreground objects.
- Smooths object boundaries.

### 3. Structuring Element (Kernel)

A structuring element is a small matrix used to determine how morphological operations are applied to an image.

In this experiment, a 5 × 5 matrix of ones is used as the structuring element.

## Procedure

1. Import the required libraries: OpenCV, NumPy, and Matplotlib.
2. Create a blank grayscale image using NumPy.
3. Insert the text "MORPHOLOGY" into the image using `cv2.putText()`.
4. Display the original image.
5. Create a 5 × 5 structuring element using `np.ones()`.
6. Perform morphological opening using `cv2.morphologyEx()` with `cv2.MORPH_OPEN`.
7. Perform morphological closing using `cv2.morphologyEx()` with `cv2.MORPH_CLOSE`.
8. Display the opened and closed images.
9. Compare the original, opened, and closed images side by side.

## Python Implementation
## Code:
## Step 1: Import required libraries
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

```
## Code:
## Step 2: Create an input image containing foreground objects
```
image = np.zeros((300, 600), dtype=np.uint8)

# Add foreground text
cv2.putText(image, 'OPEN CV', (80, 170),
            cv2.FONT_HERSHEY_SIMPLEX, 2.5, 255, 7, cv2.LINE_AA)

## Add small foreground noise
np.random.seed(10)
for i in range(100):
    x = np.random.randint(0, image.shape[1])
    y = np.random.randint(0, image.shape[0])
    image[y, x] = 255

## Add small black holes inside/around foreground region
for i in range(25):
    x = np.random.randint(100, 500)
    y = np.random.randint(100, 190)
    cv2.circle(image, (x, y), 2, 0, -1)

```
## Code:
## Step 3: Display the original image
```
plt.figure(figsize=(10, 4))
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')
plt.show()

```
## Output:
<img width="770" height="432" alt="image" src="https://github.com/user-attachments/assets/a55bdfa7-f07a-41a1-9f0d-ed88ba266975" />

## Step 4: Create a structuring element
```
kernel = np.ones((5, 5), np.uint8)

print("Structuring Element:")
print(kernel)

```
## Output:
<img width="192" height="145" alt="image" src="https://github.com/user-attachments/assets/df9799bc-e185-49bc-9005-346daf960808" />

## Step 5: Morphological Opening
```
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)

plt.figure(figsize=(10, 4))
plt.imshow(opened_image, cmap='gray')
plt.title('Morphological Opening')
plt.axis('off')
plt.show()

```
## Output:
<img width="760" height="422" alt="image" src="https://github.com/user-attachments/assets/10ea426f-7b46-4e7f-b157-ede457bbe007" />

## Step 6: Morphological Closing
```
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)

plt.figure(figsize=(10, 4))
plt.imshow(closed_image, cmap='gray')
plt.title('Morphological Closing')
plt.axis('off')
plt.show()

```
## Output:
<img width="783" height="442" alt="image" src="https://github.com/user-attachments/assets/b38d7848-b805-40e1-95fc-af9404d75dc2" />

## Step 7: Compare Original, Opened and Closed images
```

plt.figure(figsize=(15, 5))
plt.subplot(1, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(opened_image, cmap='gray')
plt.title('Opened Image')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(closed_image, cmap='gray')
plt.title('Closed Image')
plt.axis('off')

plt.tight_layout()
plt.show()

```
## Output:
<img width="1362" height="267" alt="image" src="https://github.com/user-attachments/assets/6d32c08c-ef75-4271-91e4-1427ff760f47" />

## Result

Thus, the morphological operations **Opening and Closing** were successfully implemented using OpenCV. Opening removes small white noise and foreground objects, whereas closing fills small holes and gaps in images. The original, opened, and closed images were compared to observe the effects of these operations.

## Conclusion

Morphological opening and closing are useful image-processing techniques for noise removal, gap filling, and improving the shape and structure of objects in digital images.
