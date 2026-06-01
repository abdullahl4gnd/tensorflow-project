# ✈️ Aircraft Damage Detection

A deep learning image classification app that detects whether an aircraft has damage, using a **VGG16** transfer learning model built with TensorFlow/Keras.

---

## 📌 Overview

This project uses a pre-trained **VGG16** convolutional neural network (CNN) fine-tuned on the [Aircraft Damage Dataset v1](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/ZjXM4RKxlBK9__ZjHBLl5A/aircraft-damage-dataset-v1.tar) to perform **binary classification**:

- `0` → No Damage
- `1` → Damage Detected

---

## 🗂️ Project Structure

```
├── app.ipynb                        # Main Jupyter notebook
├── requirements.txt                 # Python dependencies
├── aircraft_damage_dataset_v1/
│   ├── train/                       # Training images
│   ├── valid/                       # Validation images
│   └── test/                        # Test images
```

---

## 🧠 Model Architecture

- **Base model:** VGG16 (pretrained on ImageNet, frozen layers)
- **Custom head:**
  - Flatten
  - Dense(512, ReLU) → Dropout(0.3)
  - Dense(512, ReLU) → Dropout(0.3)
  - Dense(1, Sigmoid)
- **Loss:** Binary Crossentropy
- **Optimizer:** Adam (lr=0.0001)
- **Input size:** 224×224×3

---

## 🚀 Getting Started

### 1. Clone or download the project

```bash
git clone <your-repo-url>
cd <project-folder>
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
venv\Scripts\Activate.ps1        # Windows
source venv/bin/activate          # macOS/Linux
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook app.ipynb
```

> The notebook will automatically download and extract the dataset on first run.

---

## 📊 Training

- **Epochs:** 5
- **Batch size:** 32
- **Seed:** 42 (for reproducibility)
- Training and validation loss/accuracy curves are plotted after training.

---

## 🧪 Evaluation

After training, the model is evaluated on the test set and prints:

```
Test Loss: x.xxxx
Test Accuracy: x.xxxx
```

It also displays a sample test image with its **true label** and **predicted label**.

---

## 📦 Dataset

The dataset is automatically downloaded from IBM Cloud Object Storage when you run the notebook. It contains aircraft images labeled as damaged or undamaged, split into `train`, `valid`, and `test` directories.

---

## ⚙️ Requirements

See `requirements.txt` for the full list. Key packages:

| Package | Version |
|---|---|
| tensorflow-cpu | 2.17.1 |
| keras | (bundled with TF) |
| pandas | 2.2.3 |
| pillow | 11.1.0 |
| matplotlib | 3.9.2 |
| torch (CPU) | 2.2.0 |

---

## 📝 Notes

- This project uses **CPU-only** versions of TensorFlow and PyTorch. If you have a GPU, replace with the GPU builds for faster training.
- On Windows, always use `python -m pip install` instead of `pip install` if you encounter Application Control policy errors.