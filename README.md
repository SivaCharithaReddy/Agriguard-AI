<img width="1106" height="572" alt="Screenshot 2026-04-17 105122" src="https://github.com/user-attachments/assets/7bb8c747-0a66-4d7b-8779-767ceefb2f6c" /># 🌱 AgriGuard-AI: AI-Based Plant Disease Detection & Smart Farming Assistant

## 📌 Overview

AgriGuard-AI is an intelligent agriculture platform designed to help farmers detect plant diseases early and make informed farming decisions. By leveraging Artificial Intelligence, Computer Vision, and Machine Learning, the system analyzes plant leaf images and provides accurate disease predictions along with symptoms, preventive measures, and treatment recommendations. Similar AI-based crop disease detection systems have demonstrated strong effectiveness in supporting early diagnosis and reducing crop losses. ([Devpost - The home for hackathons][1])

The platform also includes multilingual support through an AI chatbot, making agricultural knowledge accessible to farmers in their preferred language.


## 🚀 Key Features

### 🔍 AI-Powered Disease Detection

* Upload a plant leaf image.
* Instant disease prediction using deep learning models.
* High-confidence classification of plant diseases.

### 🌿 Comprehensive Disease Guidance

* Detailed disease description.
* Symptoms identification.
* Preventive measures.
* Organic treatment recommendations.
* Chemical treatment suggestions.

### 🤖 Smart Farming Assistant

* AI chatbot for agriculture-related queries.
* Real-time guidance and support.
* Multilingual interaction capability.

### 🌐 User-Friendly Interface

* Simple and intuitive dashboard.
* Easy image upload functionality.
* Fast and responsive design.

---

## 🎯 Problem Statement

Plant diseases significantly reduce agricultural productivity and often go undetected until substantial crop damage has occurred. Traditional disease identification relies heavily on expert knowledge, which may not always be accessible to farmers. Early detection through AI can help minimize crop losses and improve farming efficiency. ([arXiv][2])

---

## 💡 Our Solution

AgriGuard-AI provides:

1. **Disease Detection using Deep Learning**
2. **Automated Recommendations**
3. **Multilingual Agricultural Assistance**
4. **Smart Farming Decision Support**

This enables farmers to take timely action and improve crop health management.

---

## 🛠️ Technology Stack

### Frontend

* Streamlit
* HTML
* CSS

### Backend

* Python

### Machine Learning

* TensorFlow / Keras
* CNN (Convolutional Neural Networks)
* OpenCV
* NumPy
* Pandas

### AI Assistant

* Gemini API / LLM Integration
* Multilingual Chatbot

---

## 📂 Project Structure

```bash
AgriGuard-AI/
│
├── app.py                     # Main Streamlit application
├── model/
│   ├── trained_model.h5       # Trained disease detection model
│
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
│
├── chatbot/
│   └── chatbot.py
│
├── assets/
│   ├── images/
│   └── icons/
│
├── requirements.txt
├── README.md
└── notebooks/
    └── model_training.ipynb
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/AgriGuard-AI.git
cd AgriGuard-AI
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

**Windows**

```bash
venv\Scripts\activate
```

**Linux/Mac**

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

After running:

```text
http://localhost:8501
```

Open the URL in your browser.

---

## 📊 Workflow

```text
Leaf Image Upload
        ↓
Image Preprocessing
        ↓
AI Disease Prediction
        ↓
Disease Identification
        ↓
Symptoms Analysis
        ↓
Treatment Recommendations
        ↓
Farmer Guidance

## 📈 Expected Benefits

* Early disease detection
* Reduced crop losses
* Improved productivity
* Faster decision-making
* Accessible agricultural knowledge
* Better farmer support through AI

---

## 🌍 Future Enhancements

* Weather-based disease forecasting
* Soil health analysis
* Crop yield prediction
* Mobile application deployment
* IoT sensor integration
* Voice-based farmer assistant
* Regional language expansion

---


## 👩‍🌾 Target Users

* Farmers
* Agricultural Students
* Researchers
* Agriculture Extension Officers
* Smart Farming Organizations

---
<img width="444" height="688" alt="Screenshot 2026-04-17 105305" src="https://github.com/user-attachments/assets/df32335c-f3a8-4ef9-8061-141a9a6d2326" />
<img width="442" height="622" alt="Screenshot 2026-04-17 105322" src="https://github.com/user-attachments/assets/8c996af8-dc18-4e55-b0c0-429ea08a02a2" />


## 🤝 Contributors

**Team AgriGuard-AI**

* Project Lead
* AI/ML Developer
* Frontend Developer
* Data Analyst


## 📜 License

This project is licensed under the MIT License.

---

## ❤️ Vision

**"Smart Farming, Smarter Future"**

Empowering farmers with AI-driven disease diagnosis, actionable insights, and multilingual assistance to create a more sustainable and productive agricultural ecosystem. 🌱🚜


