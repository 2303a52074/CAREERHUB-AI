# CareerHub AI
### Your Career Preparation, All in One Place.

CareerHub AI is an AI-powered career and placement assistant built to help students move from learning skills to preparing for real career opportunities.

Choosing a career, understanding industry requirements, identifying skill gaps, preparing for interviews, and finding relevant jobs can be a confusing process when everything is spread across different platforms.

CareerHub AI brings these activities together in one place. It helps students understand where they stand, identify what they need to improve, plan their preparation, and take practical steps towards their career goals.

## What You Can Do with CareerHub AI

**Career Planning**
- Career Assessment and Recommendations
- AI Career Assistant
- Skill Gap Analysis
- Personalized Career Roadmaps
- Daily Preparation Plans

**Resume and Job Preparation**
- Resume Analyzer
- Job Description Analyzer
- Live Job Matching
- Job Application Tracker

**Interview Preparation**
- Technical and HR Mock Interviews
- Interview Questions and Practice
- AI-assisted Feedback and Evaluation

**Technical Preparation**
- Coding Practice with DSA Problems
- Code Execution using Docker
- Support for Python, Java, C++ and JavaScript
- LeetCode Profile Access
- Learning Resources

**Progress Tracking**
- Career Preparation Analytics
- Skill Development Tracking
- Learning and Activity Progress

## Built With

CareerHub AI combines modern web technologies with AI services to deliver its career preparation features.

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Tailwind CSS | Interface styling |
| Node.js | Backend runtime |
| Express.js | Backend APIs |
| MongoDB Atlas | Database |
| Google Gemini API | AI-powered features |
| JWT | User authentication |
| Docker | Isolated code execution |
| Git & GitHub | Version control |

## Getting Started

Want to run CareerHub AI locally? Follow these steps.

### Prerequisites

- Node.js and npm
- MongoDB Atlas connection
- Google Gemini API key
- Docker Desktop (for code execution features)

### 1. Clone the Repository

```bash
git clone https://github.com/2303a52074/CAREERHUB-AI.git
cd CAREERHUB-AI
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file using the provided `.env.example` file.

Add the required configuration:

- MongoDB connection string
- JWT secret
- Google Gemini API key

Use the exact variable names expected by the application. Keep your credentials private and never commit your `.env` file.

### 4. Start Required Services

Make sure MongoDB Atlas is accessible and Docker Desktop is running if you intend to use code execution.

### 5. Start the Application

```bash
npm run dev
```

Open your browser and visit:

**http://localhost:3000**

Create your own account to get started.

## Project Highlights

- A centralized platform for career planning and placement preparation.
- AI integration for career assistance and preparation workflows.
- Persistent storage for student profiles and career-related activities.
- Docker-based code execution with execution restrictions.
- Integrated job discovery and application tracking.
- A modular architecture designed for further development.

## Current Limitations

CareerHub AI is a capstone project and has areas that can be improved further.

- AI features depend on external API availability and usage limits.
- Job information depends on the availability and reliability of external job providers.
- Career recommendations depend on the information provided by users.
- Resume analysis provides guidance, not an official employer ATS score.
- Some code execution and provider-dependent workflows require additional validation.
- Further security testing and production hardening are needed before handling real users at scale.

## Future Scope

The platform can be extended with more advanced career recommendations, additional job-provider integrations, improved interview evaluation, enhanced analytics, and broader learning resources.

---
**CareerHub AI — Prepare Better. Build Skills. Move Forward.**
