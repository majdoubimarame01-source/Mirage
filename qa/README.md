# QA runner

Run from the project root with Node.js 18 or newer:

```powershell
node qa/run-qa.mjs --all
```

Available groups can be combined:

```powershell
node qa/run-qa.mjs --smoke --functional
  node qa/run-qa.mjs --a11y --responsive --pwa --api
```

The runner writes `qa/results/qa.log` and `qa/results/qa.json`. Use `--out <directory>` to choose a different output folder. The checks cover source syntax, UI wiring, accessibility affordances, responsive rules, PWA setup, and the local API's fallback behavior. They do not replace a field test of GPS, radio, weather services, or real IoT equipment.

## Optional local AI

Start the local server from the project root. A local guide remains available without an API key:

```powershell
node server.mjs
```

For optional OpenAI answers, set the key in the server process environment before starting it. Never put the key in `index.html`, browser storage, or the endpoint field:

```powershell
$env:OPENAI_API_KEY = "your-key"
$env:OPENAI_MODEL = "gpt-6.2-astra"
node server.mjs
```

Then open `http://127.0.0.1:4173`. The server listens on the local machine only. The app sends chat history and its current context (which can include a saved position) to OpenAI when the API key is configured. OpenAI usage may be billed to the configured account. Without a key, network errors or offline use, the local Namib guide is used instead.
