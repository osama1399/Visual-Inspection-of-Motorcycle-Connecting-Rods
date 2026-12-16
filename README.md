# Visual Inspection of Motorcycle Connecting Rods

**Classical Computer Vision | Image Processing | Geometric Analysis | Industrial Inspection**

## Overview

This project implements a classical computer vision system for the automated visual inspection of motorcycle engine connecting rods using Python, OpenCV, NumPy and SciPy.

The system processes grayscale images acquired using a backlighting technique to detect, classify and analyse connecting rods of different types. It extracts geometric and positional information, including the component's barycentre, orientation, length, width and hole dimensions.

The inspection system distinguishes between two types of connecting rods based on their geometric characteristics:

- **Type A:** Connecting rods with one hole.
- **Type B:** Connecting rods with two holes.

The project also investigates challenging industrial inspection conditions, including unwanted objects (distractors), touching components and scattered iron powder.

## Objectives

- Detect individual motorcycle connecting rods in grayscale images.
- Classify components into Type A and Type B.
- Identify and reject unwanted objects such as screws and washers.
- Separate touching components using morphological image processing.
- Handle image noise and contamination caused by scattered iron powder.
- Estimate the position and orientation of each connecting rod.
- Extract geometric features and dimensional measurements.
- Determine the position and diameter of individual holes.

## Computer Vision Pipeline

The inspection system follows a structured image-processing pipeline:

1. **Image Acquisition:** Load grayscale images and analyse their intensity histograms.
2. **Image Preprocessing:** Apply Gaussian filtering to reduce noise and improve image quality.
3. **Morphological Processing:** Apply morphological operations when necessary to detach touching connecting rods.
4. **Image Segmentation:** Perform binary segmentation using Otsu's thresholding method.
5. **Connected Component Labelling:** Identify and label individual foreground objects.
6. **Component Analysis:** Extract contours, analyse geometric properties and identify internal holes.
7. **Object Classification:** Distinguish Type A and Type B connecting rods from distractor objects.
8. **Geometric Feature Extraction:** Calculate the barycentre, orientation, length, width and hole dimensions.
9. **Inspection Output:** Display and report the extracted information for each valid connecting rod.

## Methodology

### 1. Image Preprocessing and Segmentation

The input images are processed using classical image-processing techniques:

- Grayscale image loading.
- Histogram analysis.
- Gaussian filtering (`cv2.GaussianBlur`).
- Otsu's automatic thresholding (`cv2.threshold`).
- Binary image inversion to obtain white foreground objects on a black background.

### 2. Connected Component Analysis

Connected component labelling is performed using OpenCV's `cv2.connectedComponentsWithStats()`.

Each detected component is assigned a unique label, allowing the system to extract its:

- Bounding box.
- Area.
- Width and height.
- Centroid coordinates.

### 3. Distractor Detection and Rejection

The system is extended to handle images containing irrelevant objects such as screws, washers and other metallic components.

Object-level analysis uses:

- Contour detection (`cv2.findContours`).
- Contour hierarchy analysis.
- Hole detection and counting.
- Haralick circularity analysis.
- Geometric feature evaluation.

Components are classified according to their detected hole count:

| Component | Classification |
|---|---|
| One hole | Type A |
| Two holes | Type B |
| Other configurations | Distractor |

Circularity analysis provides additional geometric information to help distinguish elongated connecting rods from round objects.

### 4. Iron Powder and Noise Handling

To improve robustness under contaminated inspection conditions, the preprocessing pipeline is extended using:

- Gaussian filtering for general noise reduction.
- Bilateral filtering (`cv2.bilateralFilter`) for edge-preserving smoothing.
- Otsu thresholding for image segmentation.
- Connected component area filtering to suppress small foreground regions.

A minimum component area threshold of 100 pixels is used in the reported experiment to remove small granules associated with iron-powder contamination.

### 5. Geometric Feature Extraction

For every valid connecting rod, the system extracts:

| Feature | Description |
|---|---|
| Type | Type A or Type B |
| Barycentre | Centre coordinates (x, y) |
| Orientation | Major-axis angle (θ), modulo π |
| Length (L) | Major dimension of the minimum area rectangle |
| Width (W) | Minor dimension of the minimum area rectangle |
| Width at Barycentre (WB) | Width measured through the barycentre along the minor axis |
| Hole Position | Centre coordinates of each detected hole |
| Hole Diameter | Estimated diameter of each hole |

The implementation uses image moments, contour geometry and `cv2.minAreaRect()` to estimate the geometric properties of each component.

## Technologies and Libraries

| Technology | Application |
|---|---|
| Python | Main programming language |
| OpenCV | Image processing, segmentation and contour analysis |
| NumPy | Numerical operations and array processing |
| SciPy | Scientific computing and mathematical operations |
| Matplotlib | Image visualisation and result plotting |
| Jupyter Notebook | Development and experimentation |

## Installation and Execution

### Requirements

- Python 3
- Jupyter Notebook
- OpenCV
- NumPy
- SciPy
- Matplotlib

### Install Dependencies

```bash
pip install opencv-python numpy scipy matplotlib jupyter
```

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Visual-Inspection-of-Motorcycle-Connecting-Rods.git

cd Visual-Inspection-of-Motorcycle-Connecting-Rods
```

### Run the Notebook

```bash
jupyter notebook Final_Project_Computer_Vision.ipynb
```

The original notebook was developed using Google Colab and Google Drive for image access. For local execution, update the image-directory path to point to the downloaded dataset.

## Project Results

The system produces visual inspection outputs containing:

- Detected and labelled connecting rods.
- Type A and Type B classification.
- Distractor identification.
- Barycentre coordinates.
- Major-axis orientation.
- Length and width measurements.
- Hole positions and diameter estimates.

Intermediate processing images are also visualised to support debugging and evaluation of the individual image-processing stages.

## Future Improvements

Potential extensions to the existing system include:

- Camera calibration for real-world dimensional measurements.
- Improved separation of touching components.
- Deep-learning-based object detection and instance segmentation.
- Open-vocabulary detection using Grounding DINO.
- Promptable segmentation using the Segment Anything Model (SAM).
- Vision-Language Models (VLMs) for semantic inspection and automated reporting.
- ROS 2 integration for vision-guided robotic manipulation and sorting.
- Vision-Language-Action (VLA) approaches for intelligent robotic inspection.

## Academic Context

Developed as a project for the **Image Processing and Computer Vision** course within the Master's Degree in Automation Engineering at **Alma Mater Studiorum – University of Bologna**, Academic Year 2024–2025.

**Course Instructor:** Prof. Luigi Di Stefano

## License

This project is released under the MIT License. See the [LICENSE](LICENSE) file for details.
