# Energy 3D

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the full video (2 min 40)](https://jeffersonkuku.github.io/?lang=en#nrj)

> **A Power BI report to track, explain and cut the energy use of four sites, with a 3D view that shows what each chart says.**

<a href="https://jeffersonkuku.github.io/?lang=en#nrj"><img src="./images/apercu.gif" alt="Energy 3D in motion" width="100%"></a>

## In 30 seconds

**The problem:** a bill tells you how much you paid. It does not tell you which floor drifts, what runs at night, or where to start.

**The solution:** six pages, one question per page. Charts on the left, and on the right a 3D view that explains the same thing.

**The result:** you see the floor to check, the night base load, the distance to the contract commitment, and the action that saves the most.

```mermaid
flowchart LR
    A["How much?"] --> B["When?"]
    B --> C["Where does it go?"]
    C --> D["Is the target met?"]
    D --> E["What to do?"]
```

## The screens, one by one

### 1. In brief

<img src="./images/01-en-bref.webp" alt="In brief" width="100%">

The four sites over twelve months: electricity, heating, gas and water. Green means less energy; orange, a bit more. The reasons are just below: weather, breakdowns, actions.

### 2. One building, floor by floor

<img src="./images/02-batiment.webp" alt="One building, floor by floor" width="100%">

Click a building and the sub-meters speak: here, level 5 is up 7% while all the others are down.

### 3. Month by month

<img src="./images/03-mois-par-mois.webp" alt="Month by month" width="100%">

The actual month, the same month a year earlier, and the baseline corrected for the weather (degree days). In 3D, one cube is 20 MWh. Read it in MWh, in euros or in CO₂.

### 4. Hour by hour

<img src="./images/04-heure-par-heure.webp" alt="Hour by hour" width="100%">

The load curve of the week. At 3 a.m. nobody is there and 547 kW are still being drawn: that is the base load. 43% of the electricity is used outside working hours.

### 5. Where does it go?

<img src="./images/05-ou-ca-part.webp" alt="Where does it go?" width="100%">

The electrical diagram: the supply, the main switchboard, then each circuit. The bigger the pipe, the bigger the usage.

### 6. One use up close

<img src="./images/06-production-de-froid.webp" alt="One use up close" width="100%">

Cooling is 19% of the total and up 3%. Open the line to find the chillers, site by site.

### 7. The target

<img src="./images/07-objectif.webp" alt="The target" width="100%">

The contract asks for 5% less. In 3D, 5 cubes out of 100 must go: 4.8 are already gone.

### 8. What to do?

<img src="./images/08-quoi-faire.webp" alt="What to do?" width="100%">

The actions, sorted by yearly savings, with their cost and payback time. Quotes and breakdowns are placed on the buildings.

## How it is calculated

- **Corrected baseline**: the expected usage, adjusted with degree days. A mild winter does not count as a saving.
- **Base load**: the power still drawn at night, when everything is closed.
- **Outside working hours**: nights, weekends and public holidays.
- **Payback time**: the cost of the action divided by what it saves in a year.
- **Impossible reading**: it is set aside and flagged, never silently counted.

## How it is built

```mermaid
flowchart LR
    X["Meters, weather,<br/>actions, quotes, breakdowns"] --> Q["Power Query<br/>cleaning"] --> M["Data model<br/>and DAX measures"]
    M --> V["Custom visual<br/>6 pages"]
    V <--> T["3D view"]
```

- The model only loads what the screen needs, to stay smooth.
- SVG charts and a three.js 3D view, in a single Power BI visual made for this report. A click on one side updates the other.

The images and the video show the visual running in a browser, with the made-up data. The screens are in French.

## Private project

The sites, meters, prices and figures shown here are made up. The report file is not shared: this page only shows images and a video.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
