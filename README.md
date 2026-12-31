# Spotlaiz: AI Marketing Content Generator

A bilingual (English / Arabic) Streamlit app that turns a short brief into ready-to-post marketing content using Google Gemini.

Pick a content type, fill in the brief, and the app writes the copy in one or more languages, then asks the model for a second structured pass of "insights" about the content (audience, tone, suggestions).

## Features

- **Two content types**
  - **Social media post**: platform (Instagram, Facebook, LinkedIn, X), industry, brand personality, key message and target emotion.
  - **Marketing campaign strategy**: target audience, goals, budget, duration in weeks and unique selling point.
- **Multilingual output**: generate the same piece in several languages at once.
- **Bilingual interface**: the whole UI switches between English and Arabic.
- **Structured insights**: a second Gemini call returns JSON that the app renders as an insights panel, with a fallback when the model's output isn't valid JSON.
- **Download**: export the generated content as a text file.

## How it works

```mermaid
flowchart LR
    U[User brief<br/>in Streamlit] --> P[Prompt builder]
    P --> G1[Gemini 1.5 Flash<br/>content generation]
    G1 --> C[Generated copy<br/>per language]
    C --> P2[Insight prompt]
    P2 --> G2[Gemini 1.5 Flash<br/>JSON insights]
    G2 --> V[Parse JSON<br/>fallback to text]
    C --> UI[Results + download]
    V --> UI
```

## Run it locally

```bash
git clone https://github.com/mohammed-elhaj/spotlaiz.git
cd spotlaiz
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env    # then put your Gemini API key in .env
streamlit run app.py
```

The `Procfile` (`web: streamlit run app.py`) lets you deploy the same app to Heroku-style platforms; set `GOOGLE_API_KEY` as an environment variable there instead of using a `.env` file.

## Tech stack

Python · Streamlit · Google Gemini (`google-generativeai`) · python-dotenv

## Project structure

```
spotlaiz/
├── app.py            # Streamlit UI, prompts and Gemini calls
├── requirements.txt
├── Procfile          # process definition for PaaS deployment
└── .env.example      # copy to .env and add your key
```
