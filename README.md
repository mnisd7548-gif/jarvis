# Jarvis AI Service (ChatGPT Version)

This service exposes an AI endpoint powered by OpenAI ChatGPT models.

## Endpoint
POST /ask  
Body:
{
  "prompt": "Your question"
}

## Environment Variable
OPENAI_API_KEY=your_key

## Deploy on Render
- Build: pip install -r requirements.txt
- Start: gunicorn app:app --bind 0.0.0.0:$PORT
# jarvis
# jarvis
