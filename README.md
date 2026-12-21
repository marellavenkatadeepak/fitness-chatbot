# FitCoach AI

[Open the demo](https://fitness-chatbot-ten.vercel.app) · [Chat interface](src/app/components/ChatInterface.tsx) · [API route](src/app/api/chat/route.ts) · [PDF generator](src/app/utils/generateReport.ts)

Ask a fitness question in a browser and export a report. The Next.js route calls Gemini on the server and retries temporary provider failures.

```mermaid
flowchart LR
    Chat[React chat] --> API[Next.js route]
    API --> Gemini
    Chat --> PDF[jsPDF report]
```

## Local setup

Use Node.js 22, npm and a Gemini API key. In the project root create `.env.local` and set `GEMINI_API_KEY`. Keep the key server-side and out of version control.

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Restart the development server after changing environment variables.

## Verification and limits

Run `npm run lint` and `npm run build`. Ask for a short sample routine with fictional preferences, then open the exported PDF and compare it with the session. If replies fail, check provider quota and model availability.

Prompts are processed by an external service. Avoid personal health data. Generated responses are general information and cannot assess injuries or medical conditions.

Individual project by Marella Venkata Deepak.
