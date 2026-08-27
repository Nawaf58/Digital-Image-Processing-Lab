# Digital Image Processing: Denoising, Filtering & Enhancement

A Python and OpenCV-based computer vision assignment exploring spatial domain image enhancement, noise analysis, and filtering techniques across diverse synthetic and real-world grayscale benchmark images (`im1.tif`, `im2.tif`, `im3.tif`).

---

## Overview of Tasks

### Task 1: Basic Operations & Image Inspection (`im1.tif`)
* **Grayscale Loading & Rendering:** Imports baseline high-resolution `.tif` imagery via OpenCV and Matplotlib.
* **Pixel Intensity & Boundary Analysis:** Inspects coordinate matrices and spatial domain dimensions.

### Task 2: Noise Modeling, Profile Analysis & Denoising (`im2.tif`)
* **Intensity Strip Profiling (`strip_method`):** Analyzes cross-sectional 1D intensity slices across horizontal ($h/2$) and vertical ($w/2$) axes to detect noise patterns and periodic disturbances.
* **Gaussian Filtering (`cv2.GaussianBlur`):** Applies low-pass smoothing with a $5 \times 5$ spatial kernel to eliminate high-frequency noise while preserving structural edges.

### Task 3: Salt-and-Pepper Noise Simulation & Filtering (`im3.tif`)
* **Impulse Noise Injection (`add_salt_pepper`):** Simulates customizable salt ($p_a$) and pepper ($p_b$) bipolar impulse noise across random coordinate matrices.
* **Nonlinear Filter Evaluation:** Analyzes the behavior and restoration capability of spatial filters (such as Median Filtering) against heavy impulse noise.

---

## Technical Stack

* **Language:** Python 3.8+
* **Core Libraries:** `opencv-python` (`cv2`), `numpy`, `matplotlib`
* **Environment:** Google Colab / Jupyter Notebook

---

## Project Structure

```text
├── Task1.ipynb                  # Task 1: Image loading and basic inspection
├── Task2.ipynb                  # Task 2: Cross-sectional strip analysis & Gaussian blur
├── Task3.ipynb                  # Task 3: Impulse noise synthesis and filtering
├── im1.tif                      # Benchmark test image 1
├── im2.tif                      # Benchmark test image 2
├── im3.tif                      # Benchmark test image 3
└── README.md
```

---

## Getting Started

### Installation

Install required dependencies:

```bash
pip install opencv-python numpy matplotlib
```

### Running the Notebooks

Launch Jupyter Notebook or open the `.ipynb` files in Google Colab:

```bash
jupyter notebook
```

Upload the required `.tif` image files when prompted by the `google.colab.files.upload()` widget in the first execution cell of each task.

---

## Authors

* **Nawaf Albeshr**
