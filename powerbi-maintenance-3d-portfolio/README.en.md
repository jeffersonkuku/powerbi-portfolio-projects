# Buildings in 3D

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the full video (2 min 57)](https://jeffersonkuku.github.io/?lang=en#bat3d)

> **A Power BI maintenance report you can walk through in 3D, from the site down to the equipment.**

<a href="https://jeffersonkuku.github.io/?lang=en#bat3d"><img src="./images/apercu.gif" alt="The 3D view in motion" width="100%"></a>

## In 30 seconds

**The problem:** in a table, you cannot see where a piece of equipment is, or what depends on it.

**The solution:** show the buildings in 3D, place the requests in them, and link each unit to the ones it runs.

**The result:** you find the right place at a glance, and you know what stops before the breakdown even happens.

```mermaid
flowchart LR
    A["Site"] --> B["Building"]
    B["Building"] --> C["Room"]
    C["Room"] --> D["Unit"]
    D["Unit"] --> E["Decision"]
```

## The screens, one by one

### 1. All the sites

<img src="./images/01-sites.webp" alt="All the sites" width="100%">

Each label gives the number of requests for a site, and how many are still open. You know right away where to look.

### 2. One site

<img src="./images/02-site.webp" alt="One site" width="100%">

Each building takes the colour of its situation: blue, everything is done; orange, in progress; red, there is a delay.

### 3. One building

<img src="./images/03-batiment.webp" alt="One building" width="100%">

Floors take the same colour as their requests. You see which one needs help.

### 4. One room

<img src="./images/05-piece.webp" alt="One room" width="100%">

You step into the room as if you were there. The dots mark the equipment.

### 5. One unit

<img src="./images/06-appareil.webp" alt="One unit" width="100%">

Its health out of 100, its age, its requests month by month and its next visit.

### 6. What makes it run

<img src="./images/07-liens.webp" alt="What makes it run" width="100%">

The diagram goes back to the source. Here, one pump runs all the equipment in green.

### 7. What if it broke down?

<img src="./images/08-panne.webp" alt="What if it broke down?" width="100%">

Simulate the breakdown: what stops with it, who to call, and how long the repair takes.

### 8. Is everything all right?

<img src="./images/09-etat.webp" alt="Is everything all right?" width="100%">

A score out of 100 for each site, with the reasons just below.

### 9. The old one or the new one?

<img src="./images/10-ancien-nouveau.webp" alt="The old one or the new one?" width="100%">

Type in the values of the new unit. The report works out the difference in money, electricity and CO₂.

## How it is built

```mermaid
flowchart LR
    X["Excel files"] --> Q["Power Query"] --> M["Data model<br/>and DAX measures"]
    M --> G["23 pages:<br/>charts and lists"]
    M --> T["3D view"]
    G <--> T
```

The 3D is a custom-built visual. A click in a chart moves the 3D, and a click in the 3D updates the charts. The screens are in French.

## Private project

The sites, names, equipment and figures shown here are made up. The report file is not shared: this page only shows images and a video.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
