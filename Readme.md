# 🚀 Automation Testing Utility for Dynamic GUI Interfaces

A modular automation testing platform built using **Playwright (Python)** and **Django** to validate dynamic web application workflows such as authentication, form validation, and navigation flows.

This project improves regression testing efficiency, reliability, and maintainability for modern dynamic web interfaces.

---

## 📌 Overview

Modern web applications rely heavily on asynchronous UI rendering and dynamic content updates. Traditional testing approaches often struggle with reliability and scalability in such environments.

This project provides a structured and reusable automation framework that:

* Validates authentication workflows
* Tests dynamic form submissions
* Verifies navigation flows
* Handles asynchronous UI behavior
* Improves regression test coverage

The framework was tested on the **Spotify Web Application** to validate real-world dynamic UI scenarios.

---

## 🏗 Architecture

User Trigger → Django Backend → Playwright Execution Engine → Browser Automation → Test Results

### Core Components

* **Django Backend** – Orchestrates test execution
* **Playwright Engine (Python)** – Handles browser automation
* **Modular Test Suite** – Reusable and scalable test cases
* **Dynamic Wait Handling** – Manages asynchronous UI elements
* **Structured Reporting** – Provides pass/fail execution feedback

---

## 🛠 Tech Stack

* Python
* Playwright
* Django
* JavaScript
* HTML / CSS
* SQLite (Development)

---

## ✨ Key Features

* 🔐 Automated user authentication testing
* 📝 Dynamic form validation testing
* 🔄 Navigation flow validation
* ⚡ Robust handling of asynchronous UI
* ♻ Reusable modular test components
* 📊 Structured execution workflow

---

## 📂 Project Structure

automation-testing-utility/
│
├── tests/                # Playwright test scripts
├── core/                 # Test execution logic
├── templates/            # Frontend templates
├── static/               # CSS / JS assets
├── views.py              # Test execution endpoints
├── settings.py
└── manage.py

---

## ▶️ Getting Started

### 1️⃣ Clone the Repository


cd automation-testing-utility

git clone https://github.com/BalakrishnaGoud14/Automation-Testing-Utility-for-Dynamic-GUI-Interfaces.git


### 2️⃣ Create a Virtual Environment

python -m venv venv

Activate environment:

Mac/Linux:
source venv/bin/activate

Windows:
venv\Scripts\activate

### 3️⃣ Install Dependencies

pip install -r requirements.txt
playwright install

### 4️⃣ Run the Django Server

python manage.py runserver

### 5️⃣ Execute Automated Tests

pytest

---

## 🧪 Example Test Scenarios

* Login validation with valid credentials
* Login validation with invalid credentials
* Navigation between core application pages
* Form submission validation
* Handling dynamic content rendering

---

## 📈 Impact

* Improved regression testing reliability
* Reduced manual UI validation effort
* Increased coverage for dynamic workflows
* Enabled scalable and maintainable automation architecture

---

## 🔮 Future Enhancements

* Screenshot-based UI validation
* Visual regression comparison
* Parallel test execution
* REST API for remote test triggering
* Docker containerization
* CI/CD integration using GitHub Actions
* Advanced reporting dashboard

---

## 💼 Resume Summary

Built a modular web automation framework using Playwright (Python) to validate dynamic UI workflows including authentication, navigation, and form validation. Integrated with a Django backend for structured test orchestration and reporting, improving regression testing efficiency and reliability.

---

## 👤 Author

**Balakrishna Goud**
Master’s in Computer Science | Software Developer
Java | Python | Spring Boot | Microservices | Automation
