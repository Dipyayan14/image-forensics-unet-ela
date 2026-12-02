# Image Forensics: Tamper Detection & Segmentation using U-Net and ELA

This repository contains a hybrid image forensics pipeline designed to identify, localize, and segment manipulated areas in images. It utilizes a combined approach of **Error Level Analysis (ELA)** to uncover compression inconsistency anomalies and a deep learning **U-Net** semantic segmentation model trained on structural attributes.

---

## 🛠️ Tech Stack & Dependencies
- **Deep Learning Framework:** TensorFlow 2.x & Keras
- **Dataset Source:** TensorFlow Datasets (`tfds` - Oxford-IIIT Pet Dataset) & Custom Forensics Images (`.tif` format)
- **Image Processing:** Pillow (PIL), NumPy, Matplotlib
- **Version Control & Integration:** Git & Google Colab

---

## 📊 How the Project Was Built

### 1. Data Pipeline & Preprocessing
- **Ground-Truth Preprocessing:** Input images and pixel-level classification masks are resized to `128x128` pixels.
- **Normalization & Mapping:** Image tensor values are scaled to the range `[0, 1]`, and target labels are converted to a standard zero-based indexing scheme.
- **Data Augmentation:** Random left-to-right horizontal flips are introduced dynamically to reduce overfitting during training.
- **Caching & Prefetching:** Configured with `tf.data` prefetching and batching (`batch_size=64`) to maximize pipeline throughput and GPU utilization.

### 2. Error Level Analysis (ELA) Engine
- To expose digital manipulation, the system implements an ELA analyzer.
- ELA works by saving an image at a specific JPEG quality level (e.g., 90%) and evaluating the absolute pixel-wise difference between the original and the resaved image.
- Spliced, edited, or digitally altered regions show distinct differences in compression patterns compared to authentic areas.
- The output difference is programmatically scaled to amplify human visibility during inspection.

### 3. Deep Learning U-Net Architecture
- Built from scratch, the custom **U-Net** model includes:
  - **Encoder (Downsampling):** Multi-layered 2D Convolutional and MaxPooling blocks with Dropout layers (`0.3`) to extract hierarchical features.
  - **Bottleneck:** A dense double-convolutional intermediate block (1024 filters) that acts as the model's latent representation.
  - **Decoder (Upsampling):** Transposed convolutions matched with skip connections from matching encoder depths to reconstruct spatial features.
  - **Classifier:** A 1x1 Convolution with Softmax activation to perform pixel-level semantic classification.

### 4. Training
- Compiled with the **Adam** optimizer, **Sparse Categorical Crossentropy** loss, and monitored using **Pixel Accuracy**.
- Trained on a dataset for 20 epochs, achieving strong segmentation boundary metrics.

---

## 🚀 How to Run the Project

### Prerequisite Setup
Ensure you have Python 3.8+ installed along with GPU acceleration support for TensorFlow if possible.

```bash
pip install tensorflow tensorflow-datasets pillow matplotlib numpy
```

### Running in Google Colab
1. Run the dependencies cell to install `tensorflow-datasets` and import your standard modules.
2. Execute the preprocessing cells to configure your TensorFlow data loaders.
3. Run the **U-Net Model Definition** and train the network using the `model.fit()` cell.
4. To inspect your own forensic images, upload them to the root directory `/content/` and analyze them using:
   ```python
   display_forensic_results('/content/YOUR_IMAGE_NAME.tif', ela_multiplier=50)
   ```

### Local CLI Execution
You can export the script to a `.py` file and run locally:
```bash
python image_forensics.py
```
