# Job Hunter AI Agents

This directory contains all AI agents for the InterviewOnly AI platform.

## Agents

### 1. **Job Search Agent** (`job_search_agent.py`)
Searches for jobs across multiple platforms automatically.

**Features:**
- Multi-platform search (LinkedIn, Indeed, Naukri, Internshala, Wellfound)
- Advanced filtering (keywords, location, salary, experience level)
- Job description parsing for skills extraction
- Using LangChain for orchestration

**Usage:**
```python
from agents.job_search_agent import JobSearchAgent, JobFilter

agent = JobSearchAgent(api_key=os.getenv("OPENAI_API_KEY"))

filters = JobFilter(
    keywords=["Python", "FastAPI"],
    location="Remote",
    experience_level="entry",
    remote_only=True
)

results = agent.search(filters)
```

---

### 2. **Resume Optimizer Agent** (`resume_optimizer_agent.py`)
Tailors resumes per job and optimizes for ATS systems.

**Features:**
- Extract job keywords automatically
- Calculate skill match scores
- Check ATS compatibility
- Generate optimized resumes
- Incorporate keywords naturally

**Usage:**
```python
from agents.resume_optimizer_agent import ResumeOptimizerAgent, Resume, JobDescription

agent = ResumeOptimizerAgent(api_key=os.getenv("OPENAI_API_KEY"))

optimized = agent.optimize(resume, job)
print(f"Match Score: {optimized.match_score}")
print(f"ATS Score: {optimized.ats_score}")
```

---

### 3. **Match Scoring Agent** (`match_scoring_agent.py`)
Evaluates candidate-job compatibility and predicts interview probability.

**Features:**
- Multi-factor matching algorithm
- Interview probability prediction
- Identifies strengths and gaps
- Provides actionable recommendations
- Match level classification (Perfect, Excellent, Good, Fair, Poor)

**Usage:**
```python
from agents.match_scoring_agent import MatchScoringAgent

agent = MatchScoringAgent(api_key=os.getenv("OPENAI_API_KEY"))

match = agent.score_match(candidate_data, job_data)
print(f"Overall Score: {match.overall_score}%")
print(f"Interview Probability: {match.interview_probability}%")
```

---

### 4. **Application Agent** (`application_agent.py`)
Handles automated job applications and form filling.

**Features:**
- Intelligent form filling using AI
- Screening question answering
- Semi-auto and full-auto modes
- Batch applications
- Application tracking

**Usage:**
```python
from agents.application_agent import ApplicationAgent, ApplicationMode

agent = ApplicationAgent(api_key=os.getenv("OPENAI_API_KEY"))

app = agent.prepare_application(
    user_id="user123",
    job_id="job123",
    job_data=job,
    candidate_data=candidate,
    mode=ApplicationMode.SEMI_AUTO
)

agent.submit_application(app.application_id)
```

---

## Architecture

### Agent Workflow

```
User Profile
    ↓
Job Search Agent → Jobs
    ↓
Match Scoring Agent → Ranked Jobs
    ↓
Resume Optimizer Agent → Tailored Resumes
    ↓
Application Agent → Submit Applications
```

### Key Components

1. **LangChain/CrewAI**: Agent orchestration and tool management
2. **OpenAI API**: Large language model for intelligence
3. **Tools**: Specialized functions for each agent
4. **Models**: Pydantic models for data validation

---

## Configuration

Set these environment variables:

```bash
OPENAI_API_KEY=your_api_key_here
OPENAI_MODEL=gpt-4-mini
LOG_LEVEL=INFO
```

---

## Integration with Backend

Each agent should be integrated into the FastAPI backend:

```python
from fastapi import APIRouter, HTTPException
from agents.job_search_agent import JobSearchAgent

router = APIRouter(prefix="/api/agents", tags=["agents"])

@router.post("/search-jobs")
async def search_jobs(filters: JobFilter):
    try:
        agent = JobSearchAgent(api_key=os.getenv("OPENAI_API_KEY"))
        results = agent.search(filters)
        return results
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))
```

---

## Future Enhancements

- [ ] Interview Preparation Agent
- [ ] Cover Letter Generator Agent
- [ ] Email Tracking Agent
- [ ] Salary Negotiation Agent
- [ ] Career Roadmap Agent
- [ ] Multi-language support

---

## Testing

Run agent tests:

```bash
pytest tests/agents/test_job_search_agent.py
pytest tests/agents/test_resume_optimizer_agent.py
pytest tests/agents/test_match_scoring_agent.py
pytest tests/agents/test_application_agent.py
```

---

## Performance Metrics

**Expected Metrics:**
- Job Search: ~2-3 seconds per platform
- Resume Optimization: ~1-2 seconds per job
- Match Scoring: ~0.5-1 second per candidate-job pair
- Application Submission: ~1-2 seconds per form

---

## Cost Optimization

Using GPT-4 mini for cost efficiency:
- Job Search: ~$0.01 per search
- Resume Optimization: ~$0.02 per optimization
- Match Scoring: ~$0.005 per scoring
- Application: ~$0.01 per form

---

## Support

For issues or questions, open an issue in the main repository.
