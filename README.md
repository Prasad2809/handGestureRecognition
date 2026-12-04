# Hand Gesture Recognition

A Computer Vision and Machine Learning project focused on recognizing hand gestures through an application with a separate frontend and backend.

## Project Overview

Hand Gesture Recognition explores how machine learning can be used to interpret hand gestures and support more intuitive human-computer interaction.

The project is structured with a frontend for user interaction and a Python-based backend for processing and application logic. It provides an opportunity to explore the integration of machine learning technologies with web application development.

## Technology Stack

**Backend**
- Python
- FastAPI
- PyTorch
- Scikit-learn
- NumPy
- Pydantic
- Uvicorn

**Supporting Technologies**
- NLTK
- MQTT (Paho)
- Python Dotenv
- Docker

## Project Structure

```text
handGestureRecognition/
│
├── backend/
│   └── requirements.txt
│
├── frontend/
│
├── .env.example
├── .gitignore
├── Dockerfile
├── build_bundle.js
├── render.yaml
└── start.sh
```

## Key Learning Areas

- Computer Vision and gesture recognition concepts
- Machine Learning and model integration
- Python backend development using FastAPI
- Frontend and backend integration
- Application configuration and deployment concepts

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Prasad2809/handGestureRecognition.git
cd handGestureRecognition
```

### 2. Set up the Python environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**Linux / macOS**
```bash
source venv/bin/activate
```

### 3. Install backend dependencies

```bash
cd backend
pip install -r requirements.txt
```

### 4. Configure environment variables

Refer to `.env.example` and configure the environment variables required by the application.

### 5. Run the application

Follow the backend and frontend startup instructions defined in their respective project configuration files.

## Learning Outcomes

This project provides practical exposure to machine learning integration, Python API development, application architecture and the relationship between frontend interfaces and backend processing.

## Repository

[GitHub – Hand Gesture Recognition](https://github.com/Prasad2809/handGestureRecognition)

---

**Project Category:** Computer Vision | Machine Learning | Full-Stack Application
