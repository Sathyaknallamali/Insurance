## MediSecure_AI - Smart Insurance Assistant
**MediSecure AI – Smart Healthcare Insurance Assistant**

MediSecure AI is a full-stack healthcare insurance assistant built using Django, MongoDB Atlas, and Hugging Face AI models.
This project provides searchable patient insurance data, an AI chatbot for answering insurance questions, and auto-generated PDF reports.

**Features**

1. Patient Search (MongoDB Atlas)

Search patient by name

View complete medical + insurance record

Clean table UI

Fully connected to cloud MongoDB Atlas

2. AI Insurance Chatbot (FLAN-T5 Model)

Answers insurance-related questions

Extracts name & field from your question

Looks up MongoDB for that patient

Responds with exact value

Falls back to AI answer if no match found

**Example:**

Q: What is the age of Leslie Terry?
A: Leslie Terry is 62 years old.


3. PDF Insurance Report Generator

Creates a colorful insurance PDF

Includes:

Patient details

Insurance provider

Billing amount

Insights section

Styled using ReportLab

4. CSV Upload → MongoDB

Upload a CSV file

Converts rows to JSON

Inserts patient documents into MongoDB Atlas

5. Modern Responsive UI

Navigation bar

Card-based layout

ChatGPT-style chatbot UI

Clean table for search results


**Tech Stack**
Layer	Technology
Backend	Django 5 / Python 3.12
Database	MongoDB Atlas
AI Model	google/flan-t5-base (HuggingFace Inference API)
PDF Engine	ReportLab
Frontend	HTML5, CSS3
Deployment	GitHub Codespaces (development)


**Project Structure**

insurance_app/
│── core/
│   ├── views.py
│   ├── urls.py
│   ├── agents.py
│   ├── mongo.py
│   ├── forms.py
│   ├── utils/
│   │    └── pdf_utils.py
│   └── templates/core/
│        ├── base.html
│        ├── home.html
│        ├── search.html
│        ├── chatbot.html
│── static/core/css/base.css
│── insurance_project/
│── manage.py

Installation Instructions

**Create Virtual Environment**
python3 -m venv .venv
source .venv/bin/activate      # Mac/Linux
.venv\Scripts\activate         # Windows

**Install All Requirements**
pip install -r requirements.txt

**Collect Static Files**
python manage.py collectstatic

**Run Development Server**
python manage.py runserver
