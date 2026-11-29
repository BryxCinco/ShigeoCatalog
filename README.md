# Shigeo Maritime Training

A single-page website concept for **Shigeo Maritime Training**, a fictional maritime training center in Manila. The look is inspired by Japanese ukiyo-e woodblock prints, done in a clean, modern, mostly white style.

**Live demo:** https://bryxcinco.github.io/ShigeoCatalog/

## Look and feel

- **Palette:** taken from an ukiyo-e print: indigo `#0b3f8f`, blue `#1f6fb2`, sky blue `#4f98c2`, sage `#c4cdc4` and coral red `#c05446`, set on white and washi off-white.
- **Type:** Shippori Mincho B1 for headings and Zen Kaku Gothic New for body text.
- **Motifs:**
  - an original crest logo with a great wave, a small boat and a red rising sun
  - a sakura branch and falling petals
  - seigaiha wave patterns
  - ships sailing in the background

## Features

- **Course catalogue:** 139 STCW and in-house courses in 12 labelled categories, each with a description, duration, schedule and price.
- **Course finder:** live search (name, code or description), category filters, an STCW / In-house switch and sorting.
- **Enquiry shortlist:** add courses, see an estimated total and send a pre-filled enquiry email.
- **Visit us:** embedded Google map with directions via Google Maps or Waze.
- **Responsive and accessible:** works on phones, tablets and desktops. Keyboard navigation, screen-reader labels and reduced-motion support are built in.

## Run locally

It's a static site with no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx http-server . -p 5173
```

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: markup, styles, scripts and course data |
| `logo.svg` | Shigeo Maritime Training crest, also used as the favicon |

## Notes

Shigeo Maritime Training is fictional. The address, phone number and email on the site are placeholders.
