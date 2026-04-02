# DYCE — Digitaler Spielblock

Premium-Wuerfelspiel-App fuer das DYCE-Set. Laeuft als Progressive Web App (PWA) direkt im Browser — kein App Store, kein Download.

## App starten

👉 **[dyce-app.github.io/spielblock](https://dyce-app.github.io/spielblock)** *(nach Deploy)*

## Auf dem Handy installieren

**iPhone / iPad:**
1. App im Safari oeffnen
2. Teilen-Button (⬆) antippen
3. „Zum Home-Bildschirm" waehlen

**Android:**
1. App in Chrome oeffnen
2. Menue (⋮) antippen
3. „App installieren" waehlen

## Features

- 1–6 Spieler mit Namen
- Automatische Punkte-Berechnung (inkl. Bonus ab 63 Pkt.)
- Farbige Wuerfel-Vorschau nach jedem Wurf (gruen / orange / rot)
- **Streichen:** Kurz tippen → Modal, Lang halten → direkt streichen
- Passen-Button: Kategorie frei waehlbar streichen
- Spiele speichern & laden (IndexedDB/LocalStorage)
- Offline-faehig (Service Worker)
- DYCE-Branding: Himmelblau, Lato, schwarze Header

## GitHub Pages deployen

```bash
# 1. Repository erstellen auf github.com
# 2. Diesen Ordner hochladen
git init
git add .
git commit -m "DYCE Spielblock v1"
git branch -M main
git remote add origin https://github.com/DEIN-NAME/dyce-spielblock.git
git push -u origin main

# 3. In GitHub: Settings → Pages → Source: main / (root)
```

Die App ist dann unter `https://DEIN-NAME.github.io/dyce-spielblock/` erreichbar.

## Datei-Struktur

```
app/
├── index.html      ← Die komplette App (alles in einer Datei)
├── manifest.json   ← PWA-Manifest (Icon, Name, Theme)
├── sw.js           ← Service Worker (Offline-Cache)
├── icon-192.png    ← App-Icon 192×192
├── icon-512.png    ← App-Icon 512×512
├── .nojekyll       ← GitHub Pages: kein Jekyll-Build
└── README.md       ← Diese Datei
```

## Technologie

- Reines HTML/CSS/JavaScript — keine Frameworks, kein Build-Step
- Google Fonts (Lato) — werden gecacht nach erstem Laden
- localStorage fuer Spielstaende

---

**DYCE** — KLICK zum Oeffnen. KLATSCH zum Schliessen. 🎲
