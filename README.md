# InterviewOnly AI 🤖

**Your autonomous AI employee for job hunting.**

An AI-powered agent that searches, analyzes, customizes, and applies for jobs automatically so you only focus on interviews and offers.

---

## 🚀 Quick Start

### Project Structure
```
/interview-only-ai
├── frontend/           # Next.js + Tailwind UI
├── backend/            # FastAPI + Node.js
├── shared/             # Shared types & utils
├── agents/             # AI agents (LangChain/CrewAI)
├── prompts/            # AI prompt templates
├── database/           # PostgreSQL schemas
└── docs/               # Documentation
```

### Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | Next.js 14, Tailwind CSS, Shadcn UI |
| **Backend** | FastAPI (Python), Node.js (Express) |
| **AI** | OpenAI GPT-4 mini, LangChain, CrewAI |
| **Automation** | Playwright, Puppeteer |
| **Database** | PostgreSQL, Supabase |
| **Cloud** | Vercel (frontend), AWS (backend) |

---

## 📋 MVP Features (Phase 1)

- ✅ Resume upload & AI parsing
- ✅ Intelligent job search
- ✅ AI-powered match scoring
- ✅ Resume optimization
- ✅ Semi-auto application (user approval)
- ✅ Application tracking dashboard
- ✅ Email notifications

---

## 🏗️ Setup Instructions

### Prerequisites
- Node.js 18+
- Python 3.10+
- PostgreSQL 14+
- OpenAI API key

### Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

### Backend Setup
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

---

## 📊 Database Schema

See `/database/schema.sql` for full schema.

**Core Tables:**
- `users` — User profiles & preferences
- `jobs` — Job listings from platforms
- `applications` — Application status tracking
- `resume_versions` — Tailored resume versions
- `matches` — Job-candidate compatibility scores

---

## 🤖 AI Agents

| Agent | Purpose |
|-------|---------|
| **Search Agent** | Find jobs across platforms |
| **Match Agent** | Score job-candidate fit |
| **Resume Agent** | Optimize resume per job |
| **Apply Agent** | Auto-fill & submit applications |
| **Track Agent** | Monitor HR responses |
| **Interview Agent** | Generate interview questions |

---

## 💰 Monetization

| Plan | Features | Price |
|------|----------|-------|
| **Free** | 10 apps/month | $0 |
| **Pro** | Unlimited apps, resume optimization | $9.99/mo |
| **Premium** | AI interview coaching, analytics | $29.99/mo |

---

## 📅 Development Timeline

| Week | Milestone |
|------|-----------|
| Week 1 | Backend setup, Auth, Database |
| Week 2 | Resume parser, AI integration |
| Week 3 | Job search agent |
| Week 4 | Apply automation & tracking |
| Week 5 | Frontend dashboard |
| Week 6 | Testing & launch prep |

---

## 📞 Support & Contribution

- **Issues**: Report bugs via GitHub Issues
- **Docs**: See `/docs` folder
- **Contributing**: Fork → Branch → PR

---

## 🎯 Success Metrics

- 10,000+ users in 6 months
- 80%+ interview conversion rate
- 5+ hours saved per user/week
- 4.5+ app rating

---

**Built with ❤️ by InterviewOnly AI**
