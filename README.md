# ⛽ Consumo Benzina

**A zero-database web app that tracks your car's fuel consumption and spending from a single JSON file.**

[![Publish to GitHub Pages](https://github.com/iAlias/ConsumoBenzina/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/iAlias/ConsumoBenzina/actions/workflows/deploy-pages.yml)
[![License](https://img.shields.io/github/license/iAlias/ConsumoBenzina)](LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/node-%3E%3D18-339933?logo=node.js&logoColor=white)](package.json)

🇮🇹 [Leggi in italiano](README.it.md)

Log the distance driven, the fuel economy in km/l and the price per litre for
each trip — the app works out everything else: litres consumed, money spent,
running statistics, and the month-by-month trend.

There is no database, no account and nothing to configure: the entire archive
is a single JSON file you can read, copy and edit by hand.

**Live demo:** <https://ialias.github.io/ConsumoBenzina/> — data is stored in
your own browser, nothing ever leaves your device.

![Dashboard screenshot showing on-board computer statistics, an efficiency scale and the monthly trend chart](docs/screenshot/dashboard.jpg)

---

## Contents

- [Features](#features)
- [Three ways to store your data](#three-ways-to-store-your-data)
- [Local version](#local-version)
- [Hosted version, with server-side storage](#hosted-version-with-server-side-storage)
- [Hosted version, without PHP](#hosted-version-without-php)
- [Export and import](#export-and-import)
- [How it works](#how-it-works)
- [Faster data entry](#faster-data-entry)
- [The data file](#the-data-file)
- [Tests](#tests)
- [Project structure](#project-structure)
- [License](#license)

---

## Features

- **Statistics at a glance** — total kilometres, distance-weighted average
  km/l, total spend, cost per kilometre, average fuel price.
- **Month-over-month comparison** — current month's spend and the percentage
  change against the previous one.
- **Monthly trend chart** — spend and average consumption over the last 12
  months, drawn in pure SVG: no charting library involved.
- **Time-range filter** — all trips, a single year, or a single month.
- **Fast entry** — km/l and price per litre are pre-filled from your last
  trip; a duplicate button repeats a habitual route with today's date.
- **Export / Import** — back up your archive and migrate it between the
  three variants below; the JSON format is identical everywhere.
- **Runs anywhere** — a local Node server, PHP hosting, or a purely static
  host (GitHub Pages included): same code, same formulas, one shared and
  tested calculation module.

## Three ways to store your data

There is no database: the archive is always a JSON file. Three variants share
all the code except the point where data is written.

| Variant | Where the data lives | How to build it |
|---|---|---|
| **Local** | `data.json` on your machine | `npm start` |
| **Hosted, with PHP** | `data.json` on the server, shared across all devices | `npm run build` |
| **Hosted, without PHP** | in the browser of whoever opens the page | `npm run build locale` |

## Local version

```bash
npm install     # first time only
npm start
```

Then open <http://localhost:3000>. Stop the server with `Ctrl+C` in the
terminal.

Data is stored in `data.json`: a single file you can copy, read and edit by
hand.

## Hosted version, with server-side storage

```bash
npm run build
```

Generates `dist/`. **Upload the contents of `dist/`** (not the folder
itself) to your hosting's public web root, usually `public_html` or `www`.

This variant requires **PHP** on the server — virtually every shared hosting
plan has it. Node is not required at runtime.

Right after uploading, open in your browser:

```
https://yoursite.example/path/api.php?diagnostica=1
```

It answers in one line whether the server can save data. If it reports it
cannot write, grant write permission to the folder from your hosting panel
(chmod 755).

Watch out for `.htaccess`: it's a hidden file and many FTP clients won't show
it until you enable hidden-file display. It exists to stop anyone from
downloading `data.json` directly by typing its address.

Data lives in `data.json` on the server: **the same archive from your
computer and your phone**. `data.json` is not part of the `dist/` folder —
PHP creates it on the first save.

**The page is public**: anyone who knows the address can view and edit the
trips. That's not a privacy concern (it's just fuel consumption data), but it
is a vandalism risk. A password can be added if you want one.

## Hosted version, without PHP

```bash
npm run build locale
```

Same thing, but without `api.php`: data is saved **in the browser of whoever
opens the page**. Your phone would show a different archive from your
computer, and clearing browsing data deletes the trips. Use this variant
only if your hosting doesn't run PHP.

This is the variant published automatically to GitHub Pages — see the
workflow in `.github/workflows/deploy-pages.yml`.

## Export and import

The buttons in the top-right corner work in every version. **Export**
downloads a JSON file identical to `data.json`; **Import** reloads one,
after reporting how many trips will be added and how many will be lost.

They're meant for backups and for moving the archive between variants: the
format is the same everywhere.

## How it works

For every trip the app computes:

```
litres = km / (km per litre)
spend  = litres × price per litre
```

Only the values you type in are stored. Litres and spend are always
recalculated, so correcting a trip updates everything without leaving stale
values behind.

The average km/l shown at the top is weighted by distance: a 500 km trip
counts more than a 20 km one.

## Faster data entry

Km/l and price per litre are pre-filled from your most recent trip, so
logging a new one is often just a matter of typing the distance. Pre-filled
fields have a dashed border to mark them as suggestions; they turn solid as
soon as you type into them.

For a route you repeat often, the **duplicate** button on its row reopens the
form with the same values and today's date.

## The data file

Same format across every variant:

```json
{
  "versione": 1,
  "viaggi": [
    {
      "id": "k3f9a2",
      "data": "2026-08-17",
      "descrizione": "Roma - Napoli",
      "km": 225,
      "kmPerLitro": 16.4,
      "prezzoLitro": 1.789
    }
  ]
}
```

In the local version, if `data.json` turns out to be unreadable the server
refuses to start and prints an error, **without overwriting the file**, so
the data stays recoverable.

## Tests

```bash
npm test
```

34 tests (`node --test`, no extra dependencies) covering formulas,
statistics and validation: `public/calcoli.js` and `public/dominio.js`.

## Project structure

```
server.js          REST API and static files (local version)
build.js           prepares dist/ for hosting
lib/archivio.js    reads and writes data.json
php/
  api.php          server-side archive: reads and writes data.json
  .htaccess        prevents direct download of data.json
public/
  calcoli.js       formulas and statistics — shared
  dominio.js       validation and response composition — shared
  dati.js          indicates where to save (rewritten by build.js in dist/)
  dati-rete.js     persistence through the Node server
  dati-php.js      persistence through api.php
  dati-locale.js   persistence in localStorage
  app.js           user interface
  index.html, stile.css
test/              tests for calcoli.js and dominio.js
```

`api.php` computes nothing: it only saves and re-reads data. Litres, spend
and statistics all live in `calcoli.js`, which runs in the page across all
three versions.

## Requirements

- **Node.js 18+** for the local version and for building the hosted variants
- **PHP** on the server, only for the "hosted, with server-side storage"
  variant
- No build step, framework or bundler is otherwise required — the front end
  is plain HTML, CSS and JavaScript

## Contributing

Issues and pull requests are welcome. Please keep `npm test` green and keep
the shared calculation logic in `public/calcoli.js` / `public/dominio.js` the
single source of truth for all three variants.

## License

Distributed under the [MIT](LICENSE) license.
