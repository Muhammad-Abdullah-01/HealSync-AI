# 🧠 HealSync AI — AI-Powered Healthcare Assistant

> **HealSync AI** is a state-of-the-art, intelligent healthcare assistant built with Python, Streamlit, Machine Learning, NLP, and MongoDB. It acts as a comprehensive portal bridging patient care, AI-driven diagnostics, and seamless doctor-patient communication.

---

[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![AI Models](https://img.shields.io/badge/AI-NLP%20%7C%20ML%20%7C%20DL-7B1FA2?logo=huggingface&logoColor=white)](https://huggingface.co/)
[![Licence](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 📌 Project Overview

**HealSync AI** is designed to empower patients with predictive health tools, a personalized medical AI chatbot, emotional companion assistance, and direct communication channels with doctors. It integrates advanced machine learning classifiers and natural language models to evaluate risk factors and recommend actionable health pathways.

---

## 🚀 Key Features

### 👤 Patient Portal
*   **Secure Authentication:** Patient registration and login dashboards.
*   **AI Medical Chatbot:** Instantly query medical and wellness questions powered by LLMs.
*   **Emotional Support AI:** A companion chat module designed to help relieve loneliness and provide mental wellness support.
*   **Predictive Health Analyzers:**
    *   *Heart Disease Risk Assessment:* Predict cardiovascular risks using key vitals.
    *   *Stress Level Indicator:* Evaluate mental and physical stress markers.
    *   *Calorie & Lifestyle Advisor:* Tailored metabolic and dietary recommendations.
    *   *Genetic Test Recommendation:* Evaluates genetic testing necessity based on familial history.
*   **Medical Document Upload:** Securely upload and manage digital medical records and prescriptions.
*   **Direct Messaging:** Chat with verified doctors and receive digital prescriptions.

### 👨‍⚕️ Doctor Dashboard
*   **Patient Inbox:** Review messages sent by patients and respond to medical queries.
*   **Digital Prescription Tool:** Issue structured digital prescriptions containing medication names, dosages, and instructions.
*   **Vitals Tracking:** View patient histories and AI-predicted risks.

### 🛡️ Administrator Panel
*   **User Management:** Oversee patient and doctor registrations.
*   **System Controls:** Administrative validation checks and user removal options.

---

## 🧠 AI & Machine Learning Architecture

The system utilizes specialized algorithms for each clinical assessment module:

| Module | Technology Stack | Purpose / Description |
| :--- | :--- | :--- |
| **Medical Chatbot** | `TinyLlama-1.1B-Chat` (HuggingFace) | High-performance local text generation for clinical FAQs. |
| **Emotional Support** | `Google Gemini Pro` | Provides conversational empathy and mental health guidance. |
| **Heart Risk Predictor** | `XGBoost` | Classifies cardiac risk based on clinical vitals. |
| **Stress Predictor** | `K-Nearest Neighbors (KNN)` | Predicts stress index based on sleep quality and physiological input. |
| **Lifestyle Advisor** | `TensorFlow / Keras` | Recommends daily habits and dietary adjustments. |
| **Genetic Advisor** | `XGBoost + SMOTE` | Evaluates genetic predispositions using balanced data techniques. |

---

## 🏗️ Project Architecture

```text
       ┌───────────┐
       │   USER    │
       └─────┬─────┘
             ▼
       ┌───────────┐
       │ ui/app.py │  (Streamlit Entrypoint & Auth)
       └─────┬─────┘
             ▼
    ┌─────────────────┐
    │ ui/dashboard.py │ (Role-Based Patient/Doctor/Admin Views)
    └────────┬────────┘
             ▼
   ┌──────────────────┐
   │   services/*.py  │ (Core ML Predictors, Chat & Database APIs)
   └────────┬─────────┘
             ▼
┌────────────────────────┐
│ MongoDB + AI Models    │ (Data Persistence & Inference Engines)
└────────────────────────┘
```

---

## 🛠️ Setup & Installation

### Prerequisites
*   **Python:** Version 3.10 or higher.
*   **MongoDB:** Installed and running locally (`mongodb://localhost:27017`).
*   **Gemini API Key:** Configured in `services/companion_engine.py` (or set up via environment variables).

### Step 1: Clone the Repository
```bash
git clone https://github.com/Muhammad-Abdullah-01/HealSync-AI.git
cd HealSync-AI
```

### Step 2: Install Dependencies
Create a virtual environment (optional but recommended) and install requirements:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Step 3: Run the Streamlit Application
Start the Streamlit server:
```bash
streamlit run ui/app.py
```
Open `http://localhost:8501` in your browser to access **HealSync AI**.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
