# Automatic Report Generation for Chest X‑Ray Images

A Tkinter desktop app that extracts radiomics‑like features from chest X‑ray images, trains/loads a classifier (CNN), evaluates performance, and generates a brief on‑image report (Findings, Impression, Observations, MeSH) for a prediction.

## Features
- GUI workflow to upload dataset, extract features, train/evaluate, and predict.
- Texture (GLCM) and histogram features from each image.
- Simple Keras CNN trained on extracted features.
- Confusion matrix and metrics (accuracy, precision, recall, F1).
- Report overlay on the predicted image.

## Project Structure
```
Chest-report-generation/
├── Dataset/                 # Place your data here: NORMAL/ and PNEUMONIA/
├── model/                   # Cached features & model artifacts (gitignored)
├── testImages/              # Sample images for single-image prediction
├── Main.py                  # Main Tkinter app
├── requirements.txt         # Python dependencies
├── run.bat                  # Windows helper to run the app
└── README.md                # This file
```

## Setup
1. Python 3.8+ recommended.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Ensure your dataset layout:
   ```
   Dataset/
   ├── NORMAL/
   │   └── <.jpeg files>
   └── PNEUMONIA/
       └── <.jpeg files>
   ```

## Run
- Windows (double-click): `run.bat`
- Or from terminal:
  ```bash
  python Main.py
  ```

## Workflow in the App
1. Upload Chest X‑Ray Dataset: choose the `Dataset/` folder (with `NORMAL/` and `PNEUMONIA/`).
2. Extract X‑Ray Features: builds and caches `model/X.npy`, `model/Y.npy`.
3. Run CNN Algorithm: trains or loads a saved Keras CNN (`model/model.json`, `model/model_weights.h5`).
4. Comparison Graph: view metrics for available models.
5. Report Generation from Test Image: pick an image from `testImages/` to classify and see the overlaid report.
