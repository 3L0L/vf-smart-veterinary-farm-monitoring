# VF – Smart Veterinary Farm Monitoring

A single-file, bilingual (English / Arabic) web app for following farm animals after surgery: manual or sensor readings, vital-sign trends against species reference ranges, green/orange/red alerts, and production indicators (milk yield, ADG, FCR).

It is one self-contained `index.html` file: no build step, no server, no dependencies, no tracking. Open it in a browser and it runs.

## What is inside

| View | What it does |
| --- | --- |
| Home | What the app is for, and the safety note that the AI layer is decision support only |
| Dashboard | Counts of animals and postoperative cases, normal / needs attention / critical, alert centre with acknowledge, production averages, audit trail |
| Animals | Card list with filters by species, purpose, status and pen |
| Add animal | Species, breed, sex, date of birth, weight, pen, responsible veterinarian, purpose, surgery and date, clinical history |
| Enter data | Manual entry (temperature, heart rate, respiratory rate, pain score) with observer and method, or a sensor mode that is clearly labelled as simulated |
| Animal detail | General information, AI-assisted severity with the measurements involved, possible explanations (not a diagnosis), recommended next checks, trend charts per parameter over 6 h / 24 h / 7 days, production panel, measurement history, print / save as PDF |

Arabic is a full second language, not a translation layer: the layout switches to right-to-left, and dates and numbers follow the locale. The language choice is remembered in the browser.

## Demo data

The four animals you see on first load are sample records with simulated sensor readings, marked **DEMO** everywhere they appear. Everything is stored in your own browser (`localStorage`); nothing is uploaded anywhere. Deleting the site data restores the demo set.

The sensor mode is integration-ready only in the sense that the UI and data model are in place. No hardware is connected, and every sensor value in the app is simulated and labelled as such.

## Clinical note

The app is a demonstration of a monitoring workflow, not a medical device. The reference ranges shown are general and must be confirmed clinically, and the AI-assisted analysis never confirms a diagnosis, prescribes medication or replaces a veterinarian.

## Licence

MIT. See [LICENSE](LICENSE).
