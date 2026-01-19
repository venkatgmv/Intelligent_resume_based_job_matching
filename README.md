🤖 Intelligent Resume-Based Job Suggestion & Skill-Gap Analysis System

Welcome to an AI-powered career intelligence platform that analyzes resumes, fetches live job openings, evaluates skill relevance, identifies skill gaps, and recommends learning paths using modern cloud and NLP techniques.

🌟 Why This Project?

Most job portals rely on simple keyword matching and fail to understand the real context of a candidate’s skills. This project solves that problem by using a multi-stage intelligent pipeline that understands resumes, compares them with real-time job market data, and provides actionable insights to improve employability.

✨ What Can This System Do?

✔ Upload and analyze resumes
✔ Store resumes securely on AWS S3
✔ Extract and enrich candidate skills
✔ Fetch live job openings using Adzuna API
✔ Match resumes with relevant jobs
✔ Calculate job match scores
✔ Identify missing skills (skill gap)
✔ Recommend courses for upskilling
✔ Display everything in a modern, premium Streamlit dashboard

**PROJECT FLOW**

User uploads resume
        ↓
Resume stored in AWS S3
        ↓
Resume text extracted & cleaned
        ↓
Skills identified and enriched
        ↓
Live jobs fetched from Adzuna API
        ↓
Resume skills matched with job requirements
        ↓
Match score + skill gap calculated
        ↓
Course recommendations generated
        ↓
Results shown in Streamlit dashboard

🧩 Project Architecture (Stage-Wise)
🔹 Stage 1 – Resume Upload

The user uploads a resume through the Streamlit interface. The resume is validated and securely stored in an AWS S3 bucket along with metadata such as user ID and timestamp.

🔹 Stage 2 – Resume Parsing

The uploaded resume is processed to extract raw text from PDF or DOCX files and clean it for further analysis.

🔹 Stage 3 – Skill Enrichment

Important technical and professional skills are identified from the resume content and normalized to match industry-standard skill names.

🔹 Stage 4 – Job Matching

Live job listings are fetched dynamically from the Adzuna Job Search API. Resume skills are compared with job descriptions to calculate relevance scores and determine matched and missing skills.

🔹 Stage 5 – Visualization & Learning

The final results are displayed in a premium Streamlit dashboard showing job

Final_project/
│
├── app.py                  → Main Streamlit application
├── stage2_runner.py        → Resume text extraction logic
├── stage3_runner.py        → Skill enrichment logic
├── stage4_runner.py        → Job matching & scoring logic
│
├── extract_text.py         → PDF/DOCX text extraction
├── semantic_match.py       → Skill matching logic
├── scoring.py              → Match score calculation
├── explain_match.py        → Explainable match reasoning
│
├── fetch_jobs.py           → Live job fetch using Adzuna API
├── course_recommender.py  → Course recommendations
│
├── requirements.txt       → Project dependencies
├── README.md              → Project documentation
└── .venv/                 → Virtual environment

🛠️ Technologies Used

Frontend & UI

Streamlit

Custom CSS (Glassmorphism UI)

Backend & Cloud

Python

AWS S3

AWS IAM

AI / NLP Concepts

Resume text processing

Skill extraction

Semantic similarity

Explainable matching

External APIs

Adzuna Job Search API (live job data)

Setup Instructions
1️⃣ Create Virtual Environment
python -m venv .venv
.\.venv\Scripts\activate

2️⃣ Install Dependencies
python -m pip install -r requirements.txt

3️⃣ Configure AWS Credentials
aws configure

4️⃣ Add Adzuna API Keys

Update in app.py:

ADZUNA_APP_ID = "your_app_id"
ADZUNA_APP_KEY = "your_app_key"

▶️ Run the Application
python -m streamlit run app.py


The application will open automatically in your browser.
