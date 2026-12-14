---
title: Waste Classification with EfficientNetB0
emoji: ♻️
colorFrom: green
colorTo: green
sdk: docker
pinned: false
---

# ♻️ Waste Classification with EfficientNetB0

A B.Tech mini-project that classifies an uploaded image as **metal, paper, or plastic**. The browser shows the predicted material, a score for each class, and a recycling tip.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow_CPU-2.12-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-2.2-000000?style=for-the-badge&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Gunicorn-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## ✨ What it does

- Accepts image uploads through a file picker or drag and drop.
- Displays the top prediction and scores for all three waste categories.
- Shows a recycling tip for the predicted material.

## 🏗️ System architecture

```mermaid
flowchart LR
    A[Browser image upload] --> B[Flask prediction endpoint]
    B --> C[Decode RGB image and resize to 224 x 224]
    C --> D[EfficientNetB0 inference]
    W[best_weights.h5] --> D
    D --> E[Metal, paper and plastic scores]
    E --> F[Result and recycling tip in the browser]
```

The Flask app initializes the model on the first prediction request. The frontend uses HTML, CSS and JavaScript. TensorFlow runs on CPU, and the Dockerfile serves the app through Gunicorn on port `7860`.

## 📊 Model evaluation

The checked-in [classification report](classification_report.txt) records **97% accuracy on 772 evaluated images**. The report does not identify the evaluation split. This number is not a guarantee for new photos.

| Class | Precision | Recall | F1-score | Images |
| --- | ---: | ---: | ---: | ---: |
| Metal | 0.93 | 0.98 | 0.95 | 170 |
| Paper | 0.98 | 0.98 | 0.98 | 263 |
| Plastic | 0.98 | 0.96 | 0.97 | 339 |

[Confusion matrix](confusion_matrix.png) · [ROC curve](roc_curve.png)

## 🚀 Quick start

**Prediction setup:** The current app imports `AI_Training_Source_Code/model.py` and `AI_Training_Source_Code/data_loader.py`. These files are not included on `main`. Restore the original modules that match `best_weights.h5` before testing prediction from a fresh clone.

```bash
git clone https://github.com/Akriti369/CNN-Waste-Segregation-paper-metal-plastic-.git
cd CNN-Waste-Segregation-paper-metal-plastic-
python -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux, use `source .venv/bin/activate`. Then run:

```bash
python -m pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:7860`. Upload a sample image to check inference end to end. The homepage or `/health` response alone does not confirm the model has loaded.

## 📂 Repository structure

| File | Purpose |
| --- | --- |
| `app.py` | Flask routes, image preprocessing, and model loading |
| `index.html`, `style.css`, `script.js` | Upload interface and prediction results |
| `best_weights.h5` | Trained weights used by the app |
| `requirements.txt`, `Dockerfile` | Python dependencies and container setup |
| `classification_report.txt`, `confusion_matrix.png` | Saved evaluation results |

## 🔍 Scope

This prototype assigns one category to the entire image. It does not detect multiple items in one photo. Mixed materials or images unlike those used for training may be misclassified.