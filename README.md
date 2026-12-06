# 🌿 GreenCode Analyzer

> Predict the environmental and financial cost of your code *before* you deploy.

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.41-FF4B4B.svg)](https://streamlit.io)

GreenCode Analyzer is a proactive tool that predicts:
- ⚡ **Energy usage** (Joules / kWh)
- 🌍 **Carbon emissions** (gCO₂, region-based)
- 💸 **Cloud execution cost** (USD)

Unlike traditional profilers that only measure energy *after* execution, GreenCode uses a **Hybrid Prediction Engine** (Physics-based modeling + XGBoost ML) to estimate resource usage from static analysis. The physics model gives a first estimate and the ML model learns to correct its error.

---

## 🚀 Features

* **Static Analysis**: Parses Python AST to extract >30 complexity metrics.
* **Hybrid ML Engine**: Combines hardware power constants with an XGBoost ML residual corrector.
* **Carbon Mapping**: Calculates emissions based on real-world regional grid intensity (India, US, EU, Canada, etc.).
* **Cost Estimation**: Predicts execution costs across AWS, GCP, and Azure instances.
* **Comparison Mode**: Compare two code implementations side-by-side to see which is "greener".
* **Green Score**: Grants an A-D efficiency badge based on Normalized Energy per SLOC.

---

## 💻 Installation & Usage

### 1. Requirements
Ensure you have Python 3.11+ installed. 
Clone the repository and install the dependencies:

```bash
git clone https://github.com/ahmadaquib/GreenCode-v2.git
cd GreenCode-v2
python -m venv venv
source venv/bin/activate  # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Train the ML Model (First Time Only)
Generate the synthetic dataset and train the XGBoost residual model:
```bash
python -m core.train_model
```
*(This creates `models/residual_model.pkl` and `models/model_meta.json`)*

### 3. Run the Dashboard
Run the Streamlit dashboard:
```bash
streamlit run app.py
```
Open `http://localhost:8501` in your browser.

---

## 🧠 How it Works

1. **AST Parsing:** Extracts cyclomatic complexity, loop depths, I/O patterns, etc.
2. **Physics Estimation:** `Power = P_cpu + P_mem + P_io + P_net` based on an AWS t3.medium profile.
3. **ML Correction:** XGBoost model predicts the residual error (Actual - Physics), correcting for non-linear code behaviors.
4. **Carbon Engine:** Multiplies energy (kWh) by Regional Carbon Intensity (gCO₂/kWh).

---

## 📊 Results and limitations

On the bundled **synthetic** dataset (10,000 samples, 80/20 train/test split; see `models/model_meta.json`), the hybrid model reduces mean absolute error on the held-out test set from **10.96 J** (physics-only) to **3.24 J**, with a test R² of **0.87**.

These numbers show that the pipeline works end to end. They are not measurements of real programs on real hardware, because the training energy values are generated from a model, not metered. The full evaluation is in the paper linked below.

---

## ☁️ Deploying to HuggingFace Spaces (Free)

You can host this dashboard for free to share with the world:
1. Create a free account at [HuggingFace Spaces](https://huggingface.co/spaces).
2. Create a new Space, choose **Streamlit** as the SDK.
3. Upload the contents of this repository.
4. HuggingFace will automatically install `requirements.txt` and launch `app.py`.

---

## 📄 Paper

**GreenCode: A Hybrid Model for Accurate and Efficient Carbon and Cost Prediction** (IEEE, 2026)
Read it on [IEEE Xplore](https://ieeexplore.ieee.org/document/11525639).

---

*Co-authored by Aquib & Team for INDIACom.*
