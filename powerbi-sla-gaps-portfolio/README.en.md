# Deadlines and gaps

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#ecart)

> **Are we on time, and where are the gaps?**

<a href="https://jeffersonkuku.github.io/?lang=en#ecart"><img src="./images/apercu.gif" alt="Deadlines and gaps in motion" width="100%"></a>

## In 30 seconds

**The problem:** the average looks good: a normal request takes 4.5 days, for a limit of 10. Yet 146 requests go past that limit.

**The solution:** show the gap with the limit, then look for it by trade, by site, by team and by month. Open requests are always kept apart from finished ones.

**The result:** we know where to act: one single pair, Campus Nova with the Lumina team, is 15 points below target. And we see the cases about to go past the limit before it happens.

```mermaid
flowchart LR
    A["Request"] --> B["Arrive"]
    B["Arrive"] --> C["Restore service"]
    C["Restore service"] --> D["Gap with the limit"]
    D["Gap with the limit"] --> E["Action"]
```

## The screens, one by one

### 1. The result: is the target met?

<img src="./images/1-resultat.webp" alt="The result" width="100%">

**What you see.** Two times are measured: arriving on site, and restoring service. Last year in green, this year in blue, with the target line.

**What you decide.** Choose a trade: the whole report recalculates.

### 2. Durations: how far past the limit?

<img src="./images/2-durees.webp" alt="Durations" width="100%">

**What you see.** Left of the line, the requests ahead of time. On the right, the late ones. The median, the mean and “19 out of 20” are shown together.

**What you decide.** Zoom in on the delays, or click a reason to see its requests.

### 3. Sites and teams: where are the biggest gaps?

<img src="./images/3-sites.webp" alt="Sites and teams" width="100%">

**What you see.** One cell per site and team. The redder it is, the further from the target.

**What you decide.** Open a cell to see its history month by month, and add it to the plan.

### 4. Over time: is it passing, or does it last?

<img src="./images/4-temps.webp" alt="Over time" width="100%">

**What you see.** The share of requests finished before the limit, each month. Below, the median and the mean.

**What you decide.** Click a month: the report shows which site changed.

### 5. In progress: which cases will go past the limit?

<img src="./images/5-en-cours.webp" alt="In progress" width="100%">

**What you see.** Each dot is an open case. Past the line, it is overdue.

**What you decide.** Move time forward with the slider, then chase the right cases.

### 6. Preventive work: are the maintenance visits done?

<img src="./images/6-preventif.webp" alt="Preventive work" width="100%">

**What you see.** One square per visit: done on time, done late, missed or upcoming.

**What you decide.** Schedule the missed visits.

### 7. My plan: what have we decided?

<img src="./images/7-mon-plan.webp" alt="My plan" width="100%">

**What you see.** The cases to chase, the reviews to hold and the visits to schedule.

**What you decide.** Copy the plan and send it.

## How it is calculated

- **On time**: the actual time is less than or equal to the limit of the request.
- **19 out of 20**: the time it takes to finish 19 requests out of 20. A good average can hide a few very long requests.
- **Excess delays**: the delays above the number the target allows.
- **To check with the client**: a missing part, a quote or a locked door does not mean the delay is our fault.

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
    Limits["Time limits"]
    Sites["Sites"]
    Teams["Teams"]
    Trades["Trades"]
    Reasons["Reasons for delays"]
    Visits["Maintenance visits"]
    Requests --> Limits
    Requests --> Sites
    Requests --> Teams
    Requests --> Trades
    Visits --> Sites
    Visits --> Trades
```

- **Page 1**: a visual custom-built for this report, in JavaScript and SVG. Click, drag, and everything recalculates.
- **Page 2**: the same figures with standard Power BI charts, to double-check.

## What was checked

10 queries run on the actual workbook, 8 relationships checked, 6,361 figures compared with a separate calculation: no gap. 624 clicks tested.

The images and the video show the visual running in a browser, with the report’s data. The screens are in French.

## Private project

All data is made up. The report file is not shared: this page shows images, a video and explanations.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
