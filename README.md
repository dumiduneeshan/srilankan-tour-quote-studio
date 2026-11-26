# 🌴 Srilankan Tour Quote Studio

> **Single-page interactive Tour Quotation, Invoice & Itinerary Calculator** — built with pure HTML, CSS, and vanilla JavaScript on Bootstrap 5.

Tour Quote Studio lets travel agencies and independent tour operators build professional, print-ready quotations and invoices with a day-by-day itinerary — entirely in the browser. No backend, no build step, no dependencies beyond a couple of lightweight CDN libraries for export.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5.3-7952B3)](https://getbootstrap.com/)
[![Vanilla JS](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Architecture & How It Works](#-architecture--how-it-works)
  - [State Model](#state-model)
  - [Calculation Engine](#calculation-engine)
  - [Rendering Pipeline](#rendering-pipeline)
  - [Persistence](#persistence)
  - [Export System](#export-system)
- [Data Model Reference](#-data-model-reference)
- [Customization Guide](#-customization-guide)
- [Browser Support](#-browser-support)
- [Known Limitations](#-known-limitations)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgements](#-acknowledgements)

---

## 🔍 Overview

Tour Quote Studio is a **zero-dependency, client-side web application** that helps travel professionals generate:

- **Quotations** — with validity dates, terms, and conditions
- **Invoices** — with due dates, deposit tracking, and balance due
- **Day-by-day itineraries** — with auto-calculated calendar dates

Everything recalculates live, persists to `localStorage`, and exports to **PDF, PNG, and JPG** or prints cleanly to A4.

The entire app lives in **one self-contained `index.html` file** — copy it, open it, and it works. No npm, no bundler, no server required.

---

## ✨ Features

### Core
- 🧮 **Live recalculation** — every input change instantly updates subtotal, markup, discount, tax, grand total, deposit, and balance
- 🔄 **Quotation ⇄ Invoice mode toggle** — switches labels, reference fields, validity/due dates, and payment rows automatically
- 💾 **localStorage persistence** — accidental refreshes won't lose your work (debounced writes)
- 🎯 **Load Sample Tour** — populates a fully realistic 5-day Sri Lanka tour across every section in one click
- ♻️ **Reset / New Quote** — clears all data while preserving agency details

### Itinerary Builder
- ➕ Add, remove, reorder (move up/down) day cards
- 📅 Auto-calculated calendar dates based on trip start date
- ⚡ Quick "Generate N days" helper driven by the trip duration field
- 📝 Per-day fields: title/route, morning, afternoon, evening, overnight stay, meals included, and notes

### Document Preview
- 🖨️ Print-ready A4 document sheet rendered live
- 👁️ Toggle itinerary visibility for pricing-only documents
- 🎨 Colour-coded section accents (blue, teal, amber, indigo, purple, green) for fast visual scanning

### Export
- 📄 **PDF** via `jsPDF` + `html2canvas`
- 🖼️ **PNG / JPG** via `html2canvas`
- 🖨️ **Native print** via `window.print()` with dedicated `@media print` rules

### Robustness
- 🛡️ Safe numeric parsing — empty, negative, or non-numeric inputs default to `0` (never `NaN`)
- 📱 Fully responsive across mobile, tablet, and desktop
- 🌍 8 supported currencies (USD, EUR, GBP, LKR, SGD, AUD, INR, JPY) with proper symbols

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| **Markup** | HTML5 |
| **Styling** | CSS3 + Bootstrap 5.3 (CDN) |
| **Logic** | Vanilla JavaScript (ES2017+) |
| **PDF Export** | [jsPDF 2.5.1](https://github.com/parallax/jsPDF) (CDN) |
| **Image Export** | [html2canvas 1.4.1](https://html2canvas.hertzen.com/) (CDN) |
| **Persistence** | Web Storage API (`localStorage`) |

**No build tools. No frameworks. No npm install required.**

---

## 🚀 Getting Started

### Option 1 — Just open it
```bash
# Download or clone the repository
git clone https://github.com/<your-username>/tour-quote-studio.git
cd tour-quote-studio

# Open in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 2 — Serve locally (recommended for export testing)
Some browsers restrict certain features on `file://` URLs. Serve over HTTP:

```bash
# Python 3
python3 -m http.server 8000

# or Node.js (npx)
npx serve .
```

Then visit `http://localhost:8000`.

### First run
1. The app loads with a **fully populated sample tour** so you can immediately test calculations, mode switching, and exports.
2. Click **Reset / New Quote** to start from scratch (agency details are preserved).
3. Edit any field — the preview and green summary panel update live.

---

## 📁 Project Structure

The project ships as a **single `index.html` file** containing all markup, styles, and scripts. This was an intentional design decision for maximum portability — you can host it on any static file server, embed it in an iframe, or even email it as an attachment.

If you prefer a separated structure, the file is organised so you can split it cleanly:

```
tour-quote-studio/
├── index.html          # Everything (recommended)
│
│   ── OR split into: ──
├── index.html          # Markup only
├── styles.css          # Extracted from <style>
├── app.js              # Extracted from <script>
└── README.md
```

### Section layout inside the file

```
index.html
├── <head>
│   ├── Bootstrap 5 CDN
│   └── <style> — 9 numbered sections:
│       1. Theme tokens (CSS custom properties)
│       2. Navbar
│       3. Accent cards
│       4. Line item tables
│       5. Itinerary builder
│       6. Live summary panel
│       7. Preview sheet
│       8. Export / print rules
│       9. Responsive tweaks
├── <body>
│   ├── Navbar (mode toggle, sample, reset)
│   ├── Left column (editor)
│   │   ├── Agency & Client (blue)
│   │   ├── Trip & Document (blue)
│   │   ├── Accommodation & Transport (teal)
│   │   ├── Activities & Extras (amber)
│   │   ├── Itinerary builder (indigo)
│   │   └── Markup / Discount / Tax / Currency (purple)
│   └── Right column (output)
│       ├── Live Summary (green)
│       ├── Toolbar (exports + itinerary toggle)
│       └── #previewSheet (rendered document)
└── <script>
    ├── html2canvas + jsPDF CDN
    └── App logic — 9 numbered sections:
        1. Utilities
        2. State model + persistence
        3. Line-item group definitions
        4. Calculation engine
        5. Rendering
        6. Event wiring
        7. Sample data
        8. Export & print
        9. Boot
```

---

## 🏗 Architecture & How It Works

### State Model

The entire app is driven by **a single `state` object**:

```js
let state = {
  mode: 'quotation' | 'invoice',
  currency: 'USD' | 'EUR' | ...,
  agency:    { name, email, phone, address, website },
  client:    { name, email, phone, address },
  trip:      { title, destination, startDate, days },
  doc:       { quoteRef, invoiceNo, issueDate, validityDate, dueDate },
  accommodation: [ { desc, nights, rooms, rate } ],
  transport:     [ { desc, qty, rate } ],
  activities:    [ { desc, qty, rate } ],
  markupPct, discountType, discountValue, taxPct, deposit,
  itinerary: [ { title, morning, afternoon, evening, stay, meals, notes } ],
  showItinerary: true
};
```

All mutations go through one of two paths:

1. **`data-bind` attributes** on static inputs map to nested paths (e.g. `data-bind="agency.name"`) via `setPath()` / `getPath()`.
2. **`data-group` / `data-day` attributes** on dynamic inputs identify array items by index.

After every change, `updateUI()` runs — a single orchestrator that refreshes the summary, preview, and computed fields.

### Calculation Engine

All monetary math is centralised in one pure function:

```js
function calcTotals() {
  const acc = state.accommodation.reduce((s, it) => s + GROUPS.accommodation.calc(it), 0);
  const tra = state.transport.reduce((s, it) => s + GROUPS.transport.calc(it), 0);
  const act = state.activities.reduce((s, it) => s + GROUPS.activities.calc(it), 0);

  const subtotal    = acc + tra + act;
  const markup      = subtotal * num(state.markupPct) / 100;
  const afterMarkup = subtotal + markup;

  const discount = state.discountType === 'percent'
    ? afterMarkup * num(state.discountValue) / 100
    : Math.min(num(state.discountValue), afterMarkup);

  const taxable = Math.max(0, afterMarkup - discount);
  const tax     = taxable * num(state.taxPct) / 100;
  const grand   = taxable + tax;

  const deposit = Math.min(num(state.deposit), grand);
  const balance = Math.max(0, grand - deposit);

  return { acc, tra, act, subtotal, markup, afterMarkup,
           discount, taxable, tax, grand, deposit, balance };
}
```

**Formula:**

```
Subtotal    = Σ(accommodation) + Σ(transport) + Σ(activities)
AfterMarkup = Subtotal × (1 + markup% / 100)
Discount    = (percent) AfterMarkup × discount% / 100
              (amount)  min(discountValue, AfterMarkup)
Taxable     = max(0, AfterMarkup − Discount)
Tax         = Taxable × tax% / 100
Grand Total = Taxable + Tax
Balance Due = Grand Total − min(Deposit, Grand Total)   ← invoice mode only
```

The same `calcTotals()` output feeds **both** the green summary panel and the preview sheet, so they can never diverge.

### Rendering Pipeline

```
User input
    │
    ▼
Event handler (delegated at document level for dynamic elements)
    │
    ▼
state mutation
    │
    ▼
updateUI()
    ├── updateModeUI()       ─ toggle .quotation-only / .invoice-only classes
    ├── updateAmounts()      ─ patch <td> textContent only (keeps input focus)
    ├── updateDayDates()     ─ patch day-date spans only
    ├── renderSummary()      ─ rebuild green panel innerHTML
    ├── renderPreview()      ─ rebuild #previewSheet innerHTML
    └── saveState()          ─ debounced localStorage write
```

**Key optimisation:** during typing, only the computed amount cells (`updateAmounts`) and day-date labels (`updateDayDates`) are patched — the input elements themselves are never re-created. This preserves focus, caret position, and scroll.

The full `renderItinerary()` and `renderGroup()` rebuilds only fire on structural changes (add/remove/reorder).

### Persistence

- **Storage key:** `tourQuoteStudio.v1`
- **Writes:** debounced at 250 ms after the last `updateUI()`
- **Reads:** on boot; falls back to sample data if storage is empty, corrupt, or unavailable
- **`normalizeState()`** deep-merges the persisted object with `defaultState()` so an older or partial schema never produces `undefined` access errors

### Export System

The export pipeline hides all editing chrome before capture:

```js
async function captureSheet() {
  document.body.classList.add('exporting');   // hides .no-print
  window.scrollTo(0, 0);
  await new Promise(r => setTimeout(r, 60));   // let layout settle
  const canvas = await html2canvas(sheet, { scale: 2, backgroundColor: '#fff' });
  document.body.classList.remove('exporting');
  return canvas;
}
```

| Format | Implementation |
|---|---|
| **PNG / JPG** | `html2canvas` → `canvas.toDataURL(mime)` → download link |
| **PDF** | `html2canvas` → `jsPDF.addImage()` with multi-page slicing at A4 margins |
| **Print** | `window.print()` + `@media print` CSS that hides everything except `#previewSheet` |

The PDF exporter handles multi-page output by sliding the image up per page and re-adding it with negative offsets — ensuring a long itinerary doesn't get cut off.

---

## 📊 Data Model Reference

### Line Item Groups

Defined declaratively in the `GROUPS` object, so adding a new group is a single config entry:

```js
const GROUPS = {
  accommodation: {
    title: 'Accommodation',
    body: 'accBody',              // tbody id
    cols: [
      { key: 'desc',   type: 'text',   label: 'Description' },
      { key: 'nights', type: 'number', label: 'Nights',  min: 0 },
      { key: 'rooms',  type: 'number', label: 'Rooms',   min: 0 },
      { key: 'rate',   type: 'number', label: 'Rate',    min: 0, step: '0.01' }
    ],
    calc:   it => num(it.nights) * num(it.rooms) * num(it.rate),
    detail: it => `${num(it.nights)} night(s) × ${num(it.rooms)} room(s) × ${money(num(it.rate))}`
  },
  // transport, activities follow the same shape
};
```

Each group supplies:
- **`cols`** — drives the editor table columns
- **`calc(item)`** — returns the line amount
- **`detail(item)`** — returns a human-readable breakdown for the preview

### Itinerary Day

```js
{
  title:     "Colombo → Dambulla",   // Day title / route
  morning:   "Arrival at BIA...",
  afternoon: "Drive to Dambulla...",
  evening:   "Check in...",
  stay:      "Heritance Kandalama",  // Overnight accommodation
  meals:     "Breakfast, Dinner",
  notes:     "Early check-in requested."
}
```

Calendar dates are **not stored** — they are derived at render time:

```js
addDays(state.trip.startDate, dayIndex)
```

This keeps itinerary order and dates always consistent, even after reordering.

---

## 🎨 Customization Guide

### Change the default sample tour
Replace the object returned by `sampleState()` — that's the data shown on first run.

### Add a new line-item group
1. Add a key to `GROUPS` with `title`, `body`, `cols`, `calc`, and `detail`.
2. Add a `<tbody id="yourBody">` to the markup with a matching add button (`data-act="add-item" data-group="yourGroup"`).
3. Add an array to `defaultState()` and `normalizeState()`.
4. Register the group in the boot sequence:
   ```js
   ['accommodation','transport','activities','yourGroup'].forEach(renderGroup);
   ```

### Add a currency
Extend the `CURRENCIES` map and add an `<option>` to the currency `<select>`:

```js
CURRENCIES.THB = { symbol: '฿', code: 'THB' };
```

### Rebrand colours
All accents are CSS custom properties in `:root`:

```css
:root {
  --c-blue:   #0d6efd;
  --c-teal:   #0aa2c0;
  --c-amber:  #d97706;
  --c-indigo: #4f46e5;
  --c-purple: #6610f2;
  --c-green:  #198754;
}
```

### Change export scale (image quality)
In `captureSheet()`, adjust `scale: 2` — higher values produce sharper but larger files.

---

## 🌐 Browser Support

| Browser | Supported |
|---|---|
| Chrome / Edge | ✅ Latest 2 versions |
| Firefox | ✅ Latest 2 versions |
| Safari | ✅ 15+ |
| Mobile Safari (iOS) | ✅ 15+ |
| Chrome Android | ✅ Latest |

Requires `localStorage`, `canvas.toDataURL()`, and `Promise` — all universally available. `html2canvas` has a few [documented CSS limitations](https://html2canvas.hertzen.com/features) (notably no `backdrop-filter`, limited `filter`, and no CSS Grid gap inheritance in some cases); the preview styles avoid these.

---

## ⚠️ Known Limitations

- **`file://` exports may fail** — some browsers block canvas exports on local files due to CORS. Serve over HTTP for reliable PDF/PNG/JPG.
- **`localStorage` is per-origin and per-browser** — clearing site data wipes saved quotes.
- **No multi-quote management** — the app stores exactly one in-progress document at a time. Reset to start a new one.
- **Print CSS uses absolute positioning** — if a user has custom browser print CSS extensions, layout can shift. Standard browsers render correctly.
- **Currency is display-only** — no live exchange rates. Amounts are entered directly in the chosen currency.

---

## 🤝 Contributing

Contributions are welcome — this project exists to make life easier for small travel businesses worldwide.

1. **Fork** the repository
2. **Create a branch** — `git checkout -b feature/amazing-thing`
3. **Commit** — `git commit -m 'Add amazing thing'`
4. **Push** — `git push origin feature/amazing-thing`
5. **Open a Pull Request**

### Guidelines
- Keep the project **dependency-free** beyond the existing CDN libs
- Preserve the **single-file** architecture unless there's a strong reason to split
- Follow the existing **sectioned comment style** (9 numbered sections)
- Test exports in **at least Chrome and Firefox** before submitting
- Keep numeric handling **NaN-safe** via the existing `num()` helper

### Ideas for contribution
- 🗂️ Multi-quote save/load with a library view
- 🌐 i18n / localisation of labels
- 📧 "Email quote" via `mailto:` or mailto-link generator
- 🖋️ Custom agency logo upload (base64 embedded)
- 💱 Currency conversion helper
- 📆 `.ics` calendar export for the itinerary

---

## 📜 License

**Copyright © 2026 — Tour Quote Studio Contributors**

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.**

This program is distributed in the hope that it will be useful, but **WITHOUT ANY WARRANTY**; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.

> **In plain words:** you are free to use, study, share, and modify this software for any purpose — personal or commercial. If you distribute a modified version, it must also be released under the GPLv3 and include source. That's it. Go make the world a slightly better place. 🌍

[Full GPLv3 text →](https://www.gnu.org/licenses/gpl-3.0.txt)

---

## 🙏 Acknowledgements

- [Bootstrap](https://getbootstrap.com/) — the grid, cards, badges, and form components that make the UI fast to build
- [html2canvas](https://html2canvas.hertzen.com/) — reliable DOM-to-canvas capture
- [jsPDF](https://github.com/parallax/jsPDF) — client-side PDF generation
- The **GNU Project** — for a license that keeps software free for everyone
- Every small travel business that has to build these documents by hand in Word 💙

---

<div align="center">

**Built with ❤️ for the travel industry — free forever under GPLv3.**

⭐ If this saved you time, star the repo and share it with another operator.

</div>
