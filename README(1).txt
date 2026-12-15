YOUR BOY AI — ONLINE PROJECT

WHAT THIS IS
A ChatGPT-inspired multilingual chat website connected to the OpenAI Responses API through a Netlify serverless function. It can answer open-ended questions once the backend and API key are configured. It is not literally the ChatGPT app/account.

IMPORTANT: A ZIP upload alone cannot activate the AI. Netlify manual drag-and-drop deploys of static files do not deploy serverless functions. This project must be deployed with Netlify Git integration or Netlify CLI.

PHONE-FRIENDLY DEPLOYMENT ROUTE
1. Extract this ZIP.
2. The whole project folder contains:
   - index.html
   - netlify.toml
   - netlify/functions/chat.mjs
3. A parent/guardian should help connect this folder/repository to Netlify using Git integration. Do not upload only index.html.
4. In Netlify site settings, add an environment variable:
   Name: OPENAI_API_KEY
   Value: secret API key managed by the parent/guardian.
5. Trigger a fresh deploy after setting the variable.
6. Test a simple question in Hindi and English.

SAFETY AND COST
- Never put the API key in index.html, a public Git repository, or a chat message.
- OpenAI API usage is billed separately from a ChatGPT subscription. It is not guaranteed free or unlimited.
- A parent/guardian should manage provider access, check applicable terms, and set a strict usage budget/limit before enabling it.
- This website requires mobile data or Wi-Fi.
- AI can make mistakes; verify important answers.

The backend uses the OpenAI Responses API and a server-side environment variable for the secret key.
