# Face Detection using OpenCV

## Overview

This project demonstrates Face Detection and Eye Detection using OpenCV Haar Cascade Classifiers. The notebook detects human faces and eyes from images and highlights them using rectangular bounding boxes.

## Features

- Face Detection using Haar Cascade Classifier
- Eye Detection using Haar Cascade Classifier
- Works with grayscale and color images
- Visualization using Matplotlib
- Implemented in Python using OpenCV

## Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Face_Detection.git
cd Face_Detection
```

Install required packages:

```bash
pip install -r requirements.txt
```

## Required Libraries

```bash
pip install opencv-python
pip install numpy
pip install matplotlib
```

## Haar Cascade Files

OpenCV provides the required XML files:

```python
face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + 'haarcascade_frontalface_default.xml'
)

eye_cascade = cv2.CascadeClassifier('haarcascade_eye.xml')
```

## Face Detection Example

```python
faces = face_cascade.detectMultiScale(face_img,scaleFactor=1.2, minNeighbors=5) 
```

## Eye Detection Example

```python
eyes = eye_cascade.detectMultiScale(withglass) 
```

## Output

The detected faces and eyes are highlighted using rectangular bounding boxes.

### Face Detection

- Detects all visible faces in an image
- Draws rectangles around detected faces

### Eye Detection

- Detects eyes within the image
- Draws rectangles around detected eyes

## Applications

- Biometric Authentication
- Attendance Systems
- Surveillance Systems
- Human Computer Interaction
- Security Systems

## Future Enhancements

- Real-time Face Detection using Webcam
- Face Recognition using Deep Learning
- Smile Detection
- Mask Detection
- Object Tracking

## program :

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Step 1: Read the image and convert the image into RGB
image = cv2.imread('lion.jpg')  # Replace with your image path
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
# Step 2: Display the original image
plt.imshow(image_rgb)
plt.title("Original Image")
plt.axis('on')
plt.show()
```

<img width="1143" height="556" alt="image" src="https://github.com/user-attachments/assets/51f566de-bfad-44c4-9c05-ef2e98bd8de8" />


```python
# Step 4: Set the pixels to display the ROI (Region of Interest)
# Define the coordinates for the Region of Interest (ROI)
# (startY:endY, startX:endX)
roi = image[100:420, 200:550]  # ROI coordinates (adjust as needed)

# Create a blank mask of the same size as the original image
mask = np.zeros_like(image)

# Place the ROI on the mask
mask[100:420, 200:550] = roi
# Step 5: Perform bitwise conjunction of the two arrays using bitwise_and
segmented_roi = cv2.bitwise_and(image, mask)
# Step 6: Display the segmented ROI from the image
segmented_roi_rgb = cv2.cvtColor(segmented_roi, cv2.COLOR_BGR2RGB)
plt.imshow(segmented_roi_rgb)
plt.title("Segmented ROI")
plt.axis('off')
plt.show()
```

<img width="925" height="517" alt="image" src="https://github.com/user-attachments/assets/678f53ad-bd23-4fe8-87f1-67f648ef9bcd" />


```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread('hand01.png')
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
# Original Image
plt.imshow(image_rgb)
plt.title("Original Image")
plt.axis('off')
```

<img width="1260" height="568" alt="image" src="https://github.com/user-attachments/assets/cdfb87d1-6baa-4397-a98f-feac4c9a477b" />

<img width="1401" height="913" alt="image" src="https://github.com/user-attachments/assets/1931104b-3e19-4f1f-9525-1884c77fb087" />

<img width="1447" height="967" alt="image" src="https://github.com/user-attachments/assets/602b71ef-4b20-4d22-954b-9d5a3242841b" />

<img width="1462" height="788" alt="image" src="https://github.com/user-attachments/assets/cfdf32fb-10b1-4103-b2bb-a95fad0534dd" />

<img width="1410" height="927" alt="image" src="https://github.com/user-attachments/assets/fbee955f-906b-44c6-8f2d-36a3d91eb187" />
