# PDF Kompressor

Interne Web-App zur PDF-Komprimierung mit Ghostscript: Flask, Gunicorn, Docker. Alles steckt in `app.py`, auch HTML, CSS und JS.

- `LOGIN_PASSWORD` ist Pflicht, ohne startet die App nicht. Das Passwort steht nie im Code.
- Hochgeladene und komprimierte Dateien werden nicht dauerhaft gespeichert.
- Live unter pdf.finuki.de über Dokploy; Server und App: `~/.claude/skills/dev-erik/references/infrastruktur/inventar.md`.

```bash
brew install ghostscript
python -m venv venv && source venv/bin/activate && pip install -r requirements.txt
LOGIN_PASSWORD=deinpasswort python app.py   # http://localhost:8000
```
