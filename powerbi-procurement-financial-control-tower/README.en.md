# Procurement control tower

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#tour)

> **Tick your choices and see right away whether the year ends under budget.**

<a href="https://jeffersonkuku.github.io/?lang=en#tour"><img src="./images/apercu.gif" alt="Procurement control tower in motion" width="100%"></a>

## In 30 seconds

**The problem:** at this pace, the company goes €167,000 over budget. A classic chart shows it, but does not say what to do.

**The solution:** five views, one question each, with choices to tick or drag. A small 3D town follows every order, from the factory to the site.

**The result:** a plan ready to send, with the gain of each choice.

```mermaid
flowchart LR
    A["Orders and budget"] --> B["Where do we end the year?"]
    B["Where do we end the year?"] --> C["Choices to tick"]
    C["Choices to tick"] --> D["Plan ready to send"]
```

## The screens, one by one

### 1. Decide: where do we end the year?

<img src="./images/1-decider.webp" alt="Decide" width="100%">

**What you see.** The red line is what happens if we do nothing. The green line is what happens with the ticked choices.

**What you decide.** Buy better, postpone what can wait, claim back what was overcharged, group the small orders.

### 2. Budget: which site will overspend?

<img src="./images/2-budget.webp" alt="Budget" width="100%">

**What you see.** For each site: what is ordered, what is expected, and the budget (the white line).

**What you decide.** Drag the white line to move money from one site to another, or let the report balance it.

### 3. Purchases: who to buy from?

<img src="./images/3-achats.webp" alt="Purchases" width="100%">

**What you see.** The suppliers of each category, from cheapest to most expensive, with their reliability in colour.

**What you decide.** Choose a supplier, and place the small orders once a week instead of every day.

### 4. Suppliers: who to choose? And if a supplier stops?

<img src="./images/4-fournisseurs.webp" alt="Suppliers" width="100%">

**What you see.** Three sliders: price, lead time, reliability. The ranking changes with what matters most.

**What you decide.** Choose a supplier, and already know who would replace them.

### 5. Delays: what to do about each delay?

<img src="./images/5-retards.webp" alt="Delays" width="100%">

**What you see.** Each dot is an order. Left of the “Today” line, it is late.

**What you decide.** Wait, chase or switch supplier: the three options are compared in days and in euros.

### 6. My plan: what have we decided?

<img src="./images/6-mon-plan.webp" alt="My plan" width="100%">

**What you see.** All the choices, with their gain.

**What you decide.** Copy the plan and send it.

## How it is calculated

- **Expected year end**: what is already ordered, plus the remaining months at the usual pace.
- **Best supplier**: a score out of 100, based on price, lead time and reliability, according to the weight given to each.
- **Overcharged**: the invoice is higher than the order.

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
    Deliveries["Deliveries"]
    Invoices["Invoices"]
    Budget["Monthly budget"]
    Suppliers["Suppliers and offers"]
    Sites["Sites"]
    Deliveries --> Orders
    Invoices --> Orders
    Orders --> Suppliers
    Orders --> Sites
    Budget --> Sites
```

- **Page 1**: a visual custom-built for this report, in JavaScript and SVG, with a 3D scene. Click, drag, and everything recalculates.
- **Page 2**: the same figures with standard Power BI charts, to double-check.

## What was checked

14 queries run on the actual workbook, 14 relationships checked, 1,701 figures compared with a separate calculation: no gap.

The images and the video show the visual running in a browser, with the report’s data. The screens are in French.

## Private project

All data is made up. The report file is not shared: this page shows images, a video and explanations.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
