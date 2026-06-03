# Making Bar Graphs Accessible for Visually Impaired

Master's Thesis Research Project

## Overview

Bar charts are widely used for presenting statistical and analytical information. However, visually impaired users face significant challenges when interpreting graphical content.

This research proposes an automated computer vision system that extracts textual and numerical information from bar chart images. The system combines Optical Character Recognition (OCR) and image processing techniques to identify graph components and predict bar values.

The project was completed as part of a Master's research thesis.

---

## Problem Statement

Visual information contained in bar charts is difficult to access using traditional screen readers.

The objective of this research is to automatically extract:

- Graph title
- X-axis label
- Y-axis label
- Category names
- Numerical values
- Bar information

and convert them into machine-readable text.

---

## Research Objectives

- Extract textual information from bar chart images.
- Detect bars automatically using image processing.
- Predict numerical values represented by bars.
- Support graphs with visible values.
- Support graphs without visible values.
- Evaluate performance using generated datasets.

---

## Graph Aesthetics Extracted

The proposed system extracts:

- Title
- X Label
- X Values
- Y Label
- Y Values
- Bar Values

---

## Dataset Generation

No public dataset was available that satisfied the requirements of this research.

Therefore, custom datasets were generated using:

- Matplotlib
- MATLAB

Two categories of graphs were created:

### Bar Graphs With Values

Graphs where numerical values are displayed directly above bars.

### Bar Graphs Without Values

Graphs where values must be predicted using bar heights and Y-axis mapping.

Ground truth values were stored separately and used for evaluation.

---

## Proposed Methodology

The system consists of three major stages:

### 1. Text Extraction

Text information is extracted using Tesseract OCR.

Steps:

1. Resize image
2. Convert image to grayscale
3. Apply OCR
4. Extract textual components
5. Sort text according to position

---

### 2. Bar Detection

Bars are detected using OpenCV contour analysis.

Steps:

1. Convert image to grayscale
2. Apply thresholding
3. Detect contours
4. Identify bar contours
5. Sort bars from left to right

---

### 3. Value Prediction

For graphs without visible values:

1. Extract Y-axis values
2. Calculate value difference
3. Calculate pixel difference
4. Determine pixel-to-value ratio
5. Calculate bar heights
6. Predict numerical values

---

## Evaluation Metrics

The following metrics were used:

### Text Accuracy

Compare predicted text with ground truth text.

### Value Accuracy

Compare predicted values with original values.

### Mean Absolute Error (MAE)

Used to evaluate pixel deviation during value prediction.

---

## Results

### Matplotlib Dataset

| Class | Without Values (%) | With Values (%) |
|---------|---------|---------|
| Title | 90 | 95 |
| X Label | 95 | 95 |
| Y Label | 95 | 100 |
| X Values | 97.77 | 92 |
| Y Values | 89.47 | 95 |
| Bars Detected | 100 | 100 |
| Color Detected | 100 | 100 |
| Average Accuracy | 94.54 | 96.16 |

---

### MATLAB Dataset

| Class | Without Values (%) | With Values (%) |
|---------|---------|---------|
| Title | 90 | 85 |
| X Label | 95 | 90 |
| Y Label | 80 | 80 |
| X Values | 87.36 | 90.52 |
| Y Values | 84.21 | 88.42 |
| Bars Detected | 97.89 | 98.94 |
| Color Detected | 100 | 100 |
| Average Accuracy | 89.07 | 88.81 |

---

### Google Dataset

| Class | Without Values (%) | With Values (%) |
|---------|---------|---------|
| Title | 60 | 70 |
| X Label | 70 | 80 |
| Y Label | 60 | 80 |
| X Values | 71.42 | 73.80 |
| Y Values | 57.14 | 69.04 |
| Bars Detected | 80.95 | 88.09 |
| Color Detected | 100 | 100 |
| Average Accuracy | 66.58 | 76.82 |

---

## Mean Absolute Error (MAE)

| Dataset | MAE |
|---------|---------|
| Matplotlib | 3.15 |
| MATLAB | 3.21 |
| Google | 3.42 |

---

## Example Prediction

### True Text

- Country Vs GDP Per Capita
- GDP Per Capita
- Country
- England
- Canada
- Germany
- Australia
- Italy

### Predicted Text

- Country Vs GDP Per Capita
- GDP Per Capita
- Country
- England
- Canada
- Germany
- Australia
- Italy

### True Values

1592, 747, 1041, 408, 1817

### Predicted Values

1592, 747, 1041, 408, 1817

---

## Technologies Used

- Python
- OpenCV
- Tesseract OCR
- NumPy
- Matplotlib
- MATLAB
- Jupyter Notebook

---

## Repository Structure

```text
report/
source_code/
dataset_samples/
results/
README.md
```

---

## Future Work

- Deep learning based chart understanding
- Multi-chart support
- Graph type classification
- Improved OCR accuracy
- Integration with screen reader systems

---

## Author

Muhammad Ubaid

Master of Computer Science

LUMS