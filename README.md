# Advanced Shape Detection Using OpenCV
This project implements an image-based shape detection pipeline using **OpenCV** and **NumPy**. It processes a batch of images, detects geometric shapes based on contour analysis, classifies them (triangle, square, circle, cross), and saves the annotated results automatically.

The system is designed to work with static images and demonstrates fundamental computer vision techniques, including edge detection, contour approximation, and shape classification.

## Features
* Batch processing of multiple images
* Automatic image resizing for consistent processing
* Edge detection using Canny algorithm
* Contour detection and filtering by area
* Shape classification based on polygon approximation
* Real-time visualisation of detected shapes
* Automatic saving of annotated images

## Shape Classification Logic
Shapes are identified based on the number of vertices obtained from contour approximation:
* **Triangle** → 3 vertices
* **Square** → 4 vertices
* **Cross** → 7–9 vertices
* **Circle** → Any other shape
Small contours and noise are filtered using an area threshold.

## How It Works
1. Loads images sequentially from the working directory
2. Resizes images to a fixed scale
3. Converts images to grayscale and applies Gaussian blur
4. Detects edges using the Canny method
  * **Triangle** → 3 vertices
  * **Square** → 4 vertices
  * **Cross** → 7–9 vertices
  * **Circle** → Any other shape
6. Extracts contours and filters them by area
7. Approximates contours to polygons
8. Classifies shapes and labels them on the image
9. Displays results briefly and saves annotated images

## Requirements
Make sure the following libraries are installed:
```bash
pip install opencv-python numpy
```

## Output
* Detected shapes are labelled directly on the images
* Each processed image is saved with annotations
* A live preview window shows detection results during execution

## Dependencies
* Python
* OpenCV
* NumPy
* OS module
