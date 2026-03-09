# 🌊 FluidFlow
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**FluidFlow** is an early warning system for crowd crush prevention using physics-informed neural networks and computer vision.  
It analyzes CCTV footage to predict dangerous crowd conditions before they become visible, issuing alerts 30–120 seconds in advance.

---

## Features
- Computes crowd metrics: turbulence, pressure, Reynolds number
- Detects dangerous crowd situations early
- Works with existing CCTV video footage
- Lightweight and extensible Python code

---

## Project Structure
app.py # Main entry point
core/ # Core modules (physics, detection, forecasting)
scripts/ # Preprocessing, training, synthetic data generation
docs/ # Documentation
pyproject.toml # Python project config
requirements.txt # Python dependencies
README.md # This file
LICENSE # License file


> Note: Large files like `cache/`, `models/`, and videos in `data/videos/` are ignored by GitHub using `.gitignore`.

---

## Installation

1. Clone the repo:

```bash
git clone https://github.com/khushikantaria310/fluidflow.git
cd fluidflow

2. Create a virtual environment:

python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows

3. Install dependencies:

pip install -r requirements.txt

Demo Videos

Place three example video clips in the data/videos/ folder:
data/
└── videos/
    ├── normal_flow.mp4          # Steady, low-density crowd (< 2 people/m²)
    ├── transitional.mp4         # Increasing crowd density (2–4 people/m²)
    └── stampede_precursor.mp4   # High-density crowd, visible compression waves

Tips:

Duration: 60–90 seconds

Resolution: 720p

Size: Under 50 MB each

Compress with FFmpeg if needed:
ffmpeg -i input.mp4 -crf 28 output.mp4

4.Generate Training Data & Train LSTM

Generate synthetic data:

python scripts/generate_synthetic.py

Creates ~1200 crowd scenarios, each shaped (1200, 60, 4).

5.Train the LSTM forecaster:

python scripts/train_lstm.py

Takes ~5–8 minutes on CPU.

Best model saved at:

models/lstm_forecaster.pt

6. Precompute Metrics (Required Before Demo)

Compute metrics for each demo video:
python scripts/precompute.py data/videos/normal_flow.mp4
python scripts/precompute.py data/videos/transitional.mp4
python scripts/precompute.py data/videos/stampede_precursor.mp4
Calculates crowd density, pressure, turbulence, and Reynolds number.

7.Run the Application

Start the Streamlit app:

streamlit run app.py

Opens in browser at:

http://localhost:8501

Visualize crowd metrics and get early warnings in real-time.

Tech Stack 

- **Language:** Python 3.10  
- **Web App / Dashboard:** Streamlit  
- **Libraries:** NumPy, Pandas, PyTorch, OpenCV  
- **Models:** Physics-informed neural networks (LSTM forecaster)  
- **Data:** CCTV videos, synthetic training data
