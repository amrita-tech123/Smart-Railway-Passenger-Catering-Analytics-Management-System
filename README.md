# 🚆 Smart Railway Passenger, Catering & Analytics Management System

### Multilingual Voice Assistant | Data Analytics | Machine Learning | Business Intelligence

## 📌 Project Overview

The **Smart Railway Passenger, Catering & Analytics Management System** is a data-driven project designed to analyze railway passenger services, catering operations, train performance, complaints, and station facilities.

The project combines Python, SQL Server, Machine Learning, and Power BI to transform railway-related datasets into meaningful insights and interactive dashboards.

It also includes a multilingual voice assistant that supports **Hindi and English**, with both Speech-to-Text (voice input) and Text-to-Speech (voice output) functionality.

The main objective is to improve data-based decision-making, understand passenger requirements, analyze railway service performance, and provide a user-friendly railway information system.

## 🎯 Project Objectives

- Analyze passenger booking and travel patterns.
- Identify popular railway routes and stations.
- Analyze food orders, sales, and catering revenue.
- Monitor train punctuality and delay patterns.
- Analyze passenger complaints and feedback.
- Evaluate station facilities and passenger satisfaction.
- Predict passenger and food demand using Machine Learning.
- Develop interactive Power BI dashboards.
- Implement a Hindi and English multilingual voice assistant.
- Organize railway information using a SQL Server database.

## 🚀 Main Features and Modules

### 1. Passenger Analytics
- Passenger booking analysis.
- Route and station-wise passenger trends.
- Daily, monthly, and seasonal travel patterns.
- Peak travel period identification.
- Passenger demand prediction.

### 2. Food and Catering Analytics
- Food order and sales analysis.
- Popular food item identification.
- Vegetarian and non-vegetarian demand analysis.
- Station-wise catering demand.
- Catering revenue analysis.
- Food demand forecasting.

### 3. Train Operations Analytics
- Train arrival and departure analysis.
- Train delay analysis.
- Route performance monitoring.
- Train punctuality analysis.
- Passenger traffic analysis.

### 4. Complaint and Feedback Analytics
- Complaint category analysis.
- Station-wise complaint analysis.
- Complaint resolution time.
- Passenger feedback and satisfaction analysis.

### 5. Passenger Facilities Analytics
- Waiting room facility analysis.
- Washroom and drinking water availability.
- Wheelchair assistance.
- Facility ratings and feedback.

### 6. Machine Learning
- Passenger demand prediction.
- Food demand prediction.
- Sales and revenue forecasting.
- Data-driven performance analysis.

### 7. Multilingual Voice Assistant
- Hindi language support.
- English language support.
- Speech-to-Text (voice input).
- Text-to-Speech (voice output).
- Railway-related query assistance.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming and data processing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL Server | Database management |
| SSMS | Database administration |
| Power BI | Interactive dashboards |
| Scikit-learn | Machine Learning |
| Streamlit | Web application development |
| gTTS | Text-to-Speech |
| SpeechRecognition | Speech-to-Text |
| Excel | Dataset preparation |
| VS Code | Development environment |

## 🗄️ Database Modules

The proposed database includes the following tables:

- `passengers`
- `trains`
- `stations`
- `train_routes`
- `bookings`
- `payments`
- `food_items`
- `food_categories`
- `food_vendors`
- `food_orders`
- `food_order_items`
- `complaints`
- `feedback`
- `facilities`
- `staff`
- `notifications`

These tables will be connected using primary keys and foreign keys.

## 📊 Power BI Dashboards

The project aims to develop five major dashboards:

1. Passenger Analytics Dashboard
2. Food and Catering Analytics Dashboard
3. Train Operations Dashboard
4. Complaint and Feedback Dashboard
5. Executive Summary Dashboard

## 📁 Project Folder Structure

```text
Smart_Railway_Analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_passenger_analysis.ipynb
│   ├── 03_food_analysis.ipynb
│   └── 04_train_analysis.ipynb
│
├── database/
│   └── railway_database.sql
│
├── voice_assistant/
│   ├── text_to_speech.py
│   ├── speech_to_text.py
│   └── assistant.py
│
├── dashboard/
│   └── railway_dashboard.pbix
│
├── app.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Smart_Railway_Analytics.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Smart_Railway_Analytics
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 4: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 5: Run the Application

```bash
streamlit run app.py
```

## 📈 Data Analytics Workflow

1. Collect or prepare railway-related datasets.
2. Perform data cleaning using Python and Pandas.
3. Conduct Exploratory Data Analysis (EDA).
4. Store structured information in SQL Server.
5. Perform analytical SQL queries.
6. Develop Machine Learning models.
7. Create interactive Power BI dashboards.
8. Integrate analytics into the Streamlit application.
9. Implement Hindi and English voice assistance.

## 🔮 Future Enhancements

- Integration with authorized live railway data sources.
- Real-time train status and tracking.
- Live passenger booking integration.
- Online food ordering and payment integration.
- Advanced passenger demand forecasting.
- Mobile application support.
- Improved multilingual conversational assistance.

## 👨‍💻 Team Members

**OJT Project Team**

| Member | Responsibility |
|---|---|
| Member 1 | Dataset Collection, Python and Data Analytics |
| Member 2 | SQL Server and Database Management |
| Member 3 | Machine Learning and Power BI |

## 📚 Project Type

- On-the-Job Training (OJT) Project
- Data Analytics
- Database Management
- Machine Learning
- Business Intelligence

## ⚠️ Disclaimer

This is an educational and training project. Initial analysis will use sample, simulated, or publicly available datasets. It is not an official Indian Railways application and does not represent live railway services or booking data.

## ⭐ Conclusion

The Smart Railway Passenger, Catering & Analytics Management System aims to demonstrate how data analytics, machine learning, database management, and multilingual voice technology can be combined to understand railway operations and passenger service requirements.

**Developed as an On-the-Job Training (OJT) Project.**

---

⭐ If you find this project useful, consider giving the repository a star!
