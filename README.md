# Website – Krauthead Entertainment

Website des Indie-Game-Labels Krauthead Entertainment unter https://krauthead.de. Statisches HTML/CSS ohne Build-Schritt, ohne JavaScript, ohne externe Abhängigkeiten (keine Cookies, kein Tracking). Aufbau angelehnt an die gamesKN-Website (`../../games-kn-website/`).

Texte werden im career-Repo gepflegt (`career/60-website/krauthead.md`); Hintergrund zum Label: `company-knowlage/60-ventures/krauthead.md`.

## Struktur

Jede Seite gibt es auf Englisch (Root) und Deutsch (`de/`); der Sprachumschalter oben verlinkt jeweils auf das Gegenstück. Links zeigen immer auf Dateien (`…/index.html`), damit die Seite auch lokal per Doppelklick funktioniert.

| Englisch | Deutsch | Inhalt |
|---|---|---|
| `index.html` | `de/index.html` | One-Pager: Hero, Spiele (Big Cheese, Hungry Chicks), Kontakt (info@) |
| `legal-notice.html` | `de/impressum.html` | Impressum (deutsche Fassung maßgeblich) |
| `privacy.html` | `de/datenschutz.html` | Datenschutzerklärung der Website |
| `big-cheese/privacy.html` | `de/big-cheese/datenschutz.html` | Datenschutzerklärung Big Cheese: Lactose Survivor (englische Fassung maßgeblich, im Spiel und auf Steam verlinkt, Kontakt support@) |
| `hungry-chicks/privacy.html` | `de/hungry-chicks/datenschutz.html` | Datenschutzerklärung Hungry Chicks – Battle Farm (englische Fassung maßgeblich, auf Steam verlinkt). Firebase-Abschnitt vorsichtig formuliert, weil offen ist, ob der Steam-Build Firebase noch nutzt |

- `images/` – Gameplay-Screenshots der Spiele (1280x640, Seitenverhältnis 2:1)
- `fonts/` – Rubik 700/800 (SIL OFL 1.1), selbst gehostet
- `images/logo.svg` – Logo „Der Verplante“ (Krautkopf mit Krautfrisur, Kraut-Grün), groß und leicht gedreht rechts im Hero der Startseite
- `favicon.svg` – reduzierte Fassung des Logos (vier Blätter, Schielaugen, offener Mund), lesbar bis 16 px; auch im Header neben dem Namen
- `style.css`, `CNAME`

Quelle der Logos: NAS `projects/internal/gamestudio/logo/` (alle Varianten und Team-Krautköpfe als SVG, Entwurfsseite Runde 3).

## Lokal ansehen

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## Hosting

GitHub Pages (Branch `main`, Root), Custom Domain `krauthead.de`, DNS bei Strato. `krauthead.com` leitet per Strato-Weiterleitung auf `krauthead.de` um. Mail läuft über das Strato-Paket auf `krauthead.de` (`info@`, `support@`, …).
