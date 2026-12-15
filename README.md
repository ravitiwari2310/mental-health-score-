
# 🧠 Mental Health Signal – Student Wellness Analytics

**Python | Machine Learning | FastAPI | Scikit-learn**

A machine learning web application that predicts a mental health score (0–10) based on lifestyle, academic habits, digital behaviour, and stress levels.

The idea is to explore how everyday habits such as sleep, screen time, physical activity, and study hours relate to student wellness through a simple interactive application.

---

## ★ Live Demo

<https://mental-health-score-2-wjhg.onrender.com/>

The application is deployed on Render. Users can enter their details through the web interface and get a predicted score.

---

## ★ About the Project

Mental health and daily habits are closely connected. Academic pressure, sleep patterns, screen time, and lifestyle choices can all be useful factors to explore when studying student wellness.

I built this project to understand how a trained machine learning model can be connected to a web application and made accessible through a simple interface.

The application takes user inputs, processes them through a trained ML model, and returns a predicted score between 0 and 10.

**What the project covers:**

- Machine learning-based score prediction.
- Lifestyle and academic habit analysis.
- Digital behaviour and screen-time inputs.
- Data preprocessing and feature encoding.
- Model integration with FastAPI.
- Interactive web interface.
- Deployment using Render.

---

## ★ Features

- Mental health score prediction on a 0–10 scale.
- User profile and demographic inputs.
- Academic habit information.
- Screen-time and phone usage analysis.
- Sleep and physical activity inputs.
- Stress-level selection.
- Fast prediction through a REST API.
- Option to submit another prediction.
- Cloud deployment with Render.

---

## ★ User Inputs

The application collects information from three main areas.

### 1. Profile

- Age
- Gender
- Country

### 2. Academic & Digital Habits

- Academic level
- Most-used digital platform
- Primary purpose of platform usage
- Average daily screen time
- Daily phone unlocks

### 3. Lifestyle & Stress

- Study hours per day
- Physical activity per day
- Sleep duration
- Perceived stress level:
  - Low
  - Medium
  - High
  - Very High

---

## ★ How It Works

The application follows a simple flow from user input to prediction.

```text
        User Input
             |
             ▼
       Web Interface
        HTML / CSS / JS
             |
             ▼
         FastAPI
          Backend
             |
             ▼
     Input Validation
             |
             ▼
   Feature Preprocessing
             |
             ▼
     Trained ML Model
      (Joblib / PKL)
             |
             ▼
     Predicted Score
          (0–10)
             |
             ▼
       Display Result
```

The model is loaded when the backend starts, so it can generate predictions without training the model again for every request.

---

## ★ Machine Learning Workflow

The project follows these steps:

```text
Raw Dataset
     |
     ▼
Data Cleaning
     |
     ▼
Exploratory Data Analysis
     |
     ▼
Feature Engineering
     |
     ▼
Categorical Encoding
     |
     ▼
Data Preprocessing
     |
     ▼
Model Training
     |
     ▼
Model Evaluation
     |
     ▼
Model Saving
     |
     ▼
FastAPI Integration
     |
     ▼
Web Application
     |
     ▼
Render Deployment
```

The trained model is saved using Joblib and loaded by the FastAPI backend whenever the application runs.

---

## ★ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data handling and preprocessing |
| Scikit-learn | Machine learning and preprocessing |
| Joblib | Saving and loading the trained model |
| FastAPI | Backend and API development |
| Pydantic | Input validation |
| Uvicorn | Running the FastAPI server |
| HTML | Webpage structure |
| CSS | Interface styling |
| JavaScript | Frontend interactions |
| Render | Cloud deployment |
| GitHub | Version control and project hosting |

---

## ★ Backend & API

The backend is developed using FastAPI.

It handles the complete prediction process:

1. Receives information from the frontend.
2. Validates the submitted inputs.
3. Prepares the features for the model.
4. Loads the trained model.
5. Generates the prediction.
6. Sends the result back to the frontend.

The trained model is loaded using Joblib:

```python
model = joblib.load("Mental_Health_Model.pkl")
```

---

## ★ Project Structure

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

*The structure above is based on the supplied project description. Adjust it if the actual repository has a different folder arrangement.*

---

## ★ How to Run Locally

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd mental-health
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Start the application

```bash
uvicorn main:app --reload
```

Open the following address in your browser:

```text
http://127.0.0.1:8000
```

---

## ★ Deployment

The application is deployed using Render.

Deployment flow:

```text
GitHub Repository
       |
       ▼
     Render
       |
       ▼
Install Dependencies
       |
       ▼
Start FastAPI Server
       |
       ▼
Live Web Application
```

**Start command:**

```bash
uvicorn main:app --host 0.0.0.0 --port $PORT
```

**Live Application:**  
https://mental-health-score-2-wjhg.onrender.com/

---

## ★ Future Improvements

Some areas that could be explored further:

- Add prediction history.
- Store results in a database.
- Include visual summaries of user inputs.
- Compare different machine learning algorithms.
- Add model performance metrics.
- Improve mobile responsiveness.
- Introduce model monitoring and data validation.
- Provide more information about the factors influencing predictions.

---

## ★ Disclaimer

This is an educational machine learning project intended for informational purposes only.

The predicted score is not a medical diagnosis or a clinical assessment. It should not be used as a substitute for professional mental health advice or support.

---

## ★ Project Links

**Live Demo:**  
https://mental-health-score-2-wjhg.onrender.com/

---

*Built as an end-to-end machine learning project, covering data preprocessing, model development, API integration, and cloud deployment.*
