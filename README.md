# Communication Buddy

Real-time **facial + vocal emotion analysis** that checks whether your expression and voice are in sync — then returns practical feedback to help improve communication skills.

Built for interview practice, public-speaking confidence, and private skill-building.

[![Python](https://img.shields.io/badge/Python-3.7%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)

---

## Why this project

Many people struggle with confidence while speaking — especially in interviews or presentations. Facial emotion and voice tone often drift apart under stress (for example, a calm face with a nervous voice).

**Communication Buddy** gives users a private practice space:

1. Capture webcam + microphone input in real time  
2. Predict facial emotion with a CNN  
3. Predict vocal emotion with an LSTM on MFCC features  
4. Compare both signals for **sync / mismatch**  
5. Show a simple feedback report on the web UI  

---

## Highlights for recruiters

| Focus | What this repo shows |
| --- | --- |
| Multimodal AI | Vision + audio emotion models working together |
| Deep learning | CNN (FER-2013) and LSTM (TESS) training notebooks |
| Real-time systems | OpenCV face detection + live microphone capture |
| Full-stack delivery | Flask app, HTML/CSS templates, MJPEG video stream |
| Product thinking | Feedback UX for interview / communication practice |
| Team delivery | Built collaboratively under hackathon constraints |

---

## What it does

- Detects one of four emotions from the face: **Fear, Happiness, Sadness, Neutral**
- Detects matching emotion classes from voice modulation
- Aggregates predictions over a session and compares facial vs vocal majority labels
- Renders a results page with human-readable feedback and a sync verdict
- Provides a marketing-style landing page so the model is usable without opening notebooks

### Emotion sync logic (runtime)

During a session, face and speech predictions are appended to `face_result.txt` and `speech_result.txt`.  
On `/result`, the app takes the **most frequent** label from each stream and checks:

- **In sync** → facial majority == vocal majority  
- **Not in sync** → labels differ (useful interview-feedback signal)

---

## System architecture

```text
Webcam frame                     Microphone clip (~1s)
     │                                  │
     ▼                                  ▼
Haar Cascade face ROI            WAV recording
     │                                  │
  48×48 grayscale                    MFCC (40)
     │                                  │
 face_model.h5 (CNN)             speech_model.h5 (LSTM)
     │                                  │
 Facial emotion label            Vocal emotion label
     └──────────────┬───────────────────┘
                    ▼
           Sync check + report
                    ▼
         Flask templates (result.html)
```

---

## Models

### 1) Facial emotion — CNN

| Item | Detail |
| --- | --- |
| Dataset | [FER-2013](https://www.kaggle.com/datasets/msambare/fer2013) |
| Selected classes | Fear, Happiness, Sadness, Neutral |
| Input | 48×48 grayscale face crop |
| Architecture | Conv2D stack (64→128→256→512) + BatchNorm + Dropout + Dense(4, softmax) |
| Training | Adam, categorical cross-entropy, EarlyStopping + ReduceLROnPlateau, ~40 epochs max |
| Artifact | `face_model.h5` |
| Notebook | `Facial_emotion_detection.ipynb` |
| Approx. val accuracy | ~**67%** (saved training run; early-stopped) |

### 2) Speech emotion — LSTM

| Item | Detail |
| --- | --- |
| Dataset | [TESS — Toronto Emotional Speech Set](https://tspace.library.utoronto.ca/handle/1807/24487) |
| Features | 40 MFCCs via `librosa` (3s audio window) |
| Architecture | LSTM(123) → Dense(64) → Dense(32) → Dense(4, softmax) |
| Training | Adam, categorical cross-entropy, 100 epochs, batch size 100 |
| Artifact | `speech_model.h5` |
| Notebook | `speech_emotion_detection.ipynb` |
| Approx. final val accuracy | ~**90%+** on the notebook validation split |

> Training metrics are taken from saved notebook outputs and can vary with environment / data split.

---

## Repository map

| Path | Role |
| --- | --- |
| `app.py` | Flask server: live stream, prediction loop, results route |
| `Facial_emotion_detection.ipynb` | Train / export facial CNN |
| `speech_emotion_detection.ipynb` | Train / export speech LSTM |
| `real_time_testing.ipynb` | Desktop OpenCV prototype for dual-model inference |
| `face_model.h5` / `speech_model.h5` | Saved Keras models |
| `haarcascade_frontalface_default.xml` | OpenCV face detector |
| `templates/` | Landing, live-predict, and results pages |
| `static/` | CSS, JS, images |
| `docs/` | Project report PDF |
| `requirements.txt` | Environment freeze from the original build machine |

---

## Tech stack

- **Backend:** Python, Flask  
- **Vision:** OpenCV, TensorFlow / Keras CNN  
- **Audio:** sounddevice, wavio, librosa (MFCC), Keras LSTM  
- **Frontend:** HTML5, CSS, JavaScript  
- **Experimentation:** Jupyter Notebooks / Google Colab  

---

## Quick start

### 1) Clone

```bash
git clone https://github.com/avinashdhakne/Communication-Buddy.git
cd Communication-Buddy
```

### 2) Create a virtual environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
```

### 3) Install dependencies

The checked-in `requirements.txt` is a full environment freeze. For a leaner local setup, start with:

```bash
pip install -r requirements-minimal.txt
```

Or install the pinned freeze if you want maximum reproducibility with the original environment:

```bash
pip install -r requirements.txt
```

### 4) Run the app

```bash
python app.py
```

Open **http://localhost:5000**

Typical flow:

1. Landing page (`/`)  
2. Start camera session (`/predict` → live MJPEG at `/camera`)  
3. View feedback report (`/result`)

### Hardware needed

- Webcam  
- Microphone  
- Allow browser / OS permissions for both

---

## Project structure

```text
Communication-Buddy/
├── app.py
├── requirements.txt
├── requirements-minimal.txt      # proposed addition
├── face_model.h5
├── speech_model.h5
├── haarcascade_frontalface_default.xml
├── Facial_emotion_detection.ipynb
├── speech_emotion_detection.ipynb
├── real_time_testing.ipynb
├── templates/
│   ├── index.html
│   ├── index1.html
│   └── result.html
├── static/
│   ├── css/
│   ├── js/
│   └── image/
└── docs/
    └── AI_Application_to_Help_You_Improve_Your_Communication_Skill.pdf
```

---

## Skills demonstrated

- End-to-end ML product: data → model → inference → UI  
- Multimodal signal fusion (face + voice)  
- Real-time media pipelines (camera frames + short audio clips)  
- Classical CV (Haar cascades) combined with deep learning  
- Audio feature engineering (MFCC)  
- Flask deployment of TensorFlow models  
- Collaborative hackathon-to-portfolio delivery  

---

## Limitations

- Runs best on a local machine with camera/mic access (not a fully cloud-hosted streaming demo)
- Emotion set is limited to four classes for practical sync comparison
- Majority-vote sync is a simple heuristic, not a calibrated confidence score
- Some paths / model filenames in experimental notebooks differ from the Flask app artifacts — use the `.h5` files at repo root for app runtime
- Educational / prototype feedback system — not a clinical or professional assessment tool

---

## Roadmap ideas

- Vocabulary / phrasing suggestions from spoken text  
- Body-language cues in addition to face + voice  
- Text-to-emotion insights  
- Mobile client  
- Cleaner cloud deployment with browser MediaStream APIs  

---

## Team

| Name | GitHub |
| --- | --- |
| Avinash Dhakne | [@avinashdhakne](https://github.com/avinashdhakne) |
| Devanshu Kishor Dalal | [@devanshukd04](https://github.com/devanshukd04) |
| Yash Gaherwar | [@yashgaherwar](https://github.com/yashgaherwar) |
| Tanishq Deshpande | [@tanishq252](https://github.com/tanishq252) |

Further reading: [`docs/AI_Application_to_Help_You_Improve_Your_Communication_Skill.pdf`](docs/AI_Application_to_Help_You_Improve_Your_Communication_Skill.pdf)

---

## License

No license file is currently attached. Consider adding an **MIT** (or similar) `LICENSE` if you want others to reuse the project freely.

---

*If this helped you practice or inspired a similar multimodal project, a star is appreciated.*
