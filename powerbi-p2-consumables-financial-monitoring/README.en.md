# Purchasing and subcontracting

[🇫🇷 Français](./README.md) · 🇬🇧 English

[← All Power BI projects](../README.en.md) · [▶ Watch the video](https://jeffersonkuku.github.io/?lang=en#p2)

> **Pay, hold, call or renegotiate: every chart leads to a decision.**

<a href="https://jeffersonkuku.github.io/?lang=en#p2"><img src="./images/apercu.gif" alt="Purchasing and subcontracting in motion" width="100%"></a>

## In 30 seconds

**The problem:** 79 invoices are waiting, and some of them ask for more than the work done. At the same time, €372,000 of finished work has still not been invoiced.

**The solution:** for each order, compare what is done with what is invoiced. Then say who to call, and which contract to review before its deadline.

**The result:** 19 invoices to hold, 7 calls to recover 69% of the missing invoices, and €33,000 a year to save on contracts.

```mermaid
flowchart LR
    A["Order"] --> B["Work done"]
    B["Work done"] --> C["Invoice"]
    C["Invoice"] --> D["Pay or hold"]
```

## The screens, one by one

### 1. Pay: can this invoice be paid?

<img src="./images/1-payer.webp" alt="Pay" width="100%">

**What you see.** To the right, more work is done. Higher up, more has been invoiced. In red, we are being asked for too much.

**What you decide.** Set the accepted gap, then pay or hold. The report gives the right amount to ask for.

### 2. Year end: who to call to get the invoices?

<img src="./images/2-annee.webp" alt="Year end" width="100%">

**What you see.** Subcontractors, from the largest amount to the smallest. The curve adds up what we recover.

**What you decide.** Drag the line to choose how many calls to make. The list builds itself.

### 3. Contracts: which contract needs a decision, and by when?

<img src="./images/3-contrats.webp" alt="Contracts" width="100%">

**What you see.** The diamond is the notice deadline. On the right, the price and quality of each contract.

**What you decide.** Renew, negotiate or tender again, with the gain of each option.

### 4. My plan: what have we decided?

<img src="./images/4-mon-plan.webp" alt="My plan" width="100%">

**What you see.** The payments, the calls and the contracts.

**What you decide.** Copy the plan and send it.

## How it is calculated

- **To hold**: the invoiced share is higher than the share of work done, by more than the accepted gap (5 points by default).
- **Done, not invoiced**: ordered × progress, minus the invoices received, order by order.
- **Contract deadline**: the end of the contract minus the notice period.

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
    Invoices["Invoices"]
    Progress["Work progress"]
    Subcontractors["Subcontractors"]
    Contracts["Contracts"]
    Sites["Sites"]
    Invoices --> Orders
    Progress --> Orders
    Orders --> Subcontractors
    Orders --> Sites
    Contracts --> Subcontractors
```

- **Page 1**: a visual custom-built for this report, in JavaScript and SVG. Click, drag, and everything recalculates.
- **Page 2**: the same figures with standard Power BI charts, to double-check.

## What was checked

9 queries run on the actual workbook, 6 relationships checked, 430 figures compared with a separate calculation: no gap. 334 clicks tested.

The images and the video show the visual running in a browser, with the report’s data. The screens are in French.

## Private project

All data is made up. The report file is not shared: this page shows images, a video and explanations.

© 2026 Jefferson Mawapanga Saku. All rights reserved.
