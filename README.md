# 📊 Project Priority Matrix — Data-Driven Prioritization Framework

A bubble-chart prioritization model that scores a portfolio of 8 candidate projects on **Feasibility**, **Impact**, and **Size**, then maps them onto a priority matrix to guide "what to build next" decisions.

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Tool](https://img.shields.io/badge/tool-Excel-217346)
![Type](https://img.shields.io/badge/type-Data%20Visualization-blue)

---

## 🎯 Objective

Stakeholders often face a backlog of competing project ideas with no consistent way to compare them. This project builds a **repeatable scoring framework** that converts subjective judgment calls (should we do this now, later, or not at all?) into an objective, visual decision tool — a technique borrowed from product and portfolio management and applied here as a general-purpose analytics exercise.

## 🧮 Methodology

Each of the 8 projects was rated on a 1–10 scale across three criteria:

| Criteria | What it measures | Chart axis |
|---|---|---|
| **Feasibility** | How easy/practical the project is to execute | X-axis |
| **Impact** | The expected business/strategic value | Y-axis |
| **Size** | Relative effort/scope of the project | Bubble size |

These scores were plotted as a **bubble chart**, split into four quadrants:

- 🟦 **Major Projects** *(High Impact, Low–Medium Feasibility)* — strategically important but harder to execute
- 🟩 **Quick Wins** *(High Impact, High Feasibility)* — top priority, do these first
- 🟨 **Nice to Have** *(Low Impact, High Feasibility)* — easy but low-value
- ⬜ **May Be Later** *(Low Impact, Low Feasibility)* — deprioritize

## 📈 Raw Scoring Data

| Criteria | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 |
|---|---|---|---|---|---|---|---|---|
| Feasibility | 5 | 3 | 7 | 6 | 3 | 7 | 9 | 6 |
| Impact | 7 | 9 | 6 | 2 | 1 | 5 | 9 | 1 |
| Size | 6 | 4 | 3 | 7 | 6 | 3 | 4 | 2 |

## 🔍 Key Insights

- **Project 7** scores highest on both feasibility (9) and impact (9) — the clearest top priority in the portfolio.
- **Project 2** has the second-highest impact (9) but low feasibility (3), placing it firmly in the "Major Projects" bucket — high strategic value that will require more effort or resourcing to unlock.
- **Project 4** and **Project 8** combine low impact (2 and 1) with moderate-to-high feasibility, marking them as "Nice to Have" — easy to ship, but not high-value.
- **Project 5** is the weakest candidate overall, with the lowest feasibility (3) and lowest impact (1), landing it in "May Be Later."
- Projects 1, 3, and 6 cluster in the mid-range, representing balanced but non-urgent opportunities worth revisiting once top-quadrant projects are underway.

## 🛠️ Tools Used

- **Microsoft Excel** — scoring table, bubble chart, quadrant layout

## 🚀 How to Use

1. Open `Project_Priority_Matrix.xlsx`
2. Update the Feasibility, Impact, and Size scores for your own project list
3. The bubble chart updates automatically, repositioning each project across the four priority quadrants
