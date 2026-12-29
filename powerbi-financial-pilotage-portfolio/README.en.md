# Financial tracking

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#fin)

> **Find the real reason behind a gap, then keep enough cash in the bank.**

<a href="https://jeffersonkuku.github.io/?lang=en#fin"><img src="./images/apercu.gif" alt="Financial tracking in motion" width="100%"></a>

## In 30 seconds

**The problem:** we have overspent by €150,000, and in five weeks the account goes into the red. We need to find out why, and what to postpone.

**The solution:** boxes to open one by one, down to the reason, and a calendar where you drag payments from one week to another.

**The result:** the lowest balance goes from −€45,400 to +€60,800, with no new loan, just by moving seven dates.

```mermaid
flowchart LR
    A["Total"] --> B["Site"]
    B["Site"] --> C["Cost line"]
    C["Cost line"] --> D["Reason"]
    D["Reason"] --> E["Decision"]
```

## The screens, one by one

### 1. The gap: where does the overspend come from?

<img src="./images/1-ecart.webp" alt="The gap" width="100%">

**What you see.** You open one box, then the next. The ribbon is as thick as the gap.

**What you decide.** Accept it, slow down until December, or take the money from a line that has too much.

### 2. The bank: will there be enough cash every week?

<img src="./images/2-banque.webp" alt="The bank" width="100%">

**What you see.** The bars show the cash in the bank over 13 weeks. The red line is the minimum to keep.

**What you decide.** Drag a payment to a later week, or ask a customer to pay sooner. The report can also look for the right dates.

### 3. What is stuck: which orders have been waiting too long?

<img src="./images/3-bloque.webp" alt="What is stuck" width="100%">

**What you see.** Each dot is an order. The higher it is, the longer it has been waiting.

**What you decide.** Set the normal waiting time, then chase the right person.

### 4. My plan: what have we decided?

<img src="./images/4-mon-plan.webp" alt="My plan" width="100%">

**What you see.** The budget, the payments and the reminders.

**What you decide.** Copy the plan and send it.

## How it is calculated

- **Expected year-end gap**: money already spent, plus the budget of the remaining months adjusted to the usual spending pace. A one-off expense is not repeated.
- **Cash in the bank**: opening balance, plus money in, minus money out, week by week.
- **Finding the right dates**: the report tries the possible moves, prefers our own payments to customers’ payments, and removes the moves that bring nothing.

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
    Expenses["Expenses"]
    Budget["Monthly budget"]
    Cash["Money in and out"]
    Orders["Open orders"]
    Steps["Steps and normal waiting time"]
    Sites["Sites"]
    Accounts["Cost lines"]
    Expenses --> Sites
    Expenses --> Accounts
    Budget --> Sites
    Budget --> Accounts
    Orders --> Steps
    Orders --> Sites
```

- **Page 1**: a visual custom-built for this report, in JavaScript and SVG. Click, drag, and everything recalculates.
- **Page 2**: the same figures with standard Power BI charts, to double-check.

## What was checked

10 queries run on the actual workbook, 8 relationships checked, 254 figures compared with a separate calculation: no gap. 231 clicks tested.

The images and the video show the visual running in a browser, with the report’s data. The screens are in French.

## Private project

All data is made up. The report file is not shared: this page shows images, a video and explanations.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
