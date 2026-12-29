# Consumables budget

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#bud)

> **The budget is a tank: see the day it runs dry.**

<a href="https://jeffersonkuku.github.io/?lang=en#bud"><img src="./images/apercu.gif" alt="Consumables budget in motion" width="100%"></a>

## In 30 seconds

**The problem:** at the current pace, the budget for bulbs, gloves and paint runs out on 16 November. Meanwhile, €13,379 is asleep in the storeroom.

**The solution:** taps to open or close, a storeroom where you see what is idle and what will run out, and a calendar that shows the odd orders.

**The result:** the budget lasts until December, and the four items about to run out are ordered in time.

```mermaid
flowchart LR
    A["Budget left"] --> B["Buying pace"]
    B["Buying pace"] --> C["Useful stock"]
    C["Useful stock"] --> D["Budget kept"]
```

## The screens, one by one

### 1. The tank: when will the budget run out?

<img src="./images/1-reservoir.webp" alt="The tank" width="100%">

**What you see.** The level of the tank, the slope of the spending, and the drop that marks the day nothing is left.

**What you decide.** Drag the drop towards December, or close the taps one by one. The black line shows what is really used.

### 2. The storeroom: what is idle, what will run out?

<img src="./images/2-stock.webp" alt="The storeroom" width="100%">

**What you see.** The weeks of stock for each item. Orange: too much. Red: it will run out before the delivery.

**What you decide.** Set the stock you want, stop buying what is idle, order what is missing.

### 3. The year: which orders look odd?

<img src="./images/3-annee.webp" alt="The year" width="100%">

**What you see.** One square per day, darker when more is spent. Orange frame: an unusual order.

**What you decide.** Say “Normal” or “Ask”.

### 4. My plan: what have we decided?

<img src="./images/4-mon-plan.webp" alt="My plan" width="100%">

**What you see.** The cuts, the orders and the questions to ask.

**What you decide.** Copy the plan and send it.

## How it is calculated

- **Day the budget runs out**: what is left, divided by the pace of the last 12 weeks, without the unusual orders.
- **Weeks of stock**: quantity in the storeroom ÷ quantity used per week.
- **Unusual order**: three times larger than usual, placed twice within 3 days, or placed on a weekend.

In the report, a **?** button explains each calculation in plain words.

## How it is built

```mermaid
flowchart LR
    X["Excel workbook"] --> Q["Power Query<br/>cleaning"] --> M["Data model<br/>and DAX measures"]
    M --> V["Page 1<br/>interactive visual"]
    M --> C["Page 2<br/>Check the figures"]
```

The tables and their relationships:

```mermaid
flowchart LR
    Orders["Orders"]
    Usage["Weekly usage"]
    Items["Items and stock"]
    Categories["Categories"]
    Budget["Yearly budget"]
    Sites["Sites"]
    Orders --> Items
    Usage --> Items
    Items --> Categories
    Budget --> Categories
    Orders --> Sites
    Budget --> Sites
```

- **Page 1**: a visual custom-built for this report, in JavaScript and SVG. Click, drag, and everything recalculates.
- **Page 2**: the same figures with standard Power BI charts, to double-check.

## What was checked

9 queries run on the actual workbook, 8 relationships checked, 571 figures compared with a separate calculation: no gap. 229 clicks tested.

The images and the video show the visual running in a browser, with the report’s data. The screens are in French.

## Private project

All data is made up. The report file is not shared: this page shows images, a video and explanations.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
