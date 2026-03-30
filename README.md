# ADK Career Opportunities Agent

An ADK-based agent that turns a candidate’s skills + preferences into:
- Current job-opening links (from the web)
- ATS keyword / skill-gap suggestions
- “What to add next” projects to improve employability
- Resume + LinkedIn optimization suggestions

## Setup

Follow the “Quick Setup” steps from the original ADK Basic README pattern:

1. Create your virtual environment + `.env`:
   ```bash
   chmod +x setup_venv.sh
   ./setup_venv.sh
   ```

2. Activate it:
   ```bash
   source .adk_env/bin/activate
   ```

## Run

Start the ADK web interface:

```bash
adk web
```

Then chat with the agent by pasting your profile, e.g.:
- Skills (tools/languages)
- Target role(s)
- Location + remote preference
- Years of experience (approx.)
- Industries you prefer

## What the agent outputs

All responses are returned in Markdown and include:
- `Top Job Matches` (up to 5 openings with apply links)
- `ATS Keywords & Skill Gaps`
- `Projects to Add`
- `Resume / LinkedIn polish`
- `Reusable search queries`

