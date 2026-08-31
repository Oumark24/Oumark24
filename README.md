# Oumar Korodowou

High school student in the Bronx, NY — Manhattan Hunter Science High School, Class of 2029. I build web and Android apps, and I build sites for local businesses in my neighborhood.

Most of what I make starts from a problem I actually have: a schedule that has to fit around prayer times, habits I keep losing track of, a bakery down the block with no website.

## What I'm working on

**[Oumar Habits](https://github.com/Oumark24/Oumar-Habits)** — my largest project. An offline-first habit, focus, prayer, and school tracker, written as a web app and shipped inside an Android Kotlin/Compose WebView shell. All state lives in one `localStorage` blob and a cache-first service worker, so it works with no network. A JavaScript bridge exposes native notifications, and an optional Gemini API key upgrades the AI weekly review — when the key is missing it falls back to a local rule-based review instead of failing.

**Dawn Ledger** — a prayer-first evening scheduler for NYC. It pulls calculated Asr/Maghrib/Isha times from the AlAdhan API for an explicit New York date and coordinates, and it deliberately does *not* treat calculated times as the local masjid's iqamah times.

**Omni Live PWA** — a Next.js PWA that opens a direct Gemini Live WebSocket session from the phone: raw 16 kHz PCM mic chunks, 1 fps JPEG frames, and tool calls forwarded to an Android Tasker listener on `localhost`. No app server and no database — which also means the API key lives in browser storage, a tradeoff I document rather than hide.

**SnapTag** — a Next.js/React landing site for an NFC and QR digital business-card product.

## Projects

| Project | What it is |
|---|---|
| [Oumar Habits](https://github.com/Oumark24/Oumar-Habits) | Android + web habit/focus/prayer tracker, offline-first |
| [Climate Fair Share](https://github.com/Oumark24/Climate-Change-Project) | React + TypeScript research site on carbon taxes and emissions inequality, with an interactive revenue model |
| [KindNest](https://github.com/Oumark24/Kindnest-Project-) | Community project against elderly isolation, inspired by my grandfather |
| [Identity Blueprint](https://github.com/Oumark24/Oumar-Identity-Project) | My first repo — a school identity project, since rebuilt as a real static site |
| [BX Foundry](https://github.com/Oumark24/BX-Foundry-) | Dark-mode landing page for a Bronx subscription-box concept |

## Local business sites

Static sites I've built for real restaurants and bakeries around NYC — no backend, deployed on GitHub Pages, with menus, `localStorage` pickup carts, phone-based checkout, delivery-app handoffs, and `Restaurant`/`Bakery` JSON-LD for search results.

- [Macca Restaurant](https://github.com/Oumark24/Macca-test-run) — Yemeni restaurant, Morris Park Ave · [live](https://oumark24.github.io/Macca-test-run/)
- [Morris Park Bake Shop](https://github.com/Oumark24/Morris-Park-Bakery-Test) — custom cake inquiry form · [live](https://oumark24.github.io/Morris-Park-Bakery-Test/)
- [Bar Mario](https://github.com/Oumark24/Bar-Mario-Test-Run) — Red Hook bar and restaurant · [live](https://oumark24.github.io/Bar-Mario-Test-Run/)

## Tools I use

`HTML` `CSS` `JavaScript` `TypeScript` `React` `Next.js` `Tailwind` `Vite` `Kotlin` `Jetpack Compose` `Android WebView` `Service Workers` `REST APIs` `Git` `GitHub Actions` `GitHub Pages`

## Contact

- Email: thecodeglobe2@gmail.com
- GitHub: [@Oumark24](https://github.com/Oumark24)
