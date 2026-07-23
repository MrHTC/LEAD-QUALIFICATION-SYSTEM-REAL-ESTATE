# Lead Qualification System

AI-powered lead scoring engine that ranks real estate leads 0-100 using a 6-factor model.

## What it does

- Scores every lead across 6 measurable factors
- Classifies leads into HOT (≥85), WARM (60-84), COLD (<60)
- Uses Ollama for AI classification when available
- Falls back to rule-based scoring when Ollama is offline

## Scoring factors

| Factor | Points | Description |
|--------|--------|-------------|
| Contact info | 0-20 | Phone, email, location completeness |
| Business legitimacy | 0-20 | GMB status, category, team size |
| Financial indicators | 0-15 | Price range, budget signals |
| Engagement readiness | 0-15 | Timeline, existing score, tags |
| Market demand | 0-15 | Location presence, niche match |
| Digital presence | 0-15 | Email, website, online footprint |

## How it fits in the system

This agent receives leads from the `Leads Agent` and outputs scored leads to:
- `Outreach Agent` — prioritizes hot leads for WhatsApp
- `Analytics Agent` — tracks score distribution trends
- `Conversion Agent` — uses score for dynamic pricing

## Use independently

```bash
git clone https://github.com/MrHTC/LEAD-QUALIFICATION-SYSTEM-REAL-ESTATE.git
cd LEAD-QUALIFICATION-SYSTEM-REAL-ESTATE
cp .env.example .env
pip install -e .
python run.py validate real_estate Delhi
```

## Requirements

- Python 3.9+
- `python-dotenv`
- `requests`
- Ollama (optional, for AI classification)

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `OLLAMA_API_URL` | `http://127.0.0.1:11434/v1/outputs` | Ollama server |
| `OLLAMA_MODEL` | `llama2` | Model name |
| `V2_DEFAULT_CITY` | `delhi` | Default city |
| `V2_DEFAULT_PROPERTY_TYPE` | `residential_land` | Default niche |
