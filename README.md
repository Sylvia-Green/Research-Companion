# Research Companion v0.1.1

Writing Journal — Research Question Explorer. A template-based preview works by opening `index.html` directly. When the Flask server is configured with an OpenAI-compatible API, the same interface generates three model-produced candidate questions. No literature search, database, persistent history, or validated novelty claims are implemented yet.

## 1. Preview
Open index.html in a browser. Select a research field and research type, optionally enter a specific interest, then Generate. Use AF case study for the teaching example. Preview questions are templates, not AI output.

## 2. Run locally
Create and activate a virtual environment, then run:

```sh
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:8000. Without AI configuration it runs in preview mode.

## 3. Deploy a web link
Create a GitHub repository, upload the extracted files at its root, and commit. In Render, create a Python Web Service linked to the repository. Use:

- Build: `pip install -r requirements.txt`
- Start: `gunicorn --timeout 60 app:app` (keep the `--timeout 60`; an AI request can take up to 50 seconds)
- Health check: `/api/status`

The service will receive its own `onrender.com` address. First deploy in preview mode (no environment variables). This validates hosting without spending model credits.

## 4. Enable the real AI backend
In Render's Environment settings add all of the following:

- `AI_API_KEY`: your provider's API credential (not a chat subscription password)
- `AI_MODEL`: an available model ID from your provider
- `APP_ACCESS_KEY`: a unique, strong private app passphrase you choose; this is NOT the model API key
- `AI_API_BASE`: optional OpenAI-compatible base URL including `/v1` if required. Default: `https://api.openai.com/v1`, or Gemini when the key starts with `AIza`.
- `AI_REASONING_EFFORT`: optional. Defaults to `low` for Gemini, which keeps the model's "thinking" short so the answer fits. Use `minimal` if answers get cut off, or `off` to leave it out.

### Google Gemini (Google AI Studio key)

| Key | Value |
|---|---|
| `AI_API_KEY` | the key from Google AI Studio > API Keys (starts with `AIza`) |
| `AI_MODEL` | `gemini-3.8-flash,gemini-3.5-flash-lite` |
| `AI_API_BASE` | `https://generativelanguage.googleapis.com/v1beta/openai` |
| `APP_ACCESS_KEY` | your own private passphrase |

Type model IDs exactly as above: lowercase, with hyphens. `AI_MODEL` may list several models separated by commas; if one is unavailable or over quota, the next is tried. Do not use `gemini-2.0-flash`, `gemini-2.0-flash-lite` or `gemini-3-pro-preview` (shut down) or the `gemini-2.5-*` models (no longer offered to new users). Free-tier limits per model are shown under **Rate Limit** in Google AI Studio.

### When generation fails

The red error box shows the provider's own reason and a suggested fix; for model problems it also lists the models your key can use. Render's logs contain `AI_DIAGNOSTIC` lines with the HTTP status and a classification (`hint=`), never the provider's message text or the request body.

| Error box mentions | What to change in Render |
|---|---|
| rejected the API key | `AI_API_KEY` (copy it again, no spaces or quotes) |
| model ... cannot be used / rejected the request for model | `AI_MODEL` (use one of the listed models) |
| Quota or rate limit (HTTP 429) | wait, add `gemini-3.5-flash-lite` to `AI_MODEL`, or enable billing |
| used its whole output budget | set `AI_REASONING_EFFORT=minimal` |

Use a model that supports the Chat Completions `max_tokens` parameter and text JSON output. A compatible gateway may also be used. Other providers may need an adapter. The app access code is entered in the browser and is used to guard the AI endpoint. Do not publish the code or API credentials. Keep the prototype private; before opening it to students, add proper per-user authentication, request limits, spending limits, and privacy protections. Provider usage charges may apply.

Redeploy. The interface should say AI mode. Enter the private app access code (never the provider API key). Generate and verify the output. The backend rejects calls without the access code. If the model fails, the app reports an error rather than silently substituting preview answers.

## 5. Later milestones
Literature search (OpenAlex), source verification and evidence matrix, research gap assessment, methodology and evaluation, then writing. Each candidate question is provisional. Never infer novelty from model generation alone.
