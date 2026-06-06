# 🛡️ CareerShield AI

**AI-Powered Career Protection Platform** — Detect fake jobs, optimize resumes, and prepare for interviews.

> Built for hackathon presentation | [Live Demo](https://project-careershield.vercel.app)

---

## 📋 Problem Statement

Every year, millions of job seekers fall victim to recruitment fraud — fake job postings, fee scams, identity theft, and phishing attacks. Fresh graduates and first-time job seekers are the most vulnerable because they lack experience to identify red flags.

**CareerShield AI** solves this by providing an all-in-one career safety platform that:
- Detects scam job postings using AI pattern analysis
- Optimizes resumes for ATS (Applicant Tracking Systems)
- Matches candidates with verified job opportunities
- Provides structured learning roadmaps for skill development
- Conducts AI-powered mock interviews with scoring
- Crowdsources scam reports from the community

---

## 🚀 Features

### 1. 🛡️ Scam Detection Engine
- Analyzes job postings for **12+ red flag patterns**
- Checks domain legitimacy, payment requests, communication channels
- Generates a **Trust Score (0-100)** with detailed breakdown
- Flags suspicious patterns: fee requests, Telegram-only hiring, inflated salaries
- Provides pass/fail on each check factor

### 2. 📄 ATS Resume Analyzer
- Upload PDF or paste resume text
- Extracts skills categorized by: Programming, Frontend, Backend, Database, DevOps, Tools
- Calculates **ATS compatibility score** based on:
  - Keyword density and relevance
  - Section structure (Summary, Education, Experience, Projects, Certifications)
  - Formatting quality
- Identifies **missing skills** and recommends additions
- Suggests the **best-fit job role** based on detected skills
- Provides actionable **improvement suggestions**

### 3. 💼 Job Recommendations
- Matches jobs based on skills extracted from resume analysis
- Shows **match percentage** for each opportunity
- Filters by job type (Full-time, Internship) and search query
- Highlights which required skills the candidate already has
- Manual skill editing for custom matching

### 4. 📚 Learning Roadmaps
- Structured career path curricula (Full Stack, Data Science, DevOps, etc.)
- Stage-based progression: Beginner → Intermediate → Advanced
- Each topic includes name, description, and estimated duration
- **Interactive checkboxes** to track module completion
- Progress percentage calculated per roadmap

### 5. 🎤 Interview Prep AI
- **Question Banks** organized by technology (React, Java, Spring Boot, Python, etc.)
- Each question includes difficulty level, type, keywords, and model answer
- **AI Mock Interview Simulator**:
  - Select tech stack and difficulty
  - 3 questions per session (including behavioral)
  - Written response grading with keyword matching
  - Score breakdown: Strengths, Weaknesses, Feedback
  - Model answer reference after each question
- **Readiness Score** — rolling average across all mock sessions
- Results tracked in dashboard

### 6. 🚨 Community Scam Board
- **Crowdsourced scam database** — users report fake companies
- Report includes: company name, website, role, scam type, description
- Scam categories: Registration Fee, Identity Theft, Fake Check, Bait-and-Switch, Unpaid Trial
- Community **upvoting** system to validate reports
- **Trust Score** calculated per company based on reports and upvotes
- Search and filter by company name or scam type
- Evidence upload support

### 7. 📊 Dashboard
- **Real-time KPI cards**: Total Scans, Reports Filed, ATS Score, Interview Readiness
- **Weekly Activity Chart** — bar chart tracking scans per day (Mon–Sun)
- **Learning Progress** — circular gauge with per-topic progress bars
- **Activity Feed** — scrollable log of all user actions
- **Quick Actions** — one-click navigation to key features
- All data persisted to **localStorage** — survives page reloads

---

## 🏗️ Project Architecture

```
CareerShield AI
├── Frontend (React + Vite)
│   ├── 9 Pages (Home, Scam Detector, Resume, Jobs, Roadmaps, Interview, Community, Dashboard, About)
│   ├── 7 UI Components (Card, Button, Badge, Modal, FileUpload, ProgressCircle, LoadingSpinner)
│   ├── 2 Layout Components (Navbar, Footer)
│   ├── 4 AI Utility Modules (scamAnalyzer, resumeAnalyzer, jobMatcher, interviewEngine)
│   ├── 4 Data Files (communityData, interviewData, jobsData, roadmapsData)
│   └── State Management (React Context + localStorage)
│
├── Backend (Spring Boot — scaffolded, future integration)
│   ├── REST API Controllers (Auth, Jobs, Resume, ScamDetector)
│   └── Models (User, ScamReport, ResumeAnalysis)
│
└── Deployment
    ├── GitHub (Version Control)
    └── Vercel (Frontend Hosting)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 19, Vite 8, Tailwind CSS 4, React Router 7 |
| **State** | React Context API, localStorage |
| **Backend** | Spring Boot 3, Java 17 (scaffolded for future integration) |
| **Deployment** | Vercel (Frontend), GitHub |
| **Design** | Custom CSS Design System, Dark Theme |

> **Note:** The current version runs entirely client-side. All AI analysis (scam detection, resume scoring, interview grading) is performed in the browser using JavaScript utility modules. The Spring Boot backend is scaffolded and ready for future database and authentication integration.

---

## 📂 Project Structure

```
src/
├── components/
│   ├── layout/
│   │   ├── Navbar.jsx          # 70px glassmorphism navbar
│   │   └── Footer.jsx          # Dark footer with link columns
│   └── ui/
│       ├── Badge.jsx           # Status pill labels
│       ├── Button.jsx          # Primary/outline/ghost buttons
│       ├── Card.jsx            # #111827 dark cards, 16px radius
│       ├── FileUpload.jsx      # Drag-and-drop file upload
│       ├── LoadingSpinner.jsx  # Loading indicator
│       ├── Modal.jsx           # Dark overlay modal
│       └── ProgressCircle.jsx  # SVG circular progress gauge
├── context/
│   ├── AppContext.jsx          # Global state + localStorage persistence
│   └── ThemeContext.jsx        # Dark mode (always-on)
├── data/
│   ├── communityData.js        # Sample scam reports
│   ├── interviewData.js        # Question banks by technology
│   ├── jobsData.js             # Job listings database
│   └── roadmapsData.js         # Learning path curricula
├── pages/
│   ├── HomePage.jsx            # Hero + 3 feature cards
│   ├── ScamDetectorPage.jsx    # Job audit form + results
│   ├── ResumeAnalyzerPage.jsx  # Upload + ATS analysis
│   ├── JobRecommendationsPage.jsx # Skill-matched jobs grid
│   ├── LearningRoadmapsPage.jsx   # Career path timelines
│   ├── InterviewPrepPage.jsx   # Mock interview simulator
│   ├── CommunityReportsPage.jsx # Crowdsourced scam board
│   ├── DashboardPage.jsx       # Analytics + activity feed
│   └── AboutPage.jsx           # Mission + tech stack + timeline
├── utils/
│   ├── scamAnalyzer.js         # Red flag detection algorithm
│   ├── resumeAnalyzer.js       # ATS scoring engine
│   ├── jobMatcher.js           # Skill-to-job matching
│   └── interviewEngine.js      # Answer evaluation + grading
├── App.jsx                     # Router configuration
├── main.jsx                    # Entry point
└── index.css                   # Design system + dark theme
```

---

## 🎯 Application Flow

```
User Opens App
    │
    ├── Step 1: Scam Detection
    │   └── Paste job description → Get Trust Score → Safe / Suspicious / Scam
    │
    ├── Step 2: Resume Analysis
    │   └── Upload resume → ATS Score → Skills Found → Missing Skills → Suggestions
    │
    ├── Step 3: Job Recommendations
    │   └── Auto-matched from resume skills → Filter → Apply
    │
    ├── Step 4: Learning Roadmaps
    │   └── Pick career path → Follow modules → Track progress
    │
    ├── Step 5: Interview Preparation
    │   └── Select tech + difficulty → Answer questions → Get graded → Readiness score
    │
    ├── Step 6: Community Reporting
    │   └── Report fake companies → Upvote → Build crowdsourced database
    │
    └── Dashboard: All activity tracked in real-time with charts
```

---

## 💻 Getting Started

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/VijayKethavath/Project.git
cd Project

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be running at `http://localhost:5173/`

### Build for Production

```bash
npm run build
```

Output will be in the `dist/` folder.

---

## 🚀 Deployment

Deployed on **Vercel**:

1. Push code to GitHub
2. Connect repo on [vercel.com](https://vercel.com)
3. Auto-detected as Vite project → Deploy

---

## 🎨 Design System

| Property | Value |
|----------|-------|
| **Background** | `#0B0F19` |
| **Card Surface** | `#111827` |
| **Card Border** | `rgba(255, 255, 255, 0.08)` |
| **Card Radius** | `16px` |
| **Card Shadow** | `0 8px 24px rgba(0, 0, 0, 0.25)` |
| **Card Padding** | `24px` |
| **Section Gap** | `40px` |
| **Card Gap** | `24px` |
| **Primary Color** | `#3B82F6` (Blue) |
| **Success Color** | `#10B981` (Green) |
| **Danger Color** | `#EF4444` (Red) |
| **Warning Color** | `#F59E0B` (Amber) |
| **Accent Color** | `#8B5CF6` (Purple) |
| **Font** | Inter, system-ui |
| **Navbar Height** | `70px` with glassmorphism |

---

## 🏆 What Makes This Project Unique

1. **End-to-End Career Protection** — Not just a resume builder or job board. It covers the full pipeline: scam detection → resume optimization → job matching → skill building → interview prep → community safety.

2. **Community-Driven Scam Database** — Crowdsourced reporting with upvoting creates a living database that gets smarter over time.

3. **Real Dynamic Data** — Dashboard shows actual user activity, not hardcoded values. All data persists across sessions via localStorage.

4. **AI-Powered Analysis** — Pattern matching for scam detection, keyword extraction for resumes, automated interview grading.

5. **Professional Dark Theme** — Consistent design system inspired by Stripe, Linear, and Vercel.

---

## 👨‍💻 Team

Built by **Vijay Kethavath** and team for hackathon presentation.

---

## 📄 License

This project is built for educational and hackathon demonstration purposes.
