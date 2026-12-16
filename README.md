# A Deep Learning Framework for Kidney Stone Detection, Segmentation and Size Estimation

Final Year Project, BS Computer Science, University of Baltistan, Skardu.

**Team:** Konain Fatima, Shazia Kazim, Maryam Batool
**Supervisor:** Madam Noreen Maryam

## Pipeline
1. **Input verification:** MobileNetV3-Large (9 classes). Accepts an image only if it is kidney CT with probability of at least 0.85.
2. **Detection:** YOLOv11m, one class (`stone`).
3. **Segmentation:** Segment Anything Model (SAM), prompted by the detected boxes.
4. **Size estimation:** longest mask diameter, converted at an assumed 0.2 mm per pixel.

Web app: React front end, Flask back end.

## Structure
| Folder | Contents |
|---|---|
| `backend/` | Flask server and pipeline code |
| `frontend/` | React app |
| `notebooks/` | Training and evaluation notebooks |
| `data/` | Dataset configuration and notes |
| `models/` | Model weights |
| `docs/` | Figures and documentation |

## Setup
Python 3.11.

    git lfs install
    python -m venv venv
    venv\Scripts\activate
    pip install -r requirements.txt
    python backend/app.py

Install SAM from its official repository (facebookresearch/segment-anything). Front end:

    cd frontend
    npm install
    npm start

## Results
Detector metrics: to be added from the final training logs.

Input verification: 99.86% accuracy on a held-out test set of 1,434 images.

## Limitations
- Local data augmentation was done before splitting, so local train, validation and test subsets are not fully independent.
- Sizes are approximate 2D estimates based on an assumed pixel scale.

## Disclaimer
Academic research project. Not for clinical diagnosis.
