# 🚀 COMPLAX – Smart Complaints. Right Priority.

### Intelligent Complaint Management Powered by Machine Learning and Data Structures

COMPLAX is a modern, multi-organization complaint management and prioritization platform designed to simplify complaint handling. It combines Machine Learning and Data Structures to automatically classify complaints and prioritize critical issues, helping organizations manage complaints efficiently.

<p align="center">
  <a href="https://complax-web.onrender.com/">
    <img src="https://img.shields.io/badge/LIVE_DEMO-Visit_COMPLAX-16A36A?style=for-the-badge" alt="Live Demo"/>
  </a>
  <a href="https://github.com/shivasurya982-web/COMPLAX">
    <img src="https://img.shields.io/badge/GITHUB-Source_Code-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
</p>

---

## 🌐 Live Application

**Live Website:** https://complax-web.onrender.com/

COMPLAX supports multiple organization types:

- Apartments
- Hostels
- Offices
- Other institutions

---

## 📸 Application Screenshots

### Dashboard and Complaint Management

<p align="center">
  <img src="https://github.com/user-attachments/assets/cea06944-2f29-4b18-a126-95459e40d4d3" width="48%" alt="COMPLAX Dashboard"/>
  <img src="https://github.com/user-attachments/assets/b20f7b78-86d7-40c8-9952-a67fda6d59fa" width="48%" alt="Complaint Management"/>
</p>

### Admin Panel and Organization Management

<p align="center">
  <img src="https://github.com/user-attachments/assets/f1da7b9e-1846-4b88-9792-da7ca920c507" width="48%" alt="Admin Panel"/>
  <img src="https://github.com/user-attachments/assets/090d0b88-7ac7-43de-9b39-19562d73e1e5" width="48%" alt="Organization Management"/>
</p>

---

## ✨ Key Features

### 🏢 Multi-Organization Architecture
- Supports multiple organizations.
- Supports apartments, hostels, offices and more.
- Separate organization environments.

### 🤖 AI-Powered Complaint Prioritization
- TF-IDF text vectorization.
- Decision Tree Classification.
- Automatically predicts High, Medium and Low complaint priorities.

### ⚡ DSA-Based Priority Queue
- Implements Heap-based Priority Queue using Python's `heapq`.
- Prioritizes critical complaints.
- Efficient insertion and retrieval operations.

### 📊 Dataset Management
- Global machine learning training dataset.
- Organization-specific datasets.
- Browser-based dataset management for administrators.

### 🔐 Organization Isolation
- Organization-specific complaint management.
- Data isolation between organizations.
- Separate organization administration.

### 📱 Responsive User Interface
- Modern Glassmorphism design.
- Mobile, tablet and desktop support.
- Progressive Web App installation support.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| UI & Icons | Lucide React, CSS |
| HTTP Client | Axios |
| Backend | Python, Flask, Flask-CORS |
| Machine Learning | Scikit-learn |
| Text Processing | TF-IDF |
| Classification | Decision Tree |
| Data Processing | Pandas |
| Model Storage | Joblib |
| Database | JSON-based persistent storage |
| Deployment | Render |

---

## 🧠 Machine Learning & DSA Implementation

COMPLAX combines Machine Learning and Data Structures to make complaint management more intelligent.

### 1. TF-IDF Vectorization

TF-IDF converts complaint descriptions into numerical representations that the machine learning model can process.

### 2. Decision Tree Classification

The trained Decision Tree Classifier analyzes complaint text and predicts one of three priority levels:

- 🔴 High Priority
- 🟡 Medium Priority
- 🟢 Low Priority

### 3. Heap-Based Priority Queue

COMPLAX uses Python's `heapq` module to implement a priority queue.

The queue helps organize complaints so that critical issues can be addressed before lower-priority complaints.

**Time Complexity:**

| Operation | Complexity |
|---|---|
| Insertion | O(log n) |
| Priority retrieval (peek) | O(1) |
| Removal | O(log n) |

### Processing Workflow

```text
       User Submits Complaint
                 |
                 v
       Complaint Text Processing
                 |
                 v
          TF-IDF Vectorization
                 |
                 v
       Decision Tree Classifier
                 |
                 v
          Priority Prediction
                 |
                 v
       Heap-Based Priority Queue
                 |
                 v
      Prioritized Complaint Management
```

---

## 🏗️ Project Architecture

COMPLAX follows a frontend-backend architecture.

```text
COMPLAX
   |
   |--- Frontend
   |      |
   |      |--- React.js
   |      |--- Vite
   |      |--- Lucide React
   |      |--- Axios
   |
   |--- Backend
   |      |
   |      |--- Python
   |      |--- Flask API
   |      |--- Machine Learning Logic
   |      |--- Priority Queue
   |
   |--- Machine Learning
   |      |
   |      |--- TF-IDF
   |      |--- Decision Tree
   |      |--- Scikit-learn
   |
   |--- Dataset
          |
          |--- Global Training Dataset
          |--- Organization-Specific Datasets
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Python 3.x
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/shivasurya982-web/COMPLAX.git

cd COMPLAX
```

### 2. Backend Setup

Navigate to the backend folder:

```bash
cd backend
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the development server:

```bash
python app.py
```

For production:

```bash
python run_production.py
```

**Note:** On the first run, COMPLAX automatically generates a 500-row seed dataset and trains the initial AI model.

### 3. Frontend Setup

Open another terminal and navigate to the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

---

## ☁️ Cloud Deployment – Render

COMPLAX supports deployment using Render.

### Backend – Web Service

| Configuration | Value |
|---|---|
| Root Directory | `backend` |
| Build Command | `pip install -r requirements.txt` |
| Start Command | `gunicorn wsgi:app` |

### Frontend – Static Site

| Configuration | Value |
|---|---|
| Root Directory | `frontend` |
| Build Command | `npm install && npm run build` |
| Publish Directory | `dist` |

### Environment Variable

Configure the frontend API URL:

```env
VITE_API_URL=https://your-backend-url.onrender.com/api
```

Replace the example URL with your actual backend URL.

---

## 👥 User Registration

### Organization Admin
Register using the **Organization** tab on the login page.

### Resident / User
Register using the **User** tab. The organization must be approved by the Main Admin before users can register.

---

## 🔮 Future Enhancements

- Advanced complaint analytics and reporting.
- Real-time complaint status notifications.
- Improved machine learning classification.
- Enhanced dashboard visualizations.
- Additional organization management capabilities.

---

## 🎯 Project Objective

The objective of COMPLAX is to combine Machine Learning and Data Structures to build a smarter complaint management system that reduces manual prioritization and helps organizations focus on critical issues.

**Smart Complaints. Right Priority.**

---

## 👨‍💻 Developer

**Shiva Surya J.**

Computer Science Engineering Student | Full Stack Developer | AI Enthusiast

- **GitHub:** https://github.com/shivasurya982-web
- **Project Repository:** https://github.com/shivasurya982-web/COMPLAX
- **Live Application:** https://complax-web.onrender.com/

---

<p align="center">
  <b>⭐ If you find COMPLAX interesting, consider giving the repository a star!</b>
</p>

<p align="center">
  Made with ❤️ using Machine Learning, Data Structures and Full Stack Development.
</p>
