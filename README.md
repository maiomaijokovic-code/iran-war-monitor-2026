# iran-war-monitor-2026

Repository multi-progetto.

## Branch

| Branch | Contenuto |
|---|---|
| `main` | Workflow CI/CD GitHub Actions |
| `iran-war-monitor` | Sorgente sito Iran War Monitor 2026 (HTML, CSS, JS, Python, data) |
| `canva-gpt-edilizia` | Sistema automatizzato GPT + Canva per PMI edilizia |

## Deploy

Il sito Iran War Monitor viene deployato automaticamente ogni 10 minuti tramite GitHub Actions.
Il workflow su `main` fa checkout dalla branch `iran-war-monitor`, esegue gli script Python e pubblica su GitHub Pages.
