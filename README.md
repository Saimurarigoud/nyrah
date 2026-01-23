Nyrah is a student-centric mental health awareness platform that helps identify stress levels and provides personalized support using rule-based logic and validated psychological scales, without using machine learning algorithms.
The system focuses on early stress detection, self-reflection, and non-judgmental guidance through gamified surveys and journaling.

Problem Statement:Academic pressure, poor sleep habits, and excessive screen time are major contributors to student stress. Many existing solutions are generic or inaccessible. Nyrah addresses this gap by offering a simple, structured, and engaging approach to stress awareness and management.

 Features:
1)Gamified Stress Survey

First interaction for every user

Quiz-style UI with progress indicators

Captures academic load, sleep patterns, screen time, and mood

Converts responses into stress scores using predefined rules

2) Rule-Based Stress Assessment

Stress levels categorized as Low / Medium / High

Based on threshold scoring inspired by:

Perceived Stress Scale (PSS)

WHO-5 Well-Being Index

No ML models involved

3) Smart Journaling

Daily reflection entries

Basic sentiment scoring using NLP polarity analysis

Supports emotional self-awareness

4) Personalized Recommendations

Generates 3–5 tailored suggestions

Includes mindfulness, sleep hygiene, time management, and digital detox tips

Directly mapped to stress levels

5) Dashboard & Insights

Displays current stress level

Weekly stress trends

Survey and journal history

 System Architecture: 
Frontend (Web / App)
        ↓
Gamified Survey & Journal
        ↓
Rule-Based Stress Engine
        ↓
Recommendation Module
        ↓
Dashboard & Visualization

 Tech Stack:
1)Frontend

React / Flutter

Tailwind CSS

Chart.js / D3.js

2)Backend

Node.js (Express) or Python (Flask / FastAPI)

RESTful APIs

3)Database

PostgreSQL / MongoDB

 Stress Evaluation Logic:

Each input is assigned a predefined score

Total score determines stress level:

Low → Healthy habit suggestions

Medium → Relaxation & time-management tips

High → Mindfulness guidance & support resources

 Future Scope:

ML-based adaptive stress prediction

Wearable device integration

Counselor / institutional dashboard

Multilingual support

Anonymous peer-support features

Expected Outcomes:

Improved student stress awareness

Increased engagement through gamification

Early identification of high-stress patterns

Safe and stigma-free mental health support

 License:

This project is developed for academic and research purposes.
repo structure
