<div align="center">

<img src="logo.png" width="200" alt="PlantGuard">

# PlantGuard

**Snap a leaf. Get a diagnosis and a cure.**

</div>

![PlantGuard](docs/screenshot.png)

## Overview

PlantGuard is a browser-based plant doctor. Upload or photograph an affected leaf
and Gemini Vision identifies the likely disease, explains the visual symptoms it
is reading, and returns a treatment plan — organic options first, chemical
intervention second, plus prevention advice.

Everything runs client-side: no backend, no upload server, no image ever leaves
the browser except in the call to Gemini.

## Features

- **Photo upload** — drag-and-drop, file picker, or live camera capture on mobile.
- **Client-side resize** — images are downscaled before sending, so large photos
  do not blow the request size or your data.
- **Gemini Vision diagnosis** — disease name, confidence, observed symptoms.
- **Treatment plan** — immediate action, organic remedy, prevention.
- **Dark anime UI** — the same visual language as CropWise, with falling petals.

## Tech Stack

| Layer | Choice |
| --- | --- |
| Markup | HTML5 |
| Styling | Hand-written CSS3 |
| Logic | Vanilla JavaScript (ES6+) |
| AI | Google Gemini Vision (`gemini-1.5-flash`) |

## Getting Started

```bash
git clone https://github.com/Issac-Moses/Plant-Guard.git
cd Plant-Guard
python -m http.server 8125
```

Open <http://127.0.0.1:8125>.

### API Key

Get a free key at [Google AI Studio](https://aistudio.google.com/app/apikey) and
set it in `app.js`:

```js
// app.js, near the top
const API_KEY = 'your-gemini-api-key';
```

Without a key the upload UI works, but analysis will fail.

> The key is used client-side and is therefore visible in the browser. Restrict
> it to your own domain in Google Cloud Console.

## Project Structure

```
Plant-Guard/
├── index.html      # Hero, upload card, result panel
├── styles.css      # Dark theme, petal animation
├── app.js          # Upload handling, Gemini call, result rendering
├── logo.png
├── banner.svg
└── docs/           # Screenshots
```

## License

MIT © Issac Moses D
