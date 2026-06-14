# PawPal AI – Intelligent Dog Care Assistant

## Overview

PawPal AI is an AI-powered dog care platform developed using Flask, Google Gemini AI, and MongoDB. The application assists dog owners with health guidance, nutrition recommendations, training support, vaccination tracking, and general pet care through an intelligent conversational interface.

The platform combines modern web technologies with generative AI to provide a centralized solution for dog owners seeking reliable and personalized pet care information.

---

## Project Objectives

The primary objective of PawPal AI is to provide an accessible and intelligent digital assistant capable of supporting dog owners in making informed decisions regarding their pets' health and well-being.

The platform addresses common challenges such as:

* Understanding dog health conditions
* Managing nutrition and feeding schedules
* Tracking vaccination records
* Receiving training guidance
* Accessing reliable pet-care information

---

## Key Features

### AI-Powered Dog Care Assistant

The chatbot leverages Google Gemini AI to answer questions related to:

* Dog health
* Nutrition
* Vaccination
* Training
* Exercise routines
* Grooming
* Puppy development
* General pet care

### User Authentication

* User Registration
* Secure Login
* JWT-Based Authentication
* Protected Routes
* Session Management

### Dog Profile Management

Users can manage dog-specific information including:

* Name
* Breed
* Age
* Weight
* Gender

### Vaccination Tracking

* Vaccination Schedule Management
* Upcoming Vaccination Monitoring
* Reminder System
* Health Record Tracking

### Veterinary Dashboard

The application provides a professional dashboard interface featuring:

* Interactive AI Chat
* Dog Profile Overview
* Vaccination Information
* Health Summary
* Quick Access Features

### Responsive Design

The interface is optimized for:

* Desktop Devices
* Laptops
* Tablets
* Mobile Devices

---

## System Architecture

```text
                    +------------------+
                    |      User        |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    |    Frontend      |
                    | HTML/CSS/JS      |
                    +--------+---------+
                             |
                             v
                    +------------------+
                    |   Flask Backend  |
                    +--------+---------+
                             |
              +--------------+--------------+
              |                             |
              v                             v
     +------------------+        +------------------+
     |   Gemini AI      |        |    MongoDB       |
     | AI Processing    |        | Data Storage     |
     +------------------+        +------------------+
```

---

## Technology Stack

### Frontend

* HTML5
* CSS3
* JavaScript
* Jinja2 Templates

### Backend

* Flask
* Flask-CORS

### Database

* MongoDB

### Artificial Intelligence

* Google Gemini AI

### Authentication

* JSON Web Token (JWT)

### Environment Configuration

* Python Dotenv

---

## Project Structure

```text
PawPal-AI/
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   ├── index.html
│   ├── login.html
│   ├── register.html
│   └── chatbot.html
│
├── app.py
├── requirements.txt
├── .env.example
├── README.md
└── .gitignore
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/PawPal-AI.git
cd PawPal-AI
```

### Create a Virtual Environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

Linux/macOS:

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
GEMINI_API_KEY=your_gemini_api_key
MONGO_URI=mongodb://localhost:27017/pawpal
JWT_SECRET=your_secret_key
```

### Run the Application

```bash
python app.py
```

Access the application at:

```text
http://127.0.0.1:5000
```

---

## Screenshots

### Home Page

Insert project screenshot here.

### Login Page

Insert project screenshot here.

### Dashboard

Insert project screenshot here.

---

## Security Features

* JWT Authentication
* Secure Environment Variables
* Protected Application Routes
* API Key Isolation
* Session Management

---

## Future Enhancements

* Voice-Based Interaction
* Multi-Language Support
* Dog Disease Prediction
* AI-Based Health Assessment
* Personalized Nutrition Planning
* Veterinary Appointment Scheduling
* Mobile Application Development
* Image-Based Health Analysis

---

## Learning Outcomes

This project demonstrates practical experience in:

* Full-Stack Web Development
* Flask Application Development
* MongoDB Integration
* RESTful Architecture
* Authentication and Authorization
* Generative AI Integration
* Responsive UI Development
* Software Design Principles

---

## Author

Sayan Nayek

Bachelor of Technology (Computer Science and Engineering)

Areas of Interest:

* Artificial Intelligence
* Machine Learning
* Full-Stack Development
* Data Science
* Cloud Technologies

---

## License

This project is released under the MIT License.
