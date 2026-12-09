# Repo my-website — persönliche Website

*Lukas Conrad Brandt. Stand: 9. Dezember 2026.*

---

## Was ist das hier

Die statische persönliche Website: `index.html`, Zweisprachigkeit über `i18n.js`, dazu Impressum, Datenschutz, 404 und `CNAME` für die eigene Domain. Kein Build-System.

**Seit 05.11.2026 eine Startseite mit Links** (Entscheidung Lukas): Foto, Name, Stellenzeile, ein Satz zur Forschung, Zugehörigkeit, darunter fünf Links (Profil an der TU Dortmund, ORCID, ResearchGate, LinkedIn, E-Mail) mit je einer Zeile, wofür. Keine Listen von Publikationen, Vorträgen oder Mitgliedschaften; die führt die IDIF-Seite vollständig. Die frühere ausführliche Seite liegt im Git-Verlauf (zuletzt `8a32c73`). Ob und wann die Seite wieder ausgebaut wird (etwa zur Projekt- und Materialseite), ist offen.

**Google:** Seit 09.11.2026 in der Google Search Console angemeldet (Eigenschaft `https://lukasbrandt.de/`, URL-Präfix, Konto von Lukas). Bestätigt über das Meta-Tag `google-site-verification` im Kopf von `index.html`: nicht entfernen, sonst verliert Lukas den Zugang. Sitemap `sitemap.xml` (bei Änderungen `lastmod` setzen). Vorher war die Seite bei Google nicht aufgenommen.

## Wenn sich die Stellenbezeichnung ändert

Erst zum Stichtag ändern, damit ein Push vorher nichts Falsches veröffentlicht. Die Stellenbezeichnung steht an diesen Stellen:

- `index.html`: `meta description`, `og:description`, `og:image:alt`, JSON-LD `jobTitle` und `description`, `hero-role`; dazu `© 2026` im Fuß.
- `i18n.js`: `hero.role` in DE und EN (englische Bezeichnung nach Wörterbuch und Styleguide der TU klären); danach den Zähler in `i18n.js?v=` erhöhen.
- `og-image.jpg`: Die Stellenzeile ist Teil des Bildes, also neu erzeugen.
- `sitemap.xml`: `lastmod` setzen.

Dieselben Stellen betrifft später der Doktorgrad. Bis zur Aushändigung der Urkunde steht nirgends „Dr.“, auch nicht im Vorschaubild oder im JSON-LD (Regel in der globalen CLAUDE.md).

## Was hier NICHT geführt wird

| Thema | Führender Ort |
|---|---|
| Forschungsschwerpunkte — die homepage-reife Fassung DE + EN | `forschung/habil/forschungsschwerpunkte.md` |
| Lebenslauf und Bewerbungsmaterial | `privat/karriere/bewerbungen` |
| Publikationsliste | `forschung/publikationen/paper` · `forschung/wahlvip/diss` |

**Die Website ist ein Ausspielkanal, keine Quelle.** Inhalte kommen aus den Repos oben; hier steht nur die Darstellung. Bei Aktualisierung des Profils dort ändern und hier nachziehen.

## Verbund

*Ein Thema hat genau einen führenden Ort; die Wegweiser stehen in den Wurzel-CLAUDE.md von `forschung` und `privat`.*

**Sprache:** Deutsch. **Commits macht Claude, gepusht wird von Lukas.**

**Memory:** `~/.claude/memory/my-website` (gesetzt in `.claude/settings.local.json`, nicht im Repo).

**Öffentlich:** Das Repo ist öffentlich; was hier gepusht wird, steht sofort im Netz. `_config.yml` hält `CLAUDE.md` und `README.md` aus der Website heraus.

**C-Schutz vor jedem Commit:** `.githooks/c_schutz.py` (aktiv über `core.hooksPath`, greift auch in GitHub Desktop) prüft die vorgemerkten Dateien auf Namen, Matrikelnummern und Mailadressen aus den Listen der C-Ablage, auch im Inneren von docx, pptx, xlsx und pdf, dazu Datendateien und mit `git add -f` erzwungene Dateien. Schlägt er an: nicht mit `--no-verify` umgehen, sondern Datei und Trefferart nennen (ohne Namen). Fehlalarme gibt nur Lukas frei (`python .githooks/c_schutz.py --ausnahme <pfad> "<Grund>"`).
