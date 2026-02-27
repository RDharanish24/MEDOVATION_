# 🏥 AI Health Monitor & Predictive System

An intelligent, full-stack health monitoring application that leverages Machine Learning to predict health risks and provides a bilingual AI health assistant for personalized guidance.

## 🚀 Overview

The **AI Health Monitor** is designed to provide users with real-time health insights. By taking biometrics such as heart rate, blood pressure, and sleep patterns, the system calculates health risk scores and categorizes the user's health status. It also features a bilingual support chatbot (English/Tamil) powered by Google Gemini.

---

## 🛠️ Tech Stack

- **Frontend**: React.js, Vite, Framer Motion, Lucide React
- **Backend**: Node.js, Express.js, MongoDB (Mongoose)
- **Chatbot API**: Python, Flask, Google Generative AI (Gemini)
- **ML Model API**: Python, Flask, Scikit-learn, Joblib, NumPy

---

## 📁 Project Structure

```text
ai-health-monitor/
├── ai-health-monitor/
│   ├── backend/        # Node.js Express API (Authentication & Data)
│   ├── frontend/       # React (Vite) User Interface
│   ├── chatbot/        # Python Flask API for Gemini Chatbot
│   └── model/          # Python Flask API for ML Risk Prediction
└── README.md           # This file
```

---

## ⚙️ Installation & Setup

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v16+)
- [Python](https://www.python.org/) (v3.8+)
- [MongoDB](https://www.mongodb.com/) (Atlas or Local)
- [Google Gemini API Key](https://aistudio.google.com/)

### 2. Backend Setup (Node.js)
```bash
cd ai-health-monitor/backend
npm install
```
Configure `.env` in the `backend` folder:
```env
PORT=4000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_jwt_secret
ML_API_URL=http://127.0.0.1:8000/predict
```

### 3. Frontend Setup (React)
```bash
cd ai-health-monitor/frontend
npm install
```

### 4. Chatbot & ML Model Setup (Python)
It is recommended to use virtual environments.

**Quick Setup (Unified):**
```bash
cd ai-health-monitor
pip install -r requirements.txt
```

**Individual Setup (Alternative):**

*Chatbot:*
```bash
cd ai-health-monitor/chatbot
pip install -r requirements.txt
```
Create a `.env` in `chatbot/`:
```env
GOOGLE_API_KEY=your_gemini_api_key
```

*ML Model:*
```bash
cd ai-health-monitor/model
pip install flask joblib numpy scikit-learn pandas
```

---

## 🏃 Running the Project

You need to run all four components for the full experience. Open four terminal windows:

### Terminal 1: ML Model API
```bash
cd ai-health-monitor/model
python app.py
```
*Running on: http://127.0.0.1:8000*

### Terminal 2: AI Chatbot API
```bash
cd ai-health-monitor/chatbot
python main.py
```
*Running on: http://127.0.0.1:5000*

### Terminal 3: Backend API
```bash
cd ai-health-monitor/backend
npm run dev
```
*Running on: http://127.0.0.1:4000*

### Terminal 4: Frontend UI
```bash
cd ai-health-monitor/frontend
npm run dev
```
*Running on: http://localhost:5173*

---

## 🌟 Key Features

- **Biometric Dashboard**: Track heart rate, BP, temperature, and BMI.
- **AI Health Risk Prediction**: Real-time classification of health status using ML.
- **Bilingual AI Support**: Chat with a health assistant in English or Tamil.
- **Personalized Analytics**: Visual representation of health trends and activity levels.
- **Modern UI**: Clean, glassmorphic design for an enhanced user experience.

---

