# AI Council

Query multiple AI models simultaneously and get a synthesized verdict.

## Load the extension

1. Open `chrome://extensions` in Chrome.
2. Enable **Developer Mode** (top right).
3. Click **Load unpacked** and select this folder.
4. Click the AI Council icon in the toolbar. The side panel opens.

## What it does

- Asks ChatGPT, Gemini, and Claude the same question, in their own tabs.
- Synthesizes their answers into one verdict in the side panel.
- Everything runs locally in your browser. No API keys are stored in this repo, and no data is sent to a server of ours.

## Files

- `manifest.json` — Manifest V3, side panel is the UI.
- `background.js` — opens the side panel when you click the toolbar icon.
- `sidepanel.html` / `sidepanel.js` — the council UI.
- `dashboard.html` / `dashboard.js` — results view.
- `content_script.js` — runs on chatgpt.com, gemini.google.com, and claude.ai.
- `release_package.sh` — builds `ai_council_extension_v1.1.zip` for sharing or the Chrome Web Store.

See `DEPLOYMENT.md` for sharing and Chrome Web Store publishing.
