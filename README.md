# Rampart UI

Public GitHub Pages interface for the local Rampart request runner. Open the site after starting the private Python service locally with `rampart serve`. The service listens only on `127.0.0.1:8765`; requests, reports, and the JSONL ledger remain on your machine.

This repository contains only static HTML. It does not contain API keys or a hosted scanning backend. Set `GROQ_API_KEY` in the local environment for optional post-run explanations. Never put provider credentials in this repository or the browser.

Only run requests against domains you own or are explicitly authorized to test.
