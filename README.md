# 🫁 PulmoScan AI — Chest X-Ray Analysis System

<div align="center">

![PulmoScan Banner](https://img.shields.io/badge/PulmoScan-AI%20Medical%20System-00f0ff?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZD0iTTEyIDJDNi40OCAyIDIgNi40OCAyIDEycy40OCA5LjUyIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMSAxNy45M1Y0LjA3YzMuOTQuNDkgNyAzLjg1IDcgNy45M3MtMy4wNiA3LjQ0LTcgNy45M3oiLz48L3N2Zz4=)

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-pulmoscan--frontend.vercel.app-00f0ff?style=for-the-badge)](https://pulmoscan-frontend.vercel.app)
[![Backend](https://img.shields.io/badge/⚡%20Backend-Railway-a855f7?style=for-the-badge)](https://pulmoscan-backend-production.up.railway.app)
[![Model Accuracy](https://img.shields.io/badge/🎯%20Accuracy-96.22%25-22d3ee?style=for-the-badge)](#model-performance)
[![License](https://img.shields.io/badge/📄%20License-MIT-f472b6?style=for-the-badge)](#license)

**An AI-powered chest X-ray analysis system that detects COVID-19, Lung Opacity, Normal, and Viral Pneumonia with 96.22% accuracy.**

[🚀 Live Demo](https://pulmoscan-frontend.vercel.app) · [📊 Model Info](#model-performance) · [⚙️ Setup](#installation)

</div>

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🧠 **AI Diagnosis** | Deep learning model classifies chest X-rays into 4 categories |
| 🎯 **Grad-CAM Visualization** | Heatmap showing which lung regions influenced the diagnosis |
| 💬 **AI Medical Chatbot** | Report-aware assistant supporting Urdu, English & more |
| 📊 **Probability Bars** | Animated confidence scores for all disease categories |
| 📄 **PDF Export** | Download complete diagnostic report as PDF |
| 🕒 **Scan History** | View and manage previous scan results |
| 🌐 **Multilingual** | Chatbot supports multiple languages including Urdu |
| 📱 **Responsive** | Works on desktop and mobile devices |

---

## 🖥️ Screenshots

> **Analysis Dashboard** — Real-time diagnosis with Grad-CAM heatmap

```
<img width="959" height="448" alt="image" src="https://github.com/user-attachments/assets/687c6631-f58d-4d0f-8fda-8529035eedd6" />
<img width="959" height="448" alt="image" src="https://github.com/user-attachments/assets/ac0b3e3a-4dd9-4372-939c-6ee38a13fb10" />



## 🎯 Model Performance

| Metric | Value |
|--------|-------|
| **Test Accuracy** | **96.22%** |
| **Best Validation Accuracy** | **96.63%** |
| **Total Test Images** | **3,175** |
| **Framework** | PyTorch |
| **Architecture** | Custom CNN |

### Per-Class Accuracy

| Class | Correct | Total | Accuracy |
|-------|---------|-------|----------|
| COVID-19 | 533 | 542 | **98.3%** |
| Lung Opacity | 854 | 902 | **94.7%** |
| Normal | 1,471 | 1,529 | **96.2%** |
| Viral Pneumonia | 197 | 202 | **97.5%** |

### Confusion Matrix

```
                COVID    Lung Opacity    Normal    Viral Pneumonia
COVID            533          4            5             0
Lung Opacity       0        854           48             0
Normal             3         50         1471             5
Viral Pneumonia    0          0            5           197
```

> **Dataset:** Kaggle Chest X-Ray Images (COVID-19, Pneumonia)

---

## 🛠️ Tech Stack

### Frontend
- **Next.js 14** (App Router)
- **TypeScript**
- **CSS Modules** — Custom cyberpunk dark theme
- **Deployed on:** Vercel

### Backend
- **FastAPI** — REST API
- **PyTorch** — Deep learning model
- **Uvicorn** — ASGI server
- **Grad-CAM** — Heatmap visualization
- **Deployed on:** Railway

---

## ⚙️ Installation

### Prerequisites
- Node.js 18+
- Python 3.10+
- Git

### 1. Clone the repositories

```bash
# Frontend
git clone https://github.com/laraib052/pulmoscan-frontend.git

# Backend
git clone https://github.com/laraib052/pulmoscan-backend.git
```

### 2. Backend Setup

```bash
cd pulmoscan-backend

# Create virtual environment
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Create .env file
echo ALLOWED_ORIGINS=http://localhost:3000 > .env

# Run backend
python run.py
```

Backend will start at: `http://localhost:8000`

### 3. Frontend Setup

```bash
cd pulmoscan-frontend

# Install dependencies
npm install

# Create .env.local
echo NEXT_PUBLIC_API_URL=http://localhost:8000 > .env.local
echo GROQ_API_KEY=your_groq_api_key >> .env.local

# Run frontend
npm run dev
```

Frontend will start at: `http://localhost:3000`

---

## 🌐 Deployment

| Service | Platform | URL |
|---------|----------|-----|
| Frontend | Vercel | https://pulmoscan-frontend.vercel.app |
| Backend | Railway | https://pulmoscan-backend-production.up.railway.app |

---

## 📁 Project Structure

```
pulmoscan-frontend/
├── app/
│   ├── page.tsx          # Main app — all screens
│   ├── layout.tsx        # Global layout
│   ├── page.module.css   # Cyberpunk CSS theme
│   └── api/
│       └── chat/
│           └── route.ts  # AI chatbot API route
├── components/
│   ├── Chatbot.tsx       # AI Medical Assistant
│   ├── ModelInfo.tsx     # Model performance dashboard
│   ├── PatientForm.tsx   # Patient details form
│   └── ScanHistory.tsx   # Previous scans history
└── public/

pulmoscan-backend/
├── app/
│   ├── main.py           # FastAPI application
│   ├── predictor.py      # PyTorch model inference
│   └── report_gen.py     # PDF report generation
├── pulmoscan_model.pt    # Trained model weights
├── requirements.txt
└── run.py
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check + model status |
| `POST` | `/predict` | Upload X-ray → get diagnosis |
| `POST` | `/gradcam` | Generate Grad-CAM heatmap |

---

## ⚠️ Disclaimer

> **FOR RESEARCH & EDUCATIONAL USE ONLY**
> This system is not intended for clinical diagnosis.
> Always consult a qualified medical professional for medical advice.

---

## 👩‍💻 Developer

**Laraib** — Computer Science Student

[![GitHub](https://img.shields.io/badge/GitHub-laraib052-181717?style=flat&logo=github)](https://github.com/laraib052)

---

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">

**Made with ❤️ for medical AI research**

⭐ Star this repo if you found it helpful!

</div>
