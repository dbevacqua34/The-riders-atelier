# The Riders Atelier Switzerland – Projektdokumentation

## Was ist dieses Projekt?

Website für **The Riders Atelier Switzerland** – ein Custom-Motorradequipment-Business.
Der Besitzer nimmt Kundenanfragen entgegen und gestaltet massgeschneiderte Motorradanzüge (1- & 2-Teiler), Stiefel und Handschuhe. Kunden wählen Design und Material, werden beim Schneider ausgemessen, und die Bestellung geht dann zu **Meracioussports** (Produktionspartner im Ausland).

---

## Aktueller Stand

### Erledigt
- `index.html` erstellt (Single-Page-Website, vollständig funktionsfähig)

### Was in `index.html` enthalten ist

| Sektion | Inhalt |
|---|---|
| Navbar | Logo, Nav-Links, Sprachumschalter (DE/EN/FR/IT), Hamburger-Menü |
| Hero | Vollbild, Logo-Bild, Tagline, 2 CTAs |
| Angebot | 4 Karten: 1-Teiler, 2-Teiler, Stiefel, Handschuhe |
| Ablauf | 4 Schritte: Beratung → Design → Schneider → Meracioussports |
| Konfigurator | 4-stufiges Formular (Produkt, Leder, Design+Farben+Foto-Upload, Kontakt) |
| Showroom | Platzhalter „Bald verfügbar" |
| Kontakt | Preis auf Anfrage, Instagram-Button, Link zum Konfigurator |
| Footer | Icon-Logo + Meracioussports-Hinweis |

### Sprachen
Vollständig übersetzt in **Deutsch (Standard), Englisch, Französisch, Italienisch**.
Umschaltung per JS-Objekt `i18n` in der HTML-Datei – alle Texte via `data-i18n` Attribute.

---

## Design-System

| Variable | Wert | Verwendung |
|---|---|---|
| `--bg` | `#0E0903` | Haupt-Hintergrund |
| `--bg2` | `#181209` | Karten-Hintergrund |
| `--bg3` | `#221A0C` | Aktive Elemente |
| `--gold` | `#8B7A50` | Brand-Farbe (direkt vom Logo) |
| `--gold-lt` | `#B09A68` | Gold hell (Hover, Überschriften) |
| `--gold-dk` | `#5A4E35` | Gold dunkel (Borders, Muted) |
| `--text` | `#F0E8D8` | Haupttext |
| `--text-m` | `#9A8C74` | Sekundärtext |

**Schriften:** Bodoni Moda (Überschriften) + Jost (Fliesstext) via Google Fonts

---

## Logo-Dateien

Alle Logos liegen im Ordner `Logo/`. Die wichtigsten für die Website:

| Verwendung | Pfad |
|---|---|
| Hero (dunkler BG) | `Logo/black_background/full/color1-white_logo_dark_background.png` |
| Navbar / Footer Icon | `Logo/transparent_background/color1/icon/color1_icon_transparent_background.png` |
| Transparente Variante | `Logo/transparent_background/color1/full/color1_logo_transparent_background.png` |

---

## Offene TODOs

### Sofort umsetzbar sobald bekannt
- [ ] **E-Mail-Adresse** eintragen – in `index.html` Zeile suchen nach `CONTACT_EMAIL`:
  ```js
  const CONTACT_EMAIL = 'info@theriders-atelier.ch'; // ← hier ersetzen
  ```
- [ ] **Instagram-URL** eintragen – im `#contact`-Bereich, `href="https://www.instagram.com"` anpassen

### Später
- [ ] **Showroom** befüllen – wenn erste Produkte verkauft wurden, Bilder-Grid in `#showroom` einbauen
- [ ] **Hosting** – Website auf einen Server / Dienst deployen (z.B. Netlify, GitHub Pages, eigene Domain)
- [ ] **Domain** – z.B. `theriders-atelier.ch` registrieren
- [ ] **Formular-Backend** – optional: statt `mailto:` einen echten Formular-Dienst (z.B. Formspree, EmailJS) einbinden, damit Foto-Anhänge direkt gesendet werden können
- [ ] **SEO** – Meta-Tags, OG-Tags, Favicon hinzufügen
- [ ] **Favicon** – Logo als `.ico` / `.png` exportieren und in `<head>` einbinden

---

## Dateistruktur

```
The riders atelier Website/
├── index.html          ← Haupt-Website (Single Page)
├── CLAUDE.md           ← Diese Datei
└── Logo/
    ├── black_background/
    │   ├── full/       ← Logo auf schwarzem BG (PNG)
    │   ├── icon/       ← Nur Icon auf schwarzem BG (PNG)
    │   └── text/       ← Nur Text auf schwarzem BG (PNG)
    ├── transparent_background/
    │   ├── base/       ← Basis-Farbe transparent
    │   ├── black/      ← Schwarz transparent
    │   └── color1/     ← Brand-Gold transparent ← hauptsächlich verwendet
    └── printing_different_colors/
        └── ...         ← EPS/PDF für Druckerei
```

---

## Technische Details

- **Pure HTML/CSS/JS** – keine Frameworks, keine Build-Tools nötig
- **Kein Backend** – Formular öffnet E-Mail-Client via `mailto:`
- **Responsive** – getestet für 375px, 768px, 1024px, 1440px
- **Animationen** – Intersection Observer für Fade-in, `prefers-reduced-motion` respektiert
- **Barrierefreiheit** – ARIA-Labels, Keyboard-Navigation, Fokus-Zustände vorhanden
