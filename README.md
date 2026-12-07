# Maxillian AI Assistant

A responsive AI conversation and phone-call assistant dashboard.

## Run locally

Open `index.html` directly, or serve it:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000`.

## GitHub Pages

1. Open repository **Settings** → **Pages**.
2. Set **Source** to **Deploy from a branch**.
3. Select **main** and `/ (root)`.
4. Save.

The demo chat runs entirely in the browser and does not collect or store chat history.

## Azure OpenAI

Do not place API keys in this static frontend. Use a server-side API, Azure Functions, or Azure App Service. Add the endpoint and deployment variables only in server-side environment configuration.

## Telephony

Connect Twilio or Vonage through a server-side webhook and keep account credentials in a secret store. No calls are placed by this demo.

## License

MIT
