# SignBridge — Real Time Sign Language Interpretation for Inclusive Communication

**SignBridge** is an individual academic software project that provides **two real-time American Sign Language (ASL) interpretation interfaces**:

1. **Desktop CNN Application** (`desktop_cnn_app/`) — Tkinter GUI powered by OpenCV preprocessing and a two-layer hierarchical TensorFlow/Keras CNN with Hunspell spellcheck suggestions.
2. **Web MediaPipe Application** (`web_mediapipe_app/`) — Flask + Flask-SocketIO web interface using Google MediaPipe hand landmarks, a Random Forest classifier, and browser text-to-speech.

---

## Project Details

| Field | Details |
| :--- | :--- |
| **Project Name** | SignBridge |
| **Project Title** | Real Time Sign Language Interpretation for Inclusive Communication |
| **Project Type** | Individual / Single-Developer Project |
| **Project Developer** | Tanmay Shewale |
| **Project Guide** | Prof. Mr. Mahesh P. Bhandakkar |
| **Institution** | Matoshri Aasarabai Institute of Technology and Research Centre |
| **Academic Year** | 2025–26 |

> **Transparency & Open-Source Attribution:** Both core ML applications are adapted from existing **MIT-licensed open-source repositories** rather than written from scratch. All original copyright notices and `LICENSE` files are preserved untouched under [Original Open-Source Credits](#original-open-source-credits).

---

## Features

### Desktop CNN App (`desktop_cnn_app/`)
- Live webcam feed with Region of Interest (ROI) cropping and OpenCV preprocessing (grayscale, Gaussian blur, adaptive + Otsu thresholding).
- Two-layer hierarchical CNN classifier:
  - **Layer 1** (`model_new`): predicts `blank` + `A–Z` (27 classes).
  - **Layer 2 specialists** (`model-bw_dru`, `model-bw_tkdi`, `model-bw_smn`): refines commonly confused letters (`D/R/U`, `D/I/K/T`, `M/N/S`).
- Tkinter desktop interface displaying detected character, formed word, sentence, and clickable Hunspell suggestions.
- Dataset folder generator (`FoldersCreation.py`) and webcam capture utilities (`TrainingDataCollection.py`, `TestingDataCollection.py`).

### Web MediaPipe App (`web_mediapipe_app/`)
- Real-time 21-point hand landmark tracking via MediaPipe Hands (`mp.solutions.hands`).
- Random Forest classifier (`model.p`) supporting **33 classes** (`A–Z`, `Hello`, `Done`, `Thank You`, `I Love you`, `Sorry`, `Please`, `You are welcome.`).
- Flask + Flask-SocketIO web dashboard streaming annotated video (`/video_feed`) and broadcasting predictions with confidence scores over WebSockets.
- Local offline-ready sign reference carousel (`static/`), **Reset** control, and **Speak** button (Web Speech API).
- Standalone OpenCV inference script (`inference_classifier.py`) and training pipeline (`collect_imgs.py`, `create_dataset.py`, `train_classifier.py`).

---

## Project Architecture

```text
SignBridge/
├── desktop_cnn_app/          # Tkinter + OpenCV + TensorFlow/Keras CNN (ASL A–Z + blank)
│   ├── Application.py        # Main entry point (rebranded window title & footer)
│   ├── FoldersCreation.py
│   ├── TrainingDataCollection.py
│   ├── TestingDataCollection.py
│   ├── Models/               # Pre-trained CNN JSON/H5 pairs & Model.ipynb
│   ├── images/               # Documentation images & animated GIF preview
│   ├── requirements.txt
│   └── LICENSE               # Original MIT License (preserved untouched)
├── web_mediapipe_app/        # Flask + SocketIO + MediaPipe + Random Forest (33 classes)
│   ├── app.py                # Main entry point (env-based SECRET_KEY, safe MODEL_PATH)
│   ├── inference_classifier.py
│   ├── collect_imgs.py
│   ├── create_dataset.py
│   ├── train_classifier.py
│   ├── templates/
│   │   └── index.html        # Rebranded SignBridge single-developer UI
│   ├── static/               # Local ASL & word reference images for the web UI
│   ├── model.p               # Pre-trained Random Forest model
│   ├── data.pickle           # Extracted MediaPipe landmark dataset
│   ├── requirements.txt      # Pinned mediapipe==0.10.21 & opencv-contrib-python<4.12
│   └── LICENSE               # Original MIT License (preserved untouched)
├── .env.example              # Safe environment variable template
├── .gitignore
└── README.md
```

---

## Technologies Used

| Component | Stack |
| :--- | :--- |
| **Desktop CNN App** | Python 3.10, Tkinter (stdlib), OpenCV, TensorFlow/Keras (models saved with TF 2.3.1 / Keras 2.2.4 & 2.4.0), NumPy, Pillow, CyHunspell, PyEnchant |
| **Web MediaPipe App** | Python 3.10, Flask 3.0, Flask-SocketIO, MediaPipe (`0.10.21`), OpenCV, NumPy, scikit-learn (Random Forest), Matplotlib, Bootstrap 5, Web Speech API |
| **Documentation** | Markdown |

---

## Installation & Setup

### Prerequisites
- **Python 3.10 (64-bit)** is recommended for **both** applications (better compatibility with TensorFlow 2.x and `mediapipe==0.10.21` than Python 3.13+).
- A connected **webcam** for live gesture recognition.
- On Windows, **Microsoft C++ Build Tools** may be needed if `cyhunspell` compiles from source.

### 1. Web MediaPipe App (`web_mediapipe_app/`)
```powershell
cd web_mediapipe_app
py -3.10 -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
*(Optional)* Configure environment variables (see `.env.example`):
```powershell
$env:SECRET_KEY = "replace-with-a-strong-random-key"
$env:FLASK_DEBUG = "false"
```
If `SECRET_KEY` is omitted, `app.py` generates a temporary random key automatically on startup.

### 2. Desktop CNN App (`desktop_cnn_app/`)
```powershell
cd desktop_cnn_app
py -3.10 -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
> **Windows note:** `tkinter` is built into standard Python installations on Windows and is intentionally excluded from `requirements.txt`. For legacy Keras `2.2.4` / `2.4.0` JSON models, install `tensorflow<2.16` (or configure `tf-keras`).

---

## Execution Commands

### Run Web MediaPipe App
```powershell
cd web_mediapipe_app
.\venv\Scripts\Activate.ps1
python app.py
```
Open **`http://127.0.0.1:5000/`** in your browser.

Standalone OpenCV webcam inference (no browser UI):
```powershell
python inference_classifier.py
```
Press `q` to quit.

### Run Desktop CNN App
```powershell
cd desktop_cnn_app
.\venv\Scripts\Activate.ps1
python Application.py
```

---

## Screenshots & Demo Placeholders

*(Capture real screenshots after running on a webcam-enabled machine and place them in `docs/screenshots/`. No fabricated images are included.)*

| Screen | Placeholder Path |
| :--- | :--- |
| Desktop CNN App Interface | `docs/screenshots/desktop-cnn-ui.png` *(pending — webcam required)* |
| Web MediaPipe App Homepage | `docs/screenshots/web-home-ui.png` *(pending — webcam required)* |
| Live Sign Detection (Landmarks + Label) | `docs/screenshots/live-detection.png` *(pending — webcam required)* |

---

## Known Limitations

1. **Legacy MediaPipe API:** `web_mediapipe_app` relies on `mp.solutions.hands` (removed in MediaPipe `>=0.10.30`). `requirements.txt` pins `mediapipe==0.10.21` and `opencv-contrib-python<4.12`.
2. **`scikit-learn` version mismatch:** `web_mediapipe_app/model.p` was pickled with `scikit-learn 1.5.1`, whereas upstream `requirements.txt` lists `scikit-learn~=1.3.0`. Upgrade to `1.5.1` or retrain with `train_classifier.py` if unpickling fails.
3. **Legacy Keras model format:** `desktop_cnn_app/Models/*.json` / `.h5` were trained with TensorFlow `2.3.1` (`Keras 2.2.4 / 2.4.0`); use `tensorflow<2.16` if Keras 3 rejects the schema.
4. **Hardcoded training path in `Model.ipynb`:** `desktop_cnn_app/Models/Model.ipynb` references `S:/Projects/...`. Update this path before retraining.
5. **Excluded large datasets/videos:** Raw image datasets (`dataSet/` ~442 MB, `data/` ~133 MB) and `outputVideo.mp4` (~50 MB) are excluded via `.gitignore` to keep the repository lightweight.
6. **Hardware requirement:** Real-time inference requires a webcam (`cv2.VideoCapture(0)`).

---

## What Was Modified for SignBridge vs. Upstream Code

**SignBridge customizations & integration by Tanmay Shewale (2025–26):**
- Consolidated both applications into one clean, GitHub-ready repository with unified `.gitignore`, `.env.example`, and documentation.
- Rebranded `web_mediapipe_app/templates/index.html` for **SignBridge** (single-developer layout, SignBridge visual theme, local `static/` reference images replacing third-party GitHub Pages hotlinks and old branding).
- Rebranded `desktop_cnn_app/Application.py` window title, heading, and footer label for **SignBridge** without altering CNN architecture, model weights, or prediction logic.
- Hardened `web_mediapipe_app/app.py` (removed hardcoded Flask `'secret!'`, added environment-based `SECRET_KEY` and `FLASK_DEBUG`, switched `./model.p` to a script-relative path).
- Fixed `desktop_cnn_app/requirements.txt` (removed stdlib `tkinter`) and `web_mediapipe_app/requirements.txt` (pinned `mediapipe==0.10.21` and `opencv-contrib-python<4.12`).

**Unchanged upstream core:**
- CNN architecture, training notebook, and `.json`/`.h5` weights in `desktop_cnn_app/Models/`.
- MediaPipe hand-landmark extraction, Random Forest classifier (`model.p`), and core Flask/SocketIO streaming logic in `web_mediapipe_app/`.

---

## Original Open-Source Credits

Both upstream codebases are released under the **MIT License**. Their original copyright notices and `LICENSE` files remain completely intact and separate from Tanmay Shewale's SignBridge project identity:

- **Desktop CNN Application (`desktop_cnn_app/`):**
  - MIT License — Copyright (c) 2021 **Nikhil Gupta**
  - See [`desktop_cnn_app/LICENSE`](desktop_cnn_app/LICENSE).
- **Web MediaPipe Application (`web_mediapipe_app/`):**
  - MIT License — Copyright (c) 2024 **Ujjwal Raj**, **Krishna Raj**, **Prashant Kumar**, **Rajnish Puri**
  - Upstream repository: [`https://github.com/uzibytes/sign2text`](https://github.com/uzibytes/sign2text)
  - See [`web_mediapipe_app/LICENSE`](web_mediapipe_app/LICENSE).
