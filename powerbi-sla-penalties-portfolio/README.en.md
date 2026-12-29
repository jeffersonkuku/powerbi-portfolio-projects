# Deadlines and penalties

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#sla)

> **Which request comes first, so that penalties stay as low as possible?**

<a href="https://jeffersonkuku.github.io/?lang=en#sla"><img src="./images/apercu.gif" alt="Deadlines and penalties in motion" width="100%"></a>

## In 30 seconds

**The problem:** 33 requests are waiting this morning, for 6 technicians. In order of arrival, 13 finish late and cost €2,400.

**The solution:** a schedule that rearranges itself, then three views to understand where the delays come from and what a shorter deadline costs.

**The result:** €245 in penalties instead of €2,400 that morning, and €8,540 avoided per year just by placing the teams better.

```mermaid
flowchart LR
    A["Open requests"] --> B["Order of work"]
    B["Order of work"] --> C["Teams and causes"]
    C["Teams and causes"] --> D["Price of the deadline"]
```

## The screens, one by one

### 1. This morning: which request comes first?

<img src="./images/1-matin.webp" alt="This morning" width="100%">

**What you see.** Each block is a request, each row a technician. In red, it will finish too late.

**What you decide.** Order of arrival, most urgent first, or the cheapest order. You can also add an extra technician and see if it pays off.

### 2. Teams: the right day, the right number of people?

<img src="./images/2-charge.webp" alt="Teams" width="100%">

**What you see.** Requests per technician, for each half-day. Monday morning overflows, Friday is quiet.

**What you decide.** Move technicians with − and +, without adding any.

### 3. Causes: where do the penalties come from?

<img src="./images/3-causes.webp" alt="Causes" width="100%">

**What you see.** The ribbons link each cause to the site that pays. The thicker the ribbon, the more it costs.

**What you decide.** Tick the actions that bring in more than they cost. The ribbon shrinks right away.

### 4. The contract: should we accept a shorter deadline?

<img src="./images/4-contrat.webp" alt="The contract" width="100%">

**What you see.** How long requests really take, and the contract line.

**What you decide.** Drag the line: the report gives the price to ask for before signing.

### 5. My plan: what have we decided?

<img src="./images/5-mon-plan.webp" alt="My plan" width="100%">

**What you see.** All the choices, with their effect over a year.

**What you decide.** Copy the plan and send it.

## How it is calculated

- **Penalty**: a fixed amount, plus an amount for each day of delay started, only if the delay is our fault.
- **Lowest penalties**: the report tries thousands of orders and keeps the best one found.
- **Effect of the teams**: the link between workload and delays is measured over 12 months, then applied to the new split.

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
    Requests["Requests"]
    Contract["Contract: deadline and penalty"]
    Slots["Half-days"]
    Sites["Sites"]
    Trades["Trades"]
    Actions["Possible actions"]
    Requests --> Contract
    Requests --> Slots
    Requests --> Sites
    Requests --> Trades
```

- **Page 1**: a visual custom-built for this report, in JavaScript and SVG. Click, drag, and everything recalculates.
- **Page 2**: the same figures with standard Power BI charts, to double-check.

## What was checked

9 queries run on the actual workbook, 5 relationships checked, 661 figures compared with a separate calculation: no gap. 266 clicks tested.

The images and the video show the visual running in a browser, with the report’s data. The screens are in French.

## Private project

All data is made up. The report file is not shared: this page shows images, a video and explanations.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
