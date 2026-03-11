# Daily Meal Planner

Streamlit app that generates daily meal plans (breakfast, lunch, dinner) from a comma-separated ingredient list and calorie target. Renders clean HTML fragments, optional dish images (OpenAI), and TTS narration per meal. Session state keeps generated images in the gallery.

---

## Features

- Set daily kcal target and preferences; enter ingredients and generate a plan.
- Web-style HTML rendering; extract clean text for TTS.
- Generate and download dish images; gallery persists in session.
- Download MP3 narration for any selected meal.
- API key via Streamlit Secrets (`.streamlit/secrets.toml`).

---

## Setup

**Requirements:** Python 3.9+. OpenAI API key.

```bash
git clone https://github.com/srashmii/daily-meal-planner-streamlit.git
cd daily-meal-planner-streamlit
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml`:

```toml
OPENAI_API_KEY = "sk-...your-key..."
```

Do not commit `.streamlit/` or any secrets.

---

## Run

```bash
streamlit run app.py
```

Set kcal target and options in the sidebar, enter ingredients, generate the plan. Use Images and Text-to-Speech sections to add dish images and download narration.

---

## License

MIT. See `LICENSE`.
