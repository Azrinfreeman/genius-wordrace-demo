# Genius Word Race — Playable Demo

Play it here: <https://azrinfreeman.github.io/genius-wordrace-demo/>

An English board-race game for Years 1–3: 1–4 racers spin a colour wheel, move their cars
along a 30-tile track, and answer questions (choice, word building, sequencing, sorting)
with recorded British-English voice prompts. Built with vanilla JavaScript, Vite, GSAP,
and Capacitor; all progress is stored only in your browser.

## Privacy

This demo runs entirely in your browser. There is no account, no tracking, and no network
calls to any server — voice clips and question content are bundled with the page.
Settings, stars, and saved races live in your browser's `localStorage`/`IndexedDB` on this
device only. Clearing site data removes them.

## About this repository

Everything except this README, `.nojekyll`, `portfolio.json`, and `screenshots/` is
**generated build output** from a private source repository, produced by
`tools/publish-demo.mjs` in that repo. Please don't edit the game files here directly —
report issues against the portfolio site instead:

- Portfolio: <https://azrinfreeman.github.io/>
- To update this demo: rebuild in the source repo, then run `node tools/publish-demo.mjs`.

Questions are original drafts aligned to KSSR (Semakan 2017) Tahap I English. They are
not official KPM examination questions and should be reviewed by an English teacher
before classroom use.

## Running locally

Any static file server works, for example from this folder:

```sh
python -m http.server 8080
```

Then open <http://localhost:8080/>. The game is designed for landscape screens
(smartboards and tablets); in portrait it asks you to rotate the device.
