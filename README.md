# 💰 Smart Expense Tracker
### Personal Finance & Inventory Management System

A web-based expense tracking application built using **Python and Flask** to manage expenses, scan receipts using OCR, organize inventory, and review spending information.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask" alt="Flask">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">
  <img src="https://img.shields.io/badge/OCR-Tesseract-16A085?style=for-the-badge" alt="Tesseract OCR">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap">
</p>

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 User Authentication | User registration and login |
| 📊 Dashboard | Overview of expense and purchase information |
| 🧾 Receipt Scanning | Extract receipt text using OCR |
| 💸 Expense Management | Organize and track expense information |
| 📦 Inventory Management | Manage inventory items and quantities |
| 📈 Spending Insights | Review spending-related summaries |

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript, Bootstrap (if used) |
| Backend | Python, Flask |
| Image Processing | OpenCV, Pillow |
| OCR | Pytesseract, Tesseract OCR |
| Data Storage | JSON files |

## 🏗️ Application Workflow

```mermaid
flowchart TD
    A[User Login] --> B[Dashboard]
    B --> C[Expense Management]
    B --> D[Receipt Scanning]
    B --> E[Inventory Management]
    D --> F[OCR Text Extraction]
    F --> C
    C --> G[Spending Insights]
    E --> G
```

## 📁 Project Structure

```text
smart-expense-tracker/
├── static/
│   ├── style.css
│   ├── main.js
│   ├── insights.js
│   ├── inventory.js
│   └── receipts.js
├── templates/
│   ├── dashboard.html
│   ├── index.html
│   ├── insights.html
│   ├── inventory.html
│   ├── login.html
│   ├── receipts.html
│   └── signup.html
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 Installation and Setup

### Prerequisites

- Python 3.10+
- Git
- Tesseract OCR engine
- Web browser

### 1. Clone the Repository

```bash
git clone https://github.com/VaishnaviSuresh57/smart-expense-tracker.git
cd smart-expense-tracker
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Application

Configure the required environment variables and local application data before starting the application.

Do not commit secrets, environment files or personal receipt data to GitHub.

### 5. Install Tesseract OCR

Install the Tesseract OCR engine separately to enable receipt text extraction. The `pytesseract` Python package alone does not install the OCR engine.

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000
```

## 🖥️ Application Screenshots

### 🏠 Dashboard

![Expense Tracker Dashboard](dashboard.png)

### 🧾 Receipt Scanning

![Receipt Scanning](receipt_scanning.png)

### 📦 Inventory Management

![Inventory Management](inventory_management.png)

### 📈 Spending Insights

![Spending Insights](insights.png)

## 🔒 Security and Privacy

- Keep secret keys and `.env` files out of version control.
- Do not upload personal receipt images or private user records.
- Use environment variables for sensitive configuration.
- Keep local application data separate from public source code.

## 📌 Project Status

Currently under development. Features and setup instructions may change as testing and improvements continue.

## 👩‍💻 Developed By

**Vaishnavi S**

[![GitHub](https://img.shields.io/badge/GitHub-VaishnaviSuresh57-181717?style=for-the-badge&logo=github)](https://github.com/VaishnaviSuresh57)

---

<p align="center">
  <b>Track expenses. Manage inventory. Understand spending. 💚</b>
</p>
