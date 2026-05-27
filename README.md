# openai-afc

Minimal **browser** demo of OpenAI “agentic function calling” (AFC): a small agent that can call local JavaScript “tools” (`getLocation`, `getCurrentWeather`) and print the conversation + final answer to the browser console.

## What this does

- Loads the OpenAI JavaScript SDK in the browser via an `importmap` in `index.html`.
- Reads your API key from `localStorage` (`OPENAI_API_KEY`).
- Runs `openai.beta.chat.completions.runFunctions(...)` and lets the model call:
  - `getLocation()` → fetches approximate location data from `ipapi.co`
  - `getCurrentWeather({ location })` → returns a stubbed weather payload
- Logs intermediate messages and the final response to the DevTools console.

Key files:

- `index.html` — loads the SDK + `index.js`
- `index.js` — creates the OpenAI client and runs the agent
- `tools.js` — tool implementations + tool schema list

## Requirements

- A modern browser with ES Modules support (Chrome/Edge/Firefox/Safari)
- An OpenAI API key
- Any static file server (XAMPP, `python -m http.server`, etc.)

## Run locally

1. Serve this folder with a static server.

   Examples:

   - **XAMPP**: place the project under your htdocs and open it via `http://localhost/...`
   - **Python**:

     ```bash
     python3 -m http.server 8000
     ```

2. Open the app in your browser (e.g. `http://localhost:8000/index.html`).
3. Open DevTools → Console and set your API key:

   ```js
   localStorage.setItem("OPENAI_API_KEY", "sk-...")
   ```

4. Refresh the page.
5. Watch console output for tool calls + final answer.

To clear the key:

```js
localStorage.removeItem("OPENAI_API_KEY")
```

## Security note (important)

This project sets `dangerouslyAllowBrowser: true` and stores the API key in `localStorage`.

- **Do not use a production key in a real deployed website.**
- Prefer a server-side proxy/token flow for real apps.

## Customizing

- **Change the prompt**: edit the call at the bottom of `index.js`.
- **Add tools**:
  - implement a new function in `tools.js`
  - add it to the exported `functions` array with a JSON schema in `parameters`
  - add it to `availableFunctions` in `index.js` (pattern already present)
- **Swap the model**: edit the `model` field in `index.js`.

## Notes about dependencies

- The browser loads the SDK from `index.html` via:
  - `openai`: `https://esm.sh/openai@4?bundle`
- `package.json` lists `"openai": "^6.39.0"`, which is **not used** for the browser import-map flow as written.

If you intend this to be a Node project (instead of browser-only), you’d typically:

- install dependencies (`npm i`)
- avoid `dangerouslyAllowBrowser`
- store the API key in environment variables (not `localStorage`)

## License

Unspecified. Add a license if you plan to share/distribute this.

