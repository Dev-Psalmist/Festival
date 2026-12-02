# VibeCheck

VibeCheck helps festival organisers review attendee feedback and identify the issues that matter most when planning future events.

The application brings feedback into one place, organises comments by event and provides summaries of common topics, positive experiences and complaints. Organisers can review reports, compare events and export findings for further work.

## What it is used for

- Import attendee reviews from CSV files.
- Browse and manage collected feedback.
- Review sentiment, topics and recurring complaints.
- Prepare event reports and recommendations.
- Compare feedback across festivals.
- Export reports in CSV or JSON format.
- Use the question-and-answer and review analysis tools when configured.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file from `.env.example` and add the required application settings. A Google Gemini API key is needed for the review analysis and question-answering functions.

Start the web application:

```bash
flask --app web_app run --debug
```

For the terminal application:

```bash
python main.py
```

## Project details

- Python and Flask
- Google Gemini for configured review analysis
- HTML, CSS and JavaScript
- CSV imports and exports
- JSON data storage

Review findings should be checked against the original attendee comments before decisions are made.