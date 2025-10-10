# 👗 Fashion Recommender System (Content-Based)

[![Streamlit](https://img.shields.io/badge/Streamlit-App-red)](https://streamlit.io/)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Keras](https://img.shields.io/badge/Keras-ResNet50-blue)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-NearestNeighbors-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

A fast, lightweight **content-based image recommender** that suggests visually similar fashion items.  
It uses **ResNet50 (ImageNet, no top, GAP)** to extract embeddings and **k-Nearest Neighbors (brute-force, Euclidean)** for retrieval.  
Built with a simple and friendly **Streamlit** UI.

---

## ✨ What it does

- 🔍 Extracts deep features from images using **ResNet50** (pretrained on ImageNet)
- 🧮 Normalizes embeddings and indexes them with **k-NN** (scikit-learn)
- 🖼️ Lets users upload an image and returns **top-N similar** images from your dataset
- ⚡ Two-step workflow:
  1) **Precompute embeddings** for all dataset images (`app.py`)
  2) **Serve recommendations** via Streamlit (`main.py`)

---


> Create the folders `images/`, `sample/`, and `uploads/` if they don’t exist.

---

## 🔧 Requirements

- Python 3.8–3.11
- TensorFlow 2.x
- Keras (bundled with TF 2.x)
- Streamlit
- scikit-learn
- Pillow, NumPy, tqdm, opencv-python

**Example `requirements.txt`:**
```txt
tensorflow>=2.10
numpy
pillow
scikit-learn
tqdm
opencv-python
streamlit
```



## 🛠️ Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/BytePhantom03/-Fashion_Recommender_System.git
cd -Fashion_Recommender_System

# 2. (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate         # macOS / Linux
# OR
venv\Scripts\activate            # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create required folders
mkdir -p images sample uploads

# 5. Add dataset images into `images/`
#    Add at least one sample query image in `sample/`

# 6. Precompute image embeddings (this creates embeddings.pkl & filenames.pkl)
python app.py

# 7. Run the Streamlit app
streamlit run main.py

