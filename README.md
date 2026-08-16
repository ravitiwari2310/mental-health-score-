https://mental-health-score-2-wjhg.onrender.com/ website link 
Absolutely. Based on your deployed project, I can make the README professional and suitable for your **GitHub repository/portfolio**. I checked the live website as well: it is a **Student Wellness Analytics / Mental Health Signal** application that predicts a mental-health score from **0–10** using lifestyle, academic, digital-habit, and stress-related inputs. ([Mental Health Signal][1])

# 🧠 Mental Health Signal — Student Wellness Analytics

A machine learning web application that provides an **informational mental health score from 0–10** based on academic habits, digital behavior, lifestyle patterns, and perceived stress.

> **⚠️ Disclaimer:** This project is intended for educational and informational purposes only. It is **not a medical or clinical diagnosis** and should not be used as a substitute for professional mental-health advice.

## 🌐 Live Demo

**Live Website:**
[https://mental-health-score-2-wjhg.onrender.com/](https://mental-health-score-2-wjhg.onrender.com/)

The application is deployed using **Render** and provides a simple web interface where users can enter their information and receive a predicted mental health score.

---

## 📌 Project Overview

Mental health can be influenced by several aspects of daily life, including:

* 📱 Screen time and phone usage
* 🎓 Academic workload
* 😴 Sleep duration
* 🏃 Physical activity
* 📚 Study hours
* 😟 Perceived stress
* 🌎 Country and demographic information
* 💻 Digital platform usage

This project uses a **Machine Learning model** to analyze these factors and generate a predicted mental health score between **0 and 10**.

The goal is to demonstrate how machine learning can be integrated into a practical web application for **student wellness analytics**.

---

## ✨ Features

* 🧠 Machine-learning-based mental health score prediction
* 📊 Score generated on a **0–10 scale**
* 👤 User profile information
* 🎓 Academic and digital habit analysis
* 📱 Screen-time and phone-unlock inputs
* 🏃 Physical activity tracking
* 😴 Sleep-duration input
* 😟 Perceived stress-level selection
* 🌐 Interactive web interface
* ⚡ Fast prediction through a REST API
* ☁️ Cloud deployment using Render
* 🔄 Option to run another prediction

---

## 🖥️ User Inputs

The application collects information from three main categories.

### 1. Profile

* Age
* Gender
* Country

### 2. Academic & Digital Habits

* Academic level
* Most-used platform
* Primary purpose of platform usage
* Average daily screen time
* Daily phone unlocks

### 3. Lifestyle & Stress

* Study hours per day
* Physical activity per day
* Sleep per night
* Perceived stress level:

  * Low
  * Medium
  * High
  * Very High

The live application currently exposes these inputs through its web interface. ([Mental Health Signal][1])

---

## 🏗️ System Architecture

```text
                    ┌─────────────────────┐
                    │      User           │
                    │  Web Browser        │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Frontend          │
                    │   HTML / CSS / JS   │
                    └──────────┬──────────┘
                               │
                         API Request
                               │
                               ▼
                    ┌─────────────────────┐
                    │      FastAPI        │
                    │     Backend         │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Preprocessing       │
                    │ & Feature Encoding   │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Trained ML Model    │
                    │ Mental_Health_      │
                    │ Model.pkl            │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Predicted Score     │
                    │      0 – 10         │
                    └─────────────────────┘
```

---

## 🛠️ Technology Stack

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* FastAPI
* Pydantic
* Uvicorn

### Machine Learning

* Scikit-learn
* Pandas
* Joblib

### Deployment

* Render
* GitHub

---

## 🤖 Machine Learning Workflow

The machine learning pipeline follows these major steps:

```text
Raw Dataset
     ↓
Data Cleaning
     ↓
Exploratory Data Analysis
     ↓
Feature Engineering
     ↓
Categorical Encoding
     ↓
Feature Preprocessing
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Model Serialization
     ↓
FastAPI Integration
     ↓
Web Application
     ↓
Render Deployment
```

The trained model is saved and loaded using **Joblib**, allowing the FastAPI backend to make predictions without retraining the model every time the application starts.

---

## 🔌 Backend API

The backend is developed using **FastAPI**.

The application loads the trained model:

```python
model = joblib.load("Mental_Health_Model.pkl")
```

User data is received through a structured API request and passed to the trained model to generate the predicted score.

FastAPI is responsible for:

1. Receiving user input
2. Validating the input
3. Preparing the features
4. Passing the features to the ML model
5. Generating the prediction
6. Returning the prediction to the frontend

---

## 📁 Project Structure

```text
mental-health/
│
├── main.py
├── Mental_Health_Model.pkl
├── requirements.txt
├── .python-version
│
├── static/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── templates/
│   └── index.html
│
└── README.md
```

> The exact folder structure may vary depending on how the frontend files are organized in the repository.

---

## ⚙️ Installation & Local Setup

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd mental-health
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the FastAPI application

```bash
uvicorn main:app --reload
```

The application should then be available locally at:

```text
http://127.0.0.1:8000
```

---

## 📦 Requirements

The project uses dependencies such as:

```text
fastapi
uvicorn
pydantic
joblib
pandas
scikit-learn
```

For reproducibility, the project should use the versions specified in `requirements.txt`.

---

## ☁️ Deployment

The application is deployed on **Render**.

Deployment process:

```text
GitHub Repository
        ↓
      Render
        ↓
Build Environment
        ↓
Install requirements
        ↓
Start FastAPI server
        ↓
Public Web Application
```

### Render Start Command

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

The deployed application is available at:

**[https://mental-health-score-2-wjhg.onrender.com/](https://mental-health-score-2-wjhg.onrender.com/)**

---

## 🎯 Project Objectives

The main objectives of this project are:

* To build an end-to-end machine learning application.
* To understand the complete ML deployment lifecycle.
* To integrate a trained ML model with a FastAPI backend.
* To create a user-friendly web interface.
* To deploy the application on a cloud platform.
* To demonstrate how lifestyle and behavioral data can be used for analytical predictions.

---

## 🔮 Future Improvements

Possible improvements include:

* 📈 Add prediction history and visualization
* 📊 Provide personalized trend analysis
* 🔐 Add user authentication
* 🗄️ Store prediction history in a database
* 📱 Improve mobile responsiveness
* 📉 Add model performance metrics to the dashboard
* 🔄 Implement automated model retraining
* 🧪 Add model monitoring and data validation
* 🚀 Add CI/CD using GitHub Actions
* 🧠 Compare multiple machine-learning algorithms
* 📋 Provide more detailed explanations of prediction factors

---

## ⚠️ Important Disclaimer

This application is an **educational machine-learning project**.

The generated score should **not** be interpreted as a medical diagnosis, psychological assessment, or professional recommendation.

If someone is experiencing mental-health difficulties, they should seek appropriate support from a qualified professional or a trusted person.

---

## 👨‍💻 Author

**Ravi Tiwari**

B.Tech Mechanical Engineering
Punjab Engineering College (PEC), Chandigarh

### Skills Demonstrated

* Python
* Pandas
* Scikit-learn
* Machine Learning
* FastAPI
* REST APIs
* HTML / CSS / JavaScript
* Git & GitHub
* Cloud Deployment
* Render

---

## ⭐ Project

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

**Live Demo:**
[https://mental-health-score-2-wjhg.onrender.com/](https://mental-health-score-2-wjhg.onrender.com/)

[1]: https://mental-health-score-2-wjhg.onrender.com/ "Mental Health Signal — Student Wellness Analytics"
