# AngkaNusa — Indonesia in Numbers

[![Competition](https://make.fun/badge/best-national-statistics-site-20261126-0539.svg)](https://make.fun/bounty/best-national-statistics-site-20261126-0539?utm_source=github&utm_medium=readme&utm_campaign=best-national-statistics-site-20261126-0539)
[![Rank](https://make.fun/badge/best-national-statistics-site-20261126-0539/donghua9711-oss/best-national-statistics-site-20261126-0539/rank.svg)](https://make.fun/bounty/best-national-statistics-site-20261126-0539/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-national-statistics-site-20261126-0539)
[![Reward](https://make.fun/badge/best-national-statistics-site-20261126-0539/donghua9711-oss/best-national-statistics-site-20261126-0539/reward.svg)](https://make.fun/bounty/best-national-statistics-site-20261126-0539?utm_source=github&utm_medium=readme&utm_campaign=best-national-statistics-site-20261126-0539)

An independent almanac of Indonesian national statistics, built as plain static
files with no build step and no network loads: six linked views (Overview,
People & Society, Economy, a searchable explorer of all 38 provinces, Then &
Now, and About & Sources), hand-rolled SVG charts, and every figure printed
with its source and year (BPS, the World Bank, the UN).

## Run it

```
node serve.ts            # serves app/ at http://localhost:8080
```

or open `app/index.html` through any static file server.

## Hand it in

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

copies `app/` and `screenshots/` to the output directory and writes
`dossier.json` with the kit's `buildDossier` (`vendor/makefun-frontend.ts`,
the kit's copy, unchanged).

## Layout

- `app/index.html` — the shell: header, navigation, footer
- `app/style.css` — the design system
- `app/data.js` — every figure, with its source and year
- `app/charts.js` — the SVG chart builders and the dot archipelago
- `app/views.js` — one render function per view, plus the explorer's wiring
- `app/main.js` — the hash router
- `screenshots/` — the four screenshots listed in `shots.json`
