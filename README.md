# AI Persona Simulator

A training environment for people whose job is talking to customers. You describe a scenario, the app generates a realistic AI persona, and you hold a spoken mock call with it. When the call ends, you get a scored report against the criteria you chose.

## How it works

1. **Configure the scenario.** Set the training scenario, any directives for the persona, the persona's country and a difficulty level (easy, medium or hard). Choose the criteria you want to be assessed on.
2. **Meet the persona.** Gemini generates a persona with a name, age, background, interests, concerns and personality that fit the scenario and country. Harder levels produce sceptical, frustrated or misinformed callers.
3. **Take the call.** Speak through your microphone. Speech is transcribed in the browser, the persona replies in character, and its replies are read aloud.
4. **Review your performance.** Get an overall score out of 10, a summary, and a score with specific feedback for each criterion. Download the report, or start a follow-up call with the same persona.

## Tech

- **Frontend:** React 19, TypeScript, Vite
- **AI:** Google Gemini 2.5 Flash with JSON schemas for personas and evaluations
- **Voice:** Web Speech API for speech recognition and synthesis
- **Deployment:** Multi-stage Docker build served by Nginx, suited to Google Cloud Run

## Run locally

Requires Node.js 18 or later, a [Gemini API key](https://aistudio.google.com/apikey), and a browser with Web Speech API support (Chrome or Edge).

```bash
npm install
echo "VITE_API_KEY=your-gemini-api-key" > .env.local
npm run dev     # http://localhost:3000
```

> The API key is built into the browser bundle. That is fine for local use and demos, but use a restricted key, or put a server in front of Gemini, before deploying publicly.

## Docker

```bash
docker build -t ai-persona-simulator .
docker run -p 8080:80 ai-persona-simulator
```

Create `.env.local` before building, because the key is embedded at build time.
