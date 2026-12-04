<a href="https://shazmoghaddam.github.io/bingo-maths/"><img src="assets/readme/banner.png" alt="Bingo Maths! Times tables bingo for ages 5 to 11. Free on Google Play and in your browser." width="100%"></a>

[![Check](https://github.com/ShazMoghaddam/bingo-maths/actions/workflows/check.yml/badge.svg)](https://github.com/ShazMoghaddam/bingo-maths/actions/workflows/check.yml)
[![Licence: MIT](https://img.shields.io/badge/licence-MIT-38bdf8)](LICENSE)
[![Google Play](https://img.shields.io/badge/Google_Play-free-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.ShazMoghaddam.bingomaths)
[![Play in browser](https://img.shields.io/badge/play-in_browser-8b5cf6)](https://shazmoghaddam.github.io/bingo-maths/)

# Bingo Maths!

A times tables bingo game for children aged 5 to 11. A question is read out, the player taps the answer on their bingo card, and a full line wins. It's free, with no ads, no in-app purchases and no data collected.

<a href="https://play.google.com/store/apps/details?id=com.ShazMoghaddam.bingomaths"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80"></a>

**[Play in your browser →](https://shazmoghaddam.github.io/bingo-maths/)**

## Features

- **Times tables 2× to 10×**, one at a time or mixed
- **Easy, Medium and Hard** difficulty
- **Timed mode** for extra challenge, and a **2-player mode** to play together
- **Questions read aloud**, so younger players can join in
- **12 achievement badges** to earn, plus score, streak and personal best
- Sound effects and a confetti celebration on every BINGO
- **Works offline** after the first visit, and installs like an app

## How to play

1. Pick a times table (or Mixed) and a difficulty.
2. Listen to or read the question, for example `7 × 8`.
3. Tap the answer on your card. Correct answers are marked off.
4. Complete a row, column or diagonal to shout BINGO!

## How it's built

One HTML file with no build step and no dependencies. It's a Progressive Web App (PWA), packaged for Google Play with [PWABuilder](https://www.pwabuilder.com/).

| File | What it does |
| --- | --- |
| `index.html` | The whole game: layout, styles and logic |
| `manifest.json` | App name, colours and icons for installing |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/` | App icons from 36 to 512 px |
| `privacy.html` | Privacy policy, linked from the Play Store listing |
| `store/` | Google Play feature graphic |

- **Speech:** the browser's built-in speech synthesis reads questions aloud.
- **Sound:** effects are generated with the Web Audio API, so there are no audio files to download.
- **Progress:** scores and badges are saved in `localStorage` on the player's device only.

## Run it locally

The service worker needs a local server, so `index.html` won't fully work if you open it straight from disk.

```bash
git clone https://github.com/ShazMoghaddam/bingo-maths.git
cd bingo-maths
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

**Releasing an update:** change `CACHE_NAME` in `sw.js` (for example `bingo-maths-v3`) so returning players get the new version instead of the cached one.

## Privacy

Bingo Maths! collects nothing. There are no accounts, analytics, ads or tracking, and progress never leaves the device. See the [privacy policy](https://shazmoghaddam.github.io/bingo-maths/privacy.html).

## Licence

[MIT](LICENSE). See [CHANGELOG.md](CHANGELOG.md) for what's changed.

---

Created by **Shaz Moghaddam** · London\
[Website](https://shazmoghaddam.github.io/) · [LinkedIn](https://www.linkedin.com/in/shazmoghaddam/)
