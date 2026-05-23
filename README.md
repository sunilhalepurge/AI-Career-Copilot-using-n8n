# 🚀 AI Career Copilot using n8n Automation

> An AI-powered recruitment intelligence platform that automates resume analysis, ATS compatibility scoring, intelligent job matching, skill gap identification, and professional career recommendation reporting.

![n8n](https://img.shields.io/badge/Built%20With-n8n-orange)
![AI](https://img.shields.io/badge/AI-Claude%20%7C%20Gemini-blue)
![Automation](https://img.shields.io/badge/Automation-Workflow-green)
![JavaScript](https://img.shields.io/badge/Language-JavaScript-yellow)
![Status](https://img.shields.io/badge/Project-Completed-success)

---

## 📌 Project Overview

Modern recruitment systems increasingly rely on **Applicant Tracking Systems (ATS), AI-based filtering, and automated candidate shortlisting**. Fresh graduates and early-career professionals often struggle to understand ATS behavior, identify relevant job opportunities, and recognize missing enterprise-level skills.

**AI Career Copilot** solves this challenge through intelligent automation.

The system automatically:

✅ Parses candidate resumes  
✅ Extracts technical skills and metadata  
✅ Fetches live AI/ML job opportunities  
✅ Performs ATS compatibility analysis using AI  
✅ Categorizes jobs into Strong / Moderate / Low Match  
✅ Identifies technical skill gaps  
✅ Generates structured professional recommendation reports  
✅ Sends personalized career intelligence reports via email automatically  

---

## 🎯 Problem Statement

Traditional job searching is inefficient, repetitive, and lacks intelligent personalization.

Candidates often face:

- Manual searching across multiple job portals
- No visibility into ATS compatibility
- Generic keyword-based recommendations
- Difficulty identifying missing skills
- No structured AI-powered career intelligence support

This project transforms conventional job discovery into an **intelligent AI recruitment assistant**.

---

## ✨ Key Features

### 📄 Automated Resume Analysis
Extracts candidate profile data, technical skills, and role preferences from uploaded resumes.

### 🤖 AI-Powered ATS Compatibility Scoring
Compares candidate skills with real job requirements and estimates ATS shortlist probability.

### 🎯 Intelligent Job Matching
Identifies highly relevant AI/ML/GenAI/Data Science opportunities based on profile alignment.

### 📉 Skill Gap Identification
Detects missing enterprise-level technologies and recommends targeted upskilling.

### 📧 Automated Professional Report Delivery
Generates recruiter-style recommendation reports and sends them automatically via Gmail.

### 🌐 Real-Time Job Discovery
Fetches live job listings dynamically using web automation and HTTP requests.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|----------|---------|
| **n8n** | Workflow automation orchestration |
| **Claude AI / Gemini AI** | ATS reasoning, job intelligence, recommendation generation |
| **JavaScript** | Data transformation, workflow logic, processing |
| **HTTP Requests** | Live job data fetching |
| **Web Scraping** | Job metadata extraction |
| **Google Sheets API** | Candidate metadata management |
| **Gmail API** | Automated report delivery |
| **PDF Extraction** | Resume parsing |

---

## 🏗️ System Architecture

The platform follows a modular automation architecture:

```text
Candidate Resume Input
        ↓
Resume Parsing & Skill Extraction
        ↓
Candidate Profile Structuring
        ↓
Dynamic Job Search Generation
        ↓
Live Job Fetching (HTTP / Web Scraping)
        ↓
Job Metadata Processing
        ↓
AI ATS Compatibility Analysis
        ↓
Job Categorization
(Strong / Moderate / Low Match)
        ↓
Skill Gap Analysis
        ↓
Professional Recommendation Report
        ↓
Automated Gmail Delivery