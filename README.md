# 🚀 Resume Analyzer — GenAI Workflow

> An intelligent resume analysis pipeline powered by **Google Gemini**, **N8N**, and **Gmail** — automatically extracts, categorizes, summarizes, and delivers resume insights straight to your inbox.

[![Portfolio](https://img.shields.io/badge/Portfolio-Mit%20Umaretiya-c8a96e?style=for-the-badge&logo=rocket&logoColor=white)](https://mit-gitprofile.github.io)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Model-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![N8N](https://img.shields.io/badge/N8N-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Gmail](https://img.shields.io/badge/Gmail-Output%20Delivery-D14836?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/)

---

## 📸 Workflow Overview

![Resume Analyzer GenAI Workflow](https://raw.githubusercontent.com/Mit-Gitprofile/Gen-Ai-WorkFlow/6b0e53ff994ecb14c092c5c058d4b8c639134d44/Resume%20Analyzer.png)

> The complete N8N automation pipeline — from form submission and PDF extraction to parallel AI analysis, merging, summarization, and Gmail delivery.

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Workflow Architecture](#-workflow-architecture)
- [Node Breakdown](#-node-breakdown)
- [Tech Stack](#-tech-stack)
- [How It Works](#-how-it-works)
- [Setup & Installation](#-setup--installation)
- [Environment Variables](#-environment-variables)
- [Output Example](#-output-example)
- [Author](#-author)

---

## 🧠 About the Project

The **Resume Analyzer GenAI Workflow** is a fully automated pipeline built in **N8N** that:

- Accepts a resume via a **form submission**
- Extracts raw text from the uploaded **PDF**
- Uses **Google Gemini** to analyze the resume in **two parallel tracks** — Professional Information and Personal Information
- **Merges** both analysis results
- Generates a final **AI-powered summary** of the candidate
- Sends the complete report via **Gmail**

This project demonstrates real-world **Generative AI automation**, combining LLM intelligence with workflow orchestration — no manual effort required after setup.

---

## 🔁 Workflow Architecture

```
On Form Submission
       │
       ▼
Extract from File (PDF)
       │
       ├──────────────────────────────────┐
       ▼                                  ▼
Professional Information           Personal Information
  (Gemini AI Node)                   (Gemini AI Node)
       │                                  │
       └──────────────┬───────────────────┘
                      ▼
                   Merge
                 (Combine)
                      │
                      ▼
            Summarization of Data
              (Gemini AI Node)
                      │
                      ▼
             Send a Message
               (Gmail Node)
```

---

## 🔩 Node Breakdown

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | **On Form Submission** | Trigger | Starts the workflow when a resume form is submitted |
| 2 | **Extract from File** | File Processing | Extracts raw text content from the uploaded PDF resume |
| 3 | **Google Gemini Chat Model** | AI Model | Shared LLM powering the two parallel extraction nodes |
| 4 | **Professional Information** | AI Agent | Extracts skills, experience, education, certifications, and projects |
| 5 | **Personal Information** | AI Agent | Extracts name, contact details, location, and social links |
| 6 | **Merge (Combine)** | Data Processing | Combines outputs from both AI nodes into a single data object |
| 7 | **Summarization of Data** | AI Agent | Generates a final comprehensive candidate summary using Gemini |
| 8 | **Google Gemini Chat Model1** | AI Model | Powers the summarization node independently |
| 9 | **Send a Message** | Gmail | Delivers the final analysis report to the recruiter's inbox |

---

## 🛠 Tech Stack

| Technology | Role |
|-----------|------|
| **N8N** | Workflow automation & orchestration |
| **Google Gemini (Flash/Pro)** | Large Language Model for AI analysis |
| **Gmail API** | Email delivery of the final report |
| **PDF Extraction** | Parses resume content from uploaded files |
| **N8N Form Trigger** | Collects resume uploads via a web form |

---

## ⚙️ How It Works

### Step 1 — Form Submission
A candidate submits their resume through an N8N-generated web form. The form accepts PDF uploads and triggers the workflow automatically.

### Step 2 — PDF Extraction
The **Extract from File** node reads the uploaded PDF and converts it into plain text for downstream AI processing.

### Step 3 — Parallel AI Analysis
Two AI agent nodes run **simultaneously** using Google Gemini:
- **Professional Information Node** — Prompts Gemini to extract: job titles, work experience, skills, tools, education, certifications, and notable projects.
- **Personal Information Node** — Prompts Gemini to extract: full name, email, phone number, LinkedIn, GitHub, and location.

### Step 4 — Merge
Both AI outputs are combined into a single unified data object using the **Merge (Combine)** node.

### Step 5 — Final Summarization
The merged data is passed to a third Gemini instance that generates a clean, recruiter-friendly **candidate summary report**.

### Step 6 — Gmail Delivery
The final report is formatted and sent directly to the recruiter's inbox via the **Gmail Send Message** node.

---

## 🚀 Setup & Installation

### Prerequisites
- [N8N](https://n8n.io/) instance (self-hosted or cloud)
- Google Cloud project with **Gemini API** enabled
- Gmail account with **OAuth2** credentials configured in N8N

### Steps

1. **Clone or import the workflow**
   ```bash
   # Import the .json workflow file into your N8N instance
   # Go to N8N → Workflows → Import from File
   ```

2. **Configure Google Gemini credentials**
   - Go to N8N → Credentials → New
   - Select **Google Gemini(PaLM) Api**
   - Paste your Gemini API key

3. **Configure Gmail credentials**
   - Go to N8N → Credentials → New
   - Select **Gmail OAuth2**
   - Complete the OAuth2 flow with your Google account

4. **Set the recipient email**
   - Open the **Send a Message** node
   - Update the `To` field with the recruiter's email address

5. **Activate the workflow**
   - Toggle the workflow to **Active**
   - Share the form URL with candidates

---

## 🔐 Environment Variables

| Variable | Description |
|----------|-------------|
| `GEMINI_API_KEY` | Your Google Gemini API key from Google AI Studio |
| `GMAIL_CLIENT_ID` | OAuth2 Client ID from Google Cloud Console |
| `GMAIL_CLIENT_SECRET` | OAuth2 Client Secret from Google Cloud Console |
| `RECIPIENT_EMAIL` | Email address to receive resume analysis reports |

---

## 📧 Output Example

The Gmail output looks like this:

```
Subject: Resume Analysis Report — [Candidate Name]

👤 PERSONAL INFORMATION
━━━━━━━━━━━━━━━━━━━━━━
Name:     John Doe
Email:    john@example.com
Phone:    +91 9876543210
LinkedIn: linkedin.com/in/johndoe
GitHub:   github.com/johndoe
Location: Gujarat, India

💼 PROFESSIONAL INFORMATION
━━━━━━━━━━━━━━━━━━━━━━━━━━
Experience:   2 Years
Skills:       Python, TensorFlow, NLP, Power BI, SQL
Education:    B.Tech in Computer Science
Certifications: Google ML Crash Course, IBM Data Science

📝 CANDIDATE SUMMARY
━━━━━━━━━━━━━━━━━━━
John is a skilled ML Engineer with hands-on experience in
deep learning, NLP, and data visualization. Strong candidate
for AI/ML roles. Recommended for technical interview.
```

---

## 👨‍💻 Author

**Mit Umaretiya**
*AI/ML Engineer & Data Scientist*

[![Portfolio](https://img.shields.io/badge/🌐%20Portfolio-Visit%20Now-c8a96e?style=for-the-badge)](https://mit-gitprofile.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mit-umaretiya-562048348/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mit-Gitprofile)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mitumaretiya29@gmail.com)

---

> *"Automating intelligence, one workflow at a time."*

⭐ **Star this repo** if you found it useful!
