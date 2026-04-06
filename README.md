# MORNING AFTER SIX — Local Preview

This folder contains a small static site. To preview locally, you can use one of the commands below.

Using Python (works if Python is installed):

```powershell
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Using VS Code Live Server:

- Install the Live Server extension and click "Go Live" in the status bar.

Using Node (no global install):

```powershell
npx http-server -p 8000
# then open http://localhost:8000
```

Opening `index.html` directly in the browser will work for static viewing, but running a local server is recommended (forms and relative fetches behave more consistently).
