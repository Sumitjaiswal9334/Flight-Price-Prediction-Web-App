# ✈️ Flight Price Prediction Web App

An end-to-end Machine Learning web application that predicts flight ticket prices based on multiple travel features such as airline, source, destination, departure time, arrival time, duration, and total stops.

This project demonstrates the complete ML lifecycle including:

- Data Preprocessing
- Feature Engineering
- Model Training
- Model Evaluation
- Flask Integration
- Web Deployment

---

# 🚀 Features

✅ Real-time Flight Price Prediction  
✅ Interactive Web Interface  
✅ Machine Learning Powered Predictions  
✅ Flask Backend Integration  
✅ Deployment Ready Project Structure  
✅ End-to-End ML Project  

---

# 🧠 Tech Stack

## Machine Learning
- Python
- Pandas
- NumPy
- Scikit-learn

## Backend
- Flask

## Frontend
- HTML
- CSS
- Bootstrap

## Deployment
- Render Compatible

---

# 📂 Project Structure

```bash
Flight-Price-Prediction-Web-App/
│
├── static/                  # CSS, Images
├── templates/               # HTML Templates
│   └── home.html
│
├── app.py                   # Flask Application
├── flight_price.ipynb       # Model Training Notebook
├── flight_rf.pkl            # Trained Random Forest Model
├── Procfile                 # Deployment File
├── requirements.txt         # Dependencies
├── README.md
└── .gitignore
```

---

# ⚙️ Machine Learning Workflow

## 1️⃣ Data Collection

The dataset contains historical flight booking details including:

- Airline
- Source
- Destination
- Journey Date
- Departure Time
- Arrival Time
- Duration
- Total Stops

---

## 2️⃣ Data Preprocessing

Performed:
- Missing Value Handling
- Datetime Conversion
- Feature Extraction
- One-Hot Encoding
- Data Cleaning

---

## 3️⃣ Feature Engineering

Extracted important features such as:

- Journey Day
- Journey Month
- Departure Hour
- Arrival Hour
- Flight Duration

---

## 4️⃣ Model Training

Algorithms tested:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

✅ Final Model Used:
### Random Forest Regressor

Reason:
- Better Accuracy
- Reduced Overfitting
- Strong Performance on Regression Tasks

---

# 🌐 Web Application

The Flask web app allows users to:

- Select Airline
- Choose Source & Destination
- Enter Travel Timings
- Select Total Stops
- Predict Flight Ticket Price Instantly

---

# 🖥️ Installation & Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/Flight-Price-Prediction-Web-App.git
```

---

## 2️⃣ Move into Project Directory

```bash
cd Flight-Price-Prediction-Web-App
```

---

## 3️⃣ Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows
```bash
venv\Scripts\activate
```

#### Linux/Mac
```bash
source venv/bin/activate
```

---

## 4️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 5️⃣ Run Flask Application

```bash
python app.py
```

---

# 📈 Prediction Output

The application predicts:

```bash
Your Flight price is Rs. XXXXX
```

based on user inputs.

---
## 📸 Project Preview

<p align="center">
  <img src="static/homepage.png" alt="Project Screenshot" width="800"/>
</p>

---

# 📌 Future Improvements

- Live Flight API Integration
- Deep Learning Models
- Cloud Deployment
- Authentication System
- Better UI/UX
- Mobile Responsive Design

---

# 💡 What I Learned

Through this project, I gained hands-on experience in:

- End-to-End Machine Learning Pipeline
- Data Preprocessing & Feature Engineering
- Model Building & Evaluation
- Flask Web Development
- ML Model Deployment
- Frontend & Backend Integration

---


# ⭐ Support

If you found this project useful, give it a ⭐ on GitHub.
