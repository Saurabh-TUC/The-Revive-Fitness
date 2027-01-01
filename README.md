# The Revive Fitness – Gym Website

**Live Website:** [https://the-revive-fitness.cloud.run](https://the-revive-fitness.cloud.run)

Official website for **The Revive Fitness**, a unisex gym in Mango, Jamshedpur, Jharkhand, India.

A fast, mobile-friendly, single-page website built with plain HTML, CSS and JavaScript. No framework, no build step.

## Project structure

```
.
├── index.html      # The website (HTML, CSS and JS)
├── images/         # Gym photos (gym-1.jpg ... gym-15.jpg)
├── server.js       # Zero-dependency Node.js static server for Cloud Run
├── package.json    # Start script for Cloud Run
├── .gcloudignore   # Cloud Run source upload exclusions
└── README.md
```

## Run locally

Open `index.html` in any web browser, or run `npm start` to serve it at `http://localhost:8080`.

## Hosting

### Google Cloud Run (live)
The site is hosted on Google Cloud Run at [https://the-revive-fitness.cloud.run](https://the-revive-fitness.cloud.run) using `server.js` (serves `index.html`, `robots.txt`, `sitemap.xml`, and `images/*`).

### GitHub Pages
1. Keep `index.html` and the `images/` folder in the root of the `main` branch.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. The site goes live at `https://saurabh-tuc.github.io/The-Revive-Fitness/`.

## Contact

**The Revive Fitness** · Contact person: Santosh Kumar
Phone / WhatsApp: +91 74885 33823 · Email: sk7488533@gmail.com

© The Revive Fitness. All rights reserved.
