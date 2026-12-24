# Youssef & Malak — Wedding Invitation Website

An original, minimal, editorial wedding invitation website designed for an Egyptian wedding celebration in Cairo (**1 February 2027**). Built with semantic HTML, modular CSS, and vanilla JavaScript—zero build step required.

## Highlights

- **Luxury Editorial Aesthetic**: Warm ivory cotton-rag background, champagne gold accents, subtle dark espresso interlude, fine Egyptian geometric line motifs, and bespoke botanical & courtyard illustrations.
- **Arabic-First Bilingual Experience (عربي / EN)**: Opens natively in **Arabic (RTL)** using *Amiri* & *Tajawal*, with a live toggle to switch cleanly to **English (LTR)** using *Cormorant Garamond* & *Montserrat*.
- **Opening Cover Experience**: Full-viewport letterpress cover screen with a monogram seal and smooth vellum lift transition.
- **Subtle Music Player**: Minimal play/pause control configured for `assets/audio/alf-leila-wa-leila.mp3` with gentle volume fade-in. Automatically stays hidden if the audio file is absent—no upload or download prompts are shown to visitors.
- **Cairo Countdown Timer**: Real-time countdown locked to Cairo time (`UTC+2`, **1 February 2027, 7:00 PM EET**) with one-click `.ics` calendar export.
- **Evening Schedule, Venue & Guest Guide**: Timeline of the night, arch-framed Cairo courtyard illustration, copyable venue address with toast confirmation, Google Maps link, dress-code palette swatches, and guest notes.
- **Interactive RSVP**: Tactile attendance selector, dynamic guest count and dietary preferences, graceful inline validation, `localStorage` persistence, and an animated personalized confirmation card.
- **Accessible & Mobile-First**: Respects `prefers-reduced-motion`, full keyboard focus rings, ARIA labels, and responsive spacing from small phones to widescreen displays.

## Project Structure

```text
youssef-malak-wedding/
├── index.html
├── README.md
├── assets/
│   ├── audio/
│   │   └── README.md             # Drop licensed alf-leila-wa-leila.mp3 here
│   └── images/
│       ├── cairo-arch-fallback.svg # Built-in minimalist Cairo archway illustration
│       ├── cairo-courtyard.jpg     # Optional watercolor Cairo courtyard illustration
│       ├── jasmine-botanical.jpg   # Optional jasmine botanical accent
│       └── favicon.svg
├── css/
│   ├── tokens.css                # Design tokens (color, type, spacing, motion)
│   ├── base.css                  # Reset, typography, paper texture, RTL rules
│   ├── sections.css              # Every editorial section & component style
│   └── responsive.css            # Mobile-first breakpoints
└── js/
    ├── config.js                 # Edit couple details, venue, schedule & text here
    ├── i18n.js                   # English (LTR) ↔ Arabic (RTL) switching engine
    ├── audio.js                  # Play/pause controller (auto-hides if file missing)
    ├── countdown.js              # Live Cairo timezone countdown & .ics generator
    ├── rsvp.js                   # RSVP validation, confirmation card & persistence
    └── main.js                   # Opening reveal, scroll reveals, nav & toast
```

## Running Locally

You can open `index.html` directly in any modern browser, or serve the folder locally for best audio/font performance:

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node
npx serve .
```

Then visit `http://localhost:8000`.

## Customizing Details

All wedding details—including couple names, date, Cairo venue name, street address, Google Maps link, schedule items, dress code swatches, bilingual text, and audio filename—are centralized in **`js/config.js`** so you can personalize the entire invitation in one place.

> **Note on Venue Placeholder**: The venue details currently use *The Pavilion Courtyard, Zamalek, Cairo* as a refined editable placeholder. Update `venue` inside `js/config.js` with your exact venue name, address, and map link.

## Adding the Music

No copyrighted music is included. Place your own licensed audio file at:

```text
assets/audio/alf-leila-wa-leila.mp3
```

If the file is present, the minimal play/pause button appears automatically. If it is missing, the music controls remain gracefully hidden from visitors.
