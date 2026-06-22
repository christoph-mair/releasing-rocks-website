# CLAUDE.md — Releasing Rocks Website

## Projektübersicht

Unternehmenswebsite von Christoph Mair / Releasing Rocks.
Ziel: KI-Transformationsberatung für Business Unit Leiter im Mittelstand positionieren.
Die Seite ersetzt eine bestehende WordPress-Seite auf releasing.rocks.

**Kernbotschaft:** KI ist da. Ihre Wirkung bleibt zufällig. Ich mache sie messbar.

---

## Tech Stack

- Reines HTML + Tailwind CSS (via CDN)
- Kein Build-Prozess, kein Framework
- Eine einzige Datei: index.html
- Tailwind CDN einbinden: `<script src="https://cdn.tailwindcss.com"></script>`
- Google Fonts einbinden: Lexend Deca + Kumbh Sans

---

## Seitenstruktur

Eine lange Scroll-Seite (wie theairetreat.com). Keine Unterseiten.
Navigation springt per Anker zu den Sektionen.

### Sektionen in dieser Reihenfolge:

1. `#hero` — Headline + Subheadline + CTA
2. `#problem` — Nicht/Sondern-Block
3. `#zielgruppen` — Business Unit Leiter / R&D-Leiter / Digitalisierungsverantwortliche
4. `#leistungen` — Produkt 1 + Produkt 2
5. `#ueber-mich` — Stationen + Ansatz + Prämissen
6. `#fallstudien` — KI im Vertrieb + bestehende Agile-Cases als Fundament
7. `#kontakt` — Calendly-Button + Mailto-Link

### Navigation (sticky header):
- Logo links
- Anker-Links rechts: Leistungen | Über mich | Fallstudien | Kontakt

---

## Design & Style

### Farben

| Variable | Hex | Verwendung |
|---|---|---|
| Primary Dark | #00373c | Header, Hero-BG, Überschriften |
| Accent | #00ffa1 | CTAs, Highlights, Hover-Effekte |
| Light BG | #f8f9fa | Seitenabschnitte (hell) |
| Gray | #939393 | Sekundärtext, Captions |
| Mid Teal | #4c7377 | Zwischenelemente, Borders |
| White | #ffffff | Karten, Kontrast-Sektionen |

### Typografie

- **Headlines (H1, H2, H3):** Lexend Deca, Bold
- **Fließtext:** Kumbh Sans, Regular
- **Beide Fonts:** Google Fonts CDN

### Design-Richtung

- Hell, clean, professionell — aber warm und menschlich
- Viel Weißraum, klare Typografie-Hierarchie
- Vorbilder: intrinsify.de (Struktur, Klarheit) + theairetreat.com (Scroll-Feeling)
- Kein Motivations-Guru-Gefühl, keine bunten Illustrationen
- Dezente Animationen beim Scrollen (fade-in)

### UI-Prinzipien

- Border-Radius: moderat (rounded-xl für Karten, rounded-full für Buttons)
- Schatten: subtil (shadow-sm bis shadow-md)
- Karten: weißer Hintergrund auf hellem BG, oder #00373c auf dunklem BG
- Trennlinien zwischen Sektionen: abwechselnd hell (#f8f9fa) und dunkel (#00373c)

---

## Inhalte

### Sprache & Ton
- Deutsch
- Du-Anrede durchgängig
- Analytisch-pragmatisch, direkt, bodenständig
- Konkrete Zahlen statt vage Aussagen
- Keine Emojis, keine Gedankenstriche, keine Buzzwords
- Kein Motivations-Guru, kein Berater-Schnösel

### Texte
Alle Website-Texte sind fertig ausformuliert im Dokument:
`d_Website-Ueberarbeitung_releasing-rocks.md`
→ Texte 1:1 übernehmen, nicht umformulieren.

### Bilder
- Professionelle Fotos von Christoph Mair vorhanden (hochauflösende JPGs)
- Platzhalter verwenden bis Bilder übergeben werden: graue Box mit Beschriftung
- Logo vorhanden (SVG + PNG mit transparentem Hintergrund)

---

## CTAs

### Primärer CTA: Calendly
```html
<a href="https://calendly.com/christoph-mair/produktivmeeting" target="_blank">
  Gespräch buchen
</a>
```
Button-Style: bg-[#00ffa1] text-[#00373c] font-bold, rounded-full, px-6 py-3

### Sekundärer CTA: Mailto
```html
<a href="mailto:christoph.mair@releasing.rocks">
  Schreib mir direkt
</a>
```
Style: Underline-Link in #00373c oder #00ffa1 je nach Hintergrund

---

## Was Claude NICHT tun soll

- Keine Unterseiten erstellen — alles bleibt auf index.html
- Keine Frameworks installieren (kein React, kein Vue, kein Astro)
- Keine externen JavaScript-Bibliotheken außer Tailwind CDN
- Keine Motivations-Rhetorik in Texten ("Bereit, dein Unternehmen zu rocken?" etc.)
- Agile-Sprache nicht prominent — nur als Fundament im Über-mich-Bereich
- Keine KI-Buzzwords ohne konkrete Substanz

---

## Offene Platzhalter (vor Go-live befüllen)

- [ ] E-Mail-Adresse einfügen → christoph.mair@releasing.rocks ✅
- [ ] Calendly-Link einfügen → https://calendly.com/christoph-mair/produktivmeeting ✅
- [ ] Fotos von Christoph Mair einfügen
- [ ] Logo-Datei einfügen
- [ ] Unternehmensname in Fallstudie: absichtlich anonym lassen
