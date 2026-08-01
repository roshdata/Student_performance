# Student Exam Performance Predictor

An End-to-End Machine Learning Web Application designed to predict a student's mathematics score based on a variety of demographic and academic factors.

## Overview
This project leverages Machine Learning (specifically standard regressors and ensemble techniques like Random Forest and Gradient Boosting) to analyze student data and provide an accurate estimation of their performance in exams.

The web interface is built with **Flask**, allowing users to input parameters on an interactive webpage and receive real-time predictions powered by a pre-trained scikit-learn model pipeline.

## Features
- **Interactive Web UI:** Simple, clean HTML/CSS form for inputting student metrics.
- **Robust ML Pipeline:** Includes full data ingestion, standard transformation scaling, and model evaluation modules.
- **Deployment Ready:** Modular structure allowing easy integration with AWS Elastic Beanstalk or Docker containers.

## Tech Stack
- **Backend:** Python 3.9+, Flask
- **Machine Learning:** Scikit-Learn, Pandas, NumPy
- **Frontend:** HTML, CSS

## Project Structure
- `src/` : Core machine learning code
  - `components/` : Modular Python scripts for Data Ingestion, Transformation, and Model Training.
  - `pipeline/` : Prediction pipelines interfacing between the web app and the `.pkl` models.
- `app.py` : Flask application and REST API endpoints.
- `notebook/` : Jupyter notebooks used for initial Exploratory Data Analysis (EDA) and model experimentation.
- `templates/` : Front-end templates served by Flask.

## Getting Started

### 1. Create a Virtual Environment
```bash
python -m venv venv
source venv/Scripts/activate  # (On Windows git bash)
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the Application locally
```bash
python app.py
```
After executing the above command, navigate to `http://127.0.0.1:5000` or `http://127.0.0.1:5000/predictdata` in your browser to test the prediction form!

## Author
**Roshini**