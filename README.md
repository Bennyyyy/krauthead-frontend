# Website – Krauthead Entertainment

Website des Indie-Game-Labels Krauthead Entertainment unter https://krauthead.de. Statisches HTML/CSS ohne Build-Schritt, ohne JavaScript, ohne externe Abhängigkeiten (keine Cookies, kein Tracking). Aufbau angelehnt an die gamesKN-Website (`../../games-kn-website/`).

Texte werden im career-Repo gepflegt (`career/60-website/krauthead/`); Hintergrund zum Label: `company-knowlage/60-ventures/krauthead.md`.

## Struktur

- `index.html` – One-Pager Englisch: Hero, Spiele (Big Cheese, Hungry Chicks), Kontakt
- `de/index.html` – derselbe One-Pager auf Deutsch
- `impressum.html` – Impressum (deutsch, aus beiden Sprachen verlinkt)
- `privacy.html`, `de/datenschutz.html` – Datenschutzerklärung der Website (EN/DE)
- `big-cheese/privacy.html` – Datenschutzerklärung (Englisch) für Big Cheese: Lactose Survivor, im Spiel und auf Steam verlinkt
- `images/` – Kartenbilder der Spiele (920x430)
- `fonts/` – Rubik 700/800 (SIL OFL 1.1), selbst gehostet
- `style.css`, `favicon.svg`, `CNAME`

## Lokal ansehen

```sh
python3 -m http.server 8000
# http://localhost:8000
```

## Hosting

GitHub Pages (Branch `main`, Root), Custom Domain `krauthead.de`, DNS bei Strato. `krauthead.com` leitet per Strato-Weiterleitung auf `krauthead.de` um. Mail läuft über das Strato-Paket auf `krauthead.de` (`info@`, `support@`, …).
