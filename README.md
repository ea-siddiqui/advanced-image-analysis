# Advanced Image Analysis
An interactive image analysis tool built with **Streamlit** that provides two powerful analysis modes:  
- **Color Palette Extraction** using K-Means clustering  
- **HOG (Histogram of Oriented Gradients) Feature Extraction** for edge detection and texture analysis  

The app can be used with your own uploaded images or with a pre-loaded dataset (**Intel Image Classification**) to explore real-world landscape photos.

---

## ✨ Features

- **Two Input Sources**  
  - Upload any image (JPG, PNG, JPEG)  
  - Select from 6 landscape categories: *buildings, forest, glacier, mountain, sea, street* (using the Intel Image Classification dataset)

- **Color Palette Analysis**  
  - Extracts dominant colors using K-Means clustering (2–10 clusters)  
  - Displays colors as swatches with HEX codes and percentage coverage  
  - Advanced metrics: dominant color coverage, inertia (color variation), number of unique colors

- **HOG Feature Extraction**  
  - Visualizes edge orientation and gradient magnitude  
  - Shows total edge features, image resolution, and technical parameters (cell size, orientation bins)

- **Interactive Sidebar Controls**  
  - Choose analysis mode  
  - Adjust number of color clusters  
  - Select input source and category (when using dataset)

- **Responsive Layout** – Works in both desktop and mobile browsers.

---

## 🧰 Requirements

- Python 3.7+  
- Streamlit  
- OpenCV  
- scikit-learn  
- scikit-image  
- Pillow  
- NumPy  
- Matplotlib (implicitly used by scikit-image)  

For **Kaggle dataset download** (optional):  
- Kaggle API (`kaggle`)  
- `pyngrok` (if running in Google Colab with public URL)

---

## 🚀 Setup & Installation

### Option 1: Run in Google Colab (Recommended)

1. Open the provided notebook (`palette_finder.ipynb`) in Colab.
2. Run the first cell – it creates the `app.py` file with the full Streamlit app.
3. Follow the instructions in the second cell:
   - Upload your `kaggle.json` API key to download the Intel dataset.
   - The dataset will be automatically downloaded and extracted.
4. In the third cell, replace `"add_your_ngrok_token"` with your actual ngrok token.
   - Get a free token from [ngrok.com](https://ngrok.com/).
5. Run the third cell – it will install dependencies, start the Streamlit server, and output a public URL.
6. Click the URL to open the app in your browser.

### Option 2: Run Locally

1. Clone this repository or download the `app.py` file.
2. (Optional) Download the Intel Image Classification dataset from Kaggle:
   `
   kaggle datasets download -d puneet6060/intel-image-classification
   unzip intel-image-classification.zip
   `
3. Place the seg_train folder in the same directory as app.py (or modify DATASET_PATH in the code).
4. Install required packages:

  `pip install streamlit opencv-python scikit-learn scikit-image pillow numpy`

5. Run the app:

  `streamlit run app.py`
  Open the local URL (usually http://localhost:8501) in your browser.

---

## 📊 How to Use
1. Choose Input Source:
  - Upload Image – select a file from your device.
  - Dataset – pick a category from the dropdown, and a random image from that class will be loaded.

2. Select Analysis Mode:
  - Color Palette – adjust the number of clusters (2–10) to see dominant colors and their percentages.
  - HOG Feature Extraction – view the edge map and technical details.

3. View Results:
  - The original image appears on the left.
  - The right side shows the analysis results (color swatches or HOG visualization).
  - Expand the “Advanced Metrics” / “Technical Specifications” section for extra insights.

---

## 📁 Dataset
The Intel Image Classification dataset is used for the “Dataset” input source. It contains over 14,000 training images divided into six classes:
1. buildings – urban and architectural structures
2. forest – dense woodland
3. glacier – ice formations
4. mountain – mountainous landscapes
5. sea – ocean and coastal scenes
6. street – city streets and roads

If you run the app locally, you can substitute any folder structure with class subfolders (e.g., seg_train/class_name/).

---

## 🛠️ Technical Details
1. K-Means Clustering – used to group image pixels into dominant colors.
2. HOG (Histogram of Oriented Gradients) – implemented via skimage.feature.hog with 9 orientation bins, 8×8 pixels per cell, and 2×2 cells per block.
3. Image Processing – images are converted to RGB (for color) or grayscale (for HOG) using PIL and skimage.color.
4. Streamlit – powers the interactive UI with columns, expanders, and dynamic content.

---

## ⚠️ Notes
1. When running in Colab, the ngrok tunnel provides a temporary public URL. The session expires after a few hours.
2. For local use, ensure the dataset path matches your folder structure or simply use the upload option.
3. If you encounter a FileNotFoundError about the dataset, either download it manually or use the upload input.
