# lukasbrandt.de

Persönliche Website von Lukas Brandt — statisches HTML/CSS/JS, kein Build-Schritt.

## Struktur

| Datei | Zweck |
|---|---|
| `index.html` | Startseite mit Links: Kopf und fünf Verweise auf Profile und E-Mail (DE/EN, Light/Dark) |
| `impress.html` | Impressum |
| `datenschutz.html` | Datenschutzerklärung |
| `404.html` | Fehlerseite für GitHub Pages |
| `style.css` | Styles für `index.html` |
| `i18n.js` | Übersetzungen + Sprachumschaltung für `index.html` |
| `profile.jpg` | Foto auf der Hauptseite |
| `og-image.jpg` | Vorschaubild für geteilte Links (1200 × 630) |
| `favicon.png` | Favicon |
| `robots.txt`, `sitemap.xml` | Hinweise für Suchmaschinen |
| `CNAME` | Custom-Domain-Eintrag für GitHub Pages |
| `_config.yml` | Hält `CLAUDE.md` und `README.md` aus der ausgelieferten Seite heraus |
| `.githooks/` | Prüfung vor jedem Commit (C-Schutz) |

`impress.html`, `datenschutz.html` und `404.html` sind eigenständig, ihre Styles liegen inline in der Datei.

## Lokal ansehen

Reicht jeder beliebige statische Server, z. B.:

```sh
python -m http.server 8000
# dann http://localhost:8000 im Browser öffnen
```

Doppelklick auf `index.html` geht auch.

## Deployment

GitHub Pages mit Custom Domain `lukasbrandt.de` (siehe `CNAME`). Jeder Push auf `main` geht sofort online.

