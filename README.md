# Yati Kumawat — Incoming-Call Portfolio
🔗 **Live site:** https://yatikumawat.vercel.app

A one-page, full-width portfolio for **Yati Kumawat**, Backend Engineer and SDE-I. Its signature element is an incoming phone call: the hero shows a "Yati's Portfolio is calling…" card that you can accept or decline (it fights back).

Built with plain HTML, CSS and a little vanilla JavaScript. No libraries, no build step.

## Features

- Incoming-call hero card with decline escalation, accept flow, live timer and captions
- Crossing marquee bands that speed up as you scroll
- Project grid with filters (FLIP animation), 3D tilt covers, custom cursor and a mini "calling" popup
- Experience timeline with animated markers and expandable responsibilities
- About section with a chat window you can ask questions
- "Slide to call" contact slider (mouse, touch and keyboard)
- Responsive layout (desktop to phone) and `prefers-reduced-motion` support

## Project structure

```
yati-portfolio/
├── index.html     # the whole site (HTML + CSS + JS)
├── vercel.json    # Vercel config (clean URLs, basic headers)
├── .gitignore
└── README.md
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Customise

All content lives in the `<script>` at the bottom of `index.html`:

| What | Where |
| --- | --- |
| Email | `EMAIL` constant |
| Projects | `PR` array |
| Experience | `XP` array |
| Chat questions and answers | `QA` array |

To use a profile photo, replace the `YK` text inside the `.av` avatar elements with an `<img>`.

## Deploy on Vercel (free)

1. Push this folder to a GitHub repository.
2. Go to [vercel.com](https://vercel.com), sign in with GitHub and choose **Add New → Project**.
3. Import the repository, keep the default settings and click **Deploy**.

Or with the CLI:

```bash
npm i -g vercel
vercel --prod
```

## Notes

- PayFlow is in development. Its features are planned, not completed.
- Metrics (400+ requests/sec, 400M+ records) refer to the Naam Dash production systems at Sarv.com.
- No project URLs are linked because none were supplied; projects open a details popup.

## Contact

yatikumawat7@gmail.com · Jaipur, India

For personal use only.
