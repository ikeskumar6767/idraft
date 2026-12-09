# iDraft – Your Personal AI Assistant

Self-tracking dashboard: todos, reminders, calendar, focus timer, weekly/monthly reports,
productivity analytics, build tracking, streak and an AI assistant.

## Files
- `index.html` – the whole app (HTML, CSS, JavaScript)
- `api/ai.js` – Vercel serverless function that calls the Anthropic API

## Deploy on Vercel
1. Push this folder to a GitHub repository.
2. In Vercel: Add New > Project > import the repository > Deploy (no build settings needed).
3. For the AI assistant: Project > Settings > Environment Variables, add `ANTHROPIC_API_KEY`, then Redeploy.

Without the key, everything else works and the AI box shows a simple rule-based message.
Data is saved in the browser (localStorage).
