# Deep Love AI

A Streamlit app to talk about relationships with an AI: ask for advice, talk by voice, or practise a hard conversation before you have it.

## What it can do

| Page | What it does |
|---|---|
| Home | Chat, with a few ready questions to start |
| Voice Chat | Speak, and get a spoken answer |
| Dating Assistant | Ideas and advice by topic, or for your own question |
| Role Play | Practise a situation with the AI as the other person |
| Red & Green Flags | Mark what you see in a relationship and get a summary |

It is a hackathon project, not a replacement for a counsellor.

## Run it

```bash
pip install -r requirements.txt
streamlit run main.py
```

Put your own keys in `.streamlit/secrets.toml`. Never commit this file.

```toml
AIMLAPIKEY = "..."
AIMLAPIENDPOINT = "..."
AIMLAPIMODEL = "..."
GROQ_API_KEY = "..."
GROQ_LLAMA_MODEL = "..."
OPENAI_API_KEY = "..."
```

## Files

- `main.py`: the chat on the home page
- `pages/`: the other four pages
- `utils.py`: the look of the app and the calls to the models

## Author

Muhammad Ibrahim Qasmi · [Website](https://ibrahimqasmi.com) · [Kaggle](https://kaggle.ibrahimqasmi.com/ibrahimqasimi) · [LinkedIn](https://www.linkedin.com/in/ibrahimqasmi313/)
