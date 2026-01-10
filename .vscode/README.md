# VS Code helper for this project

How to use:

1. Install the recommended extensions from `.vscode/extensions.json` (Live Server, Prettier, Chrome/Edge debuggers).
2. Serve the site:
   - Quick (no extra tools): open Command Palette → "Live Server: Open with Live Server" (after installing Live Server), or
   - From VS Code menu: Terminal → Run Task → select "Serve (Python)" or "Serve (npx http-server)".
3. Debug / open in browser:
   - After starting a server (port 8000), open the Run view and choose "Launch Chrome (http://localhost:8000)" or "Launch Edge (http://localhost:8000)" then press F5.
4. Formatting:
   - Files will format on save using your configured formatter (Prettier is recommended).
5. Notes:
   - If you don't have Node, use the Python task (requires Python 3).
   - Live Server uses port 5500 by default; tasks use 8000. Adjust in `.vscode/settings.json` if you prefer one port.
