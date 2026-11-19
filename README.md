# ASAKE — VibeCheck AI
### Festival Feedback Detective

**Turn festival feedback into decisions that improve the next event.**

ASAKE — VibeCheck AI is a festival feedback intelligence platform for event organisers. It brings attendee reviews into one place, uses Google Gemini to interpret what people are saying, and turns those reviews into practical insights about satisfaction, recurring complaints, and areas that need attention.

The project is available in two forms:

- **Flask web application** — a browser-based dashboard for importing reviews, analysing feedback, exploring reports, comparing festivals, and asking questions.
- **Python command-line application** — an interactive terminal workflow for the same core review-management and intelligence tasks, plus engineering self-checks and AI evaluation.

The goal is simple: help festival teams move beyond reading reviews one by one and make better decisions using evidence from attendee experiences.

---

## What it does

VibeCheck works with structured festival reviews. A review contains an ID, festival/event name, review text, and date. Reviews can be imported from CSV or received through the optional signed webhook endpoint.

After reviews are collected, Gemini can analyse each review and return structured findings. The application stores those findings and combines them into festival-level reporting.

### Main capabilities

| Capability | What it helps organisers do |
|---|---|
| Review import | Upload CSV feedback and validate records before saving them. |
| Review management | Browse collected reviews and see which have saved AI analyses. |
| AI review analysis | Classify sentiment, identify emotions and topics, flag complaints, and generate summaries and recommendations. |
| Intelligence dashboard | See review coverage, sentiment indicators, complaint activity, priority issues, and management recommendations. |
| Festival intelligence reports | Explore sentiment distribution, frequently mentioned topics, complaint categories, recurring issues, and suggested actions. |
| Festival comparison | Compare two festivals using their available reviews and completed analyses. |
| Ask VibeCheck | Ask natural-language questions about the stored feedback; answers are instructed to use the supplied reviews and analyses as evidence. |
| Report exports | Download intelligence reports as JSON or CSV. |
| Signed review webhook | Accept validated review data from an external system when webhook signing is configured. |
| AI evaluation | Compare Gemini's predictions with a manually labelled gold-standard dataset. |

### What Gemini analyses

For each selected review, the AI analysis is designed to produce:

- **Sentiment:** positive, negative, or neutral.
- **Emotions:** emotions expressed in the review.
- **Topics:** subjects mentioned by the attendee.
- **Complaint detection:** whether a complaint is present.
- **Complaint summary:** a short description of the issue, when applicable.
- **Recommendation:** a practical improvement suggestion.
- **Review summary:** a concise account of the attendee's experience.

The reporting layer groups saved analyses to surface repeated issues and help organisers prioritise their response.

---

## How it works

1. **Collect feedback** — import a CSV file or send reviews to the configured webhook.
2. **Validate records** — check required fields, date format, review length, and duplicate IDs.
3. **Analyse reviews** — select reviews for Gemini-powered analysis.
4. **Save results** — keep review records and their analyses in the application's JSON data files.
5. **Build intelligence** — calculate sentiment and complaint metrics, identify recurring concerns, and prepare recommendations.
6. **Take action** — review the dashboard, compare events, ask questions, and export reports for further use.

AI analysis is performed on selected reviews; importing a review does not automatically mean it has been analysed.

---

## Technology

- **Python** — application logic and data processing.
- **Flask** — web application and routes.
- **Google Gemini / Google Gen AI SDK** — review analysis and evidence-grounded question answering.
- **HTML, CSS, and JavaScript** — browser interface and dashboard interactions.
- **JSON** — local storage for reviews and saved analyses.
- **CSV** — review imports, evaluation examples, and report exports.
- **Gunicorn** — production WSGI server.
- **unittest** — automated tests.

---

## Project structure

```text
Festival/
├── app/
│   ├── ai/
│   │   ├── gemini.py                 # Gemini client and review analysis
│   │   └── qa.py                     # Evidence-grounded question answering
│   ├── analytics/
│   │   ├── command_centre.py         # Dashboard monitoring data
│   │   ├── comparison.py             # Festival comparison
│   │   └── insights.py               # Reports, metrics, and recommendations
│   ├── analysis_storage.py           # Saved AI analysis records
│   ├── evaluation.py                 # Gold-standard evaluation
│   ├── exports.py                    # JSON and CSV report exports
│   ├── ingest.py                     # CSV review import
│   ├── models.py                     # Review validation
│   └── storage.py                    # Review persistence
├── data/
│   ├── reviews.json                  # Stored reviews
│   ├── analyses.json                 # Saved AI analyses
│   ├── synthetic_reviews.csv         # Example review data
│   ├── gold_standard.csv             # Manually labelled evaluation data
│   └── exports/                      # Generated reports
├── static/
│   ├── css/style.css
│   └── js/
├── templates/                        # Flask HTML pages and dashboard panels
├── tests/                            # Automated test suite
├── .env.example                      # Environment variable template
├── main.py                           # Command-line application
├── web_app.py                        # Flask web application
└── requirements.txt
```

---

## Getting started

### Requirements

- Python 3.12 or later.
- A Google Gemini API key for AI-powered analysis and question answering.
- Internet access when using Gemini features.

### 1. Clone the repository

```bash
git clone https://github.com/Dev-Psalmist/Festival.git
cd Festival
```

### 2. Create and activate a virtual environment

Linux / macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Copy the example file:

Linux / macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Open `.env` and add your Gemini API key:

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.8-flash
FLASK_SECRET_KEY=replace_with_a_long_random_secret
VIBECHECK_WEBHOOK_SECRET=optional_webhook_signing_secret
```

- `GEMINI_API_KEY` is required for Gemini analysis and question answering.
- `GEMINI_MODEL` is optional; the application defaults to `gemini-3.8-flash` when it is not set.
- `FLASK_SECRET_KEY` should be set to a strong, private value for deployed use.
- `VIBECHECK_WEBHOOK_SECRET` is optional and enables signed webhook review intake when configured.

Never commit your real `.env` file or publish API keys and secrets.

### 5. Run the web application

For local development:

```bash
flask --app web_app run --debug
```

Then open:

```text
http://127.0.0.1:5000
```

For a production-style local run:

```bash
gunicorn web_app:app
```

### Run the command-line application

The terminal version can also be started from the project root:

```bash
python main.py
```

---

## Importing reviews

Upload a CSV file from the web application's **Import Reviews** page. The CSV must include these column names:

```csv
id,event,text,created_at
R001,City Music Festival,"The performances were excellent and well organised.",2026-06-14
R002,City Music Festival,"The queue for entry was too long.",2026-06-14
```

Validation rules include:

- A non-empty, unique review ID.
- A non-empty festival/event name.
- Review text between 5 and 500 characters.
- A date in `YYYY-MM-DD` format.

Invalid rows are rejected with validation feedback. Duplicate IDs are not added to the stored review collection.

The repository includes `data/synthetic_reviews.csv` as sample data. These examples are useful for trying the workflow and should not be mistaken for verified feedback from real attendees.

---

## Web application pages

The Flask interface includes:

- **Dashboard** — overview of collected feedback and festival intelligence.
- **Reviews** — browse imported attendee reviews and their analysis status.
- **Import** — upload a CSV file of reviews.
- **Analysis** — run Gemini analysis on a selected review and view saved results.
- **Reports** — inspect aggregated festival intelligence and recommendations.
- **Compare** — compare the feedback of two different festivals.
- **Ask VibeCheck** — ask questions about the stored review evidence.

Reports can be exported in JSON or CSV format.

---

## Optional webhook integration

An external service can submit one review or a batch of reviews to:

```text
POST /api/webhooks/reviews
```

The webhook must be enabled by setting `VIBECHECK_WEBHOOK_SECRET`. Requests are authenticated with an HMAC-SHA256 signature in the `X-VibeCheck-Signature` header, formatted as:

```text
sha256=<hex_digest>
```

The digest is calculated over the exact raw HTTP request body using the configured secret. The endpoint accepts a JSON object containing either a `review` object or a non-empty `reviews` array. A maximum of 100 reviews is accepted per request. Each incoming review is validated before it is stored.

Imported webhook reviews are not automatically analysed; run the review analysis workflow afterwards.

---

## Tests and evaluation

Run the automated test suite from the repository root:

```bash
python -m unittest discover -s tests -v
```

The tests cover core areas including review ingestion, storage, analytics, festival comparison, report exports, and evaluation logic.

The project also includes `data/gold_standard.csv`, a manually labelled dataset used by the command-line evaluation workflow. To run that evaluation:

```bash
python main.py
```

Then choose **Evaluate Gemini Against Gold Standard** from the menu. This evaluation makes Gemini API requests, so it requires a valid API key and may incur usage under your Google AI account.

Evaluation scores depend on the examples in the gold-standard dataset. A small test dataset cannot establish that the model will be equally accurate on all real-world festival feedback.

---

## Data, privacy, and deployment notes

- Reviews and analyses are stored in local JSON files under `data/`.
- The application sends review text to Google Gemini when an AI analysis or question-answering request is made.
- Do not upload personal, confidential, or sensitive attendee information unless you have the appropriate permission and have considered the relevant privacy requirements.
- The current JSON-file storage approach is suitable for a simple deployment or prototype, but it is not a substitute for a managed database in a multi-instance or high-volume production environment.
- The webhook endpoint verifies signed requests when configured. The web interface itself does not currently implement user login or role-based access control; deploy it behind appropriate access controls before using private or sensitive festival data.
- AI-generated classifications and recommendations can be wrong. Organisers should check the original reviews and use human judgement before making operational decisions.
- Dashboard monitoring figures are calculated from stored reviews and completed analyses; they are not a live feed from festival venues or external review platforms.

---

## Project purpose

VibeCheck AI is built to help festival organisers listen to attendees at scale, understand what is working, identify what is going wrong, and prioritise improvements using review evidence.

**Better listening. Clearer insights. Better festivals.**

---

## License

No license file is currently included in this repository. Unless a license is added, the default copyright rules apply and reuse or redistribution is not automatically granted.
