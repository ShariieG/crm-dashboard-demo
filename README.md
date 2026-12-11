# CRM Dashboard demo

**A 12-page Power BI dashboard for a student-support CRM team, rebuilt as an interactive web demo.**

> 🔒 **All data in this repository is made up.** Every school, manager, team member, student and number is generated in your browser when the page opens. No real organisation data, names or system exports are included. The real report runs inside the organisation's Power BI tenant.

**Live demo:** https://shariieg.github.io/crm-dashboard-demo/

![Email tracking page](https://github.com/user-attachments/assets/be20a8c5-a8cb-4052-bf51-c6650dd5031b)

---

## Contents

1. [Why I built it](#why-i-built-it)
2. [Who it is for](#who-it-is-for)
3. [What each page answers](#what-each-page-answers)
4. [Design principles](#design-principles)
5. [How it was made](#how-it-was-made)
6. [Custom visuals with SVG](#custom-visuals-with-svg)
7. [Challenges and what I learned](#challenges-and-what-i-learned)
8. [About this demo](#about-this-demo)
9. [Run it yourself](#run-it-yourself)
10. [Screenshots](#screenshots)

---

## Why I built it

I work as a data analyst in the CRM department of a private higher-education institution. The CRM team are the people students contact when they need help: with fees, exams, registration, missing results, or just a question nobody else answered. The team works across several school teams, each with its own manager.

Before this dashboard, the answers to everyday questions lived in different places:

- **Who looks after which student?** was in a spreadsheet of team mappings.
- **Who has been contacted?** was in the CRM system.
- **Is the phone being answered?** was in the phone system.
- **Has the student had a reply to their email?** was in individual Outlook mailboxes, and nobody could see it across the team.
- **Which follow-ups are late, which tickets are stuck, which queries are unanswered?** were each in a different screen.

Managers were building this picture by hand every week, and the monthly task of picking the **best team member and best school team** meant pulling data from three systems into one spreadsheet.

There was a second reason. Stakeholders increasingly arrive with dashboard designs that an AI tool drew for them. They look great, but some of the visuals in them don't exist in Power BI, and the usual workaround of loading many custom visuals makes a report slow and heavy. So the job was no longer just "build a report". It was "deliver what they imagined, inside Power BI, without making it slow".

**The goal:** one report that makes the team's daily work easier, so they *want* to open it every morning instead of being told to.

## Who it is for

| Audience | What they need |
|---|---|
| **CRM team members** | Their own late follow-ups, waiting emails and students with no contact yet |
| **School team managers** | How their team compares, who needs support, which students are slipping through |
| **The head of department** | One view across all schools, and the monthly best team member and school |

Most of these people have **no Power BI experience**, so every design decision below follows from that.

## What each page answers

Each page answers one plain question, and the page title says what it is.

| Page | The question it answers | Key content |
|---|---|---|
| **Overview** | Who looks after which students, and what should we fix first? | Students per manager, a "first fix" callout, a needs-attention list |
| **Enrolments** | Who enrolled, when, and who are they mapped to? | New students per intake month, status, students per consultant |
| **Pending tasks** | Are we following up when we said we would? | Follow-ups banded by how late they are, by manager and school |
| **Dispositions** | How did the team assist students, and on which channel? | Contacts per day, outcomes, channel split, unreachable rate |
| **By hour** | Who is logging work, and in which hour? | Heat map of every team member by hour, with a low-activity flag |
| **Team report** | Which school team and which person did the most? | Schools and members compared with the previous period |
| **Performance** | Who is the best team member and best school this month? | A score out of 100 across four measures, a leaderboard, most improved |
| **Email tracking** | How fast do students get a reply, and who is still waiting? | Received vs sent, reply-time bands, students waiting 48+ hours |
| **Tickets** | Are students' problems being solved by other departments? | Tickets by department and type, past turnaround, time to close |
| **Student queries** | Are portal queries being opened and resolved? | Resolved vs not, unresolved by days open and manager |
| **Phone calls** | Are we answering each school's line? | Answer rate per school queue, who answers, extension calls |
| **Student detail** | What does this one student still need? | Search, focus filters and a full record of one student |

## Design principles

**1. One question per page.** Every page title is a question or a clear subject, and every card has a one-line hint underneath that says how to read it.

**2. Colour only means status, and always comes with a word.**

| Colour | Meaning |
|---|---|
| Dark | Just a number, not good or bad |
| 🟢 Green | Good, on track |
| 🟡 Yellow | Keep an eye on it |
| 🟠 Orange | Getting late |
| 🔴 Red | Act now |

The same rule holds on every page, so a red number always means the same thing. Colour is never the only clue, which helps colleagues who find red and green hard to tell apart and keeps the report readable when printed.

**3. Plain words, defined on the page.** "Disposition", "past turnaround" and "unreachable" are explained in the page subtitle, not in a separate manual.

**4. The most urgent thing first.** KPI tiles sit at the top, then the chart that explains them, then the detail table. Lists are sorted so that the oldest or most urgent row is at the top.

**5. The same filters everywhere.** School, Manager and Period sit in the same place on every page, and clicking a school or manager in any chart filters the page by it.

**6. Only people on the team count.** Every page maps activity to the official team list, so people outside the team don't inflate the numbers. Activity by anyone else is shown separately as "Not on CRM team".

## How it was made

```
 Source systems                     Load and model                      Report
 ─────────────────                  ──────────────────                  ─────────────────────────
 Student records DB (PostgreSQL) ─┐
 CRM system (contacts, tasks,     │
   tickets, portal queries)      ─┤  Power Query  ──►  Star schema  ──►  DAX measures  ──►  SVG images
 3CX phone system (queues and    ─┤  (M)               + date table       (KPIs, bands,       in Power BI
   extensions)                    │                    + team mapping      comparisons)        Image visuals
 Outlook mailboxes  ──►  PowerShell export  ──►  CSV in OneDrive ─┤
 Team mapping spreadsheet ────────┘
                                         ▲
                     On-premises data gateway: scheduled refresh in the Power BI service
```

### Data sources

- **Student records database (PostgreSQL).** Enrolments, intakes, qualifications and status. The existing dataflow could not refresh without a gateway, so I connected Power Query straight to the database instead.
- **CRM system.** Contacts saved on each student (dispositions), follow-up tasks, tickets raised to other departments, and student portal queries.
- **3CX phone system.** Calls on each school's queue number and on every team member's own extension.
- **Outlook / Microsoft 365.** The team's student emails. A **PowerShell script, run as a scheduled task every weekday morning**, exports each email's sender, subject, received time and first-reply time to a CSV in OneDrive. Power BI reads that CSV, which gives reply-time tracking without third-party tools.
- **Team mapping spreadsheet.** The single source of truth for who is on the team, which school and manager they belong to, and their phone extension. Every page joins to it.

### Model

- A **star schema**: fact tables for contacts, tasks, tickets, queries, calls and emails, joined to shared dimensions for date, team member, school and student.
- One **shared date table** with working days and South African public holidays, so "per working day" figures are fair.
- **Period comparison** built in DAX: every KPI can compare the selected period with the same number of days just before it.
- The model is maintained as **TMDL scripts**, so measures and tables can be versioned, reviewed and re-applied in one step.

### Refresh

An **on-premises data gateway** connects the Power BI service to the database and to the OneDrive CSV, so the report refreshes on a schedule without anyone opening the file.

## Custom visuals with SVG

Most of the visuals in the report are not Power BI's built-in charts. They are **DAX measures that return SVG code**, shown through Power BI's Image visual or as an image column in a table.

Why:

- **Any design is possible:** KPI tiles with a coloured top line, progress bars, banded status bars, value labels exactly where they're wanted.
- **It stays light:** no extra custom visuals to download, license or update, and the report loads faster than one built with many marketplace visuals.
- **It stays dynamic:** because it is a measure, every image responds to slicers and filters like any other visual.

A simplified example, a KPI tile with a progress bar:

```dax
KPI No Consultant SVG =
VAR _value = [Students No Consultant]
VAR _share = DIVIDE ( _value, [Students In Book] )
VAR _bar   = ROUND ( 253 * _share, 0 )
RETURN
    "data:image/svg+xml;utf8,"
        & "<svg xmlns='http://www.w3.org/2000/svg' width='285' height='115'>"
        & "<rect width='285' height='115' rx='10' fill='white'/>"
        & "<rect width='285' height='3' fill='%23C0392B'/>"
        & "<text x='16' y='30' font-family='Segoe UI' font-size='11' fill='%235F6773'>NO CONSULTANT ASSIGNED</text>"
        & "<text x='16' y='66' font-family='Segoe UI' font-size='30' font-weight='700' fill='%23C0392B'>"
        & FORMAT ( _value, "#,0" ) & "</text>"
        & "<rect x='16' y='80' width='253' height='6' rx='3' fill='%23ECECE8'/>"
        & "<rect x='16' y='80' width='" & _bar & "' height='6' rx='3' fill='%23C0392B'/>"
        & "</svg>"
```

Set the measure's **data category to Image URL**, then use it in an Image visual (Image URL → field value) or a table column. `%23` is the URL-encoded `#`, needed for colours inside a data URI.

## Challenges and what I learned

| Challenge | How I solved it |
|---|---|
| Visuals in the requested design don't exist in Power BI | Drew them as SVG from DAX measures instead of adding heavy custom visuals |
| The student-records dataflow couldn't refresh without a gateway | Connected Power Query directly to the PostgreSQL database and set up a standard gateway |
| No way to report on email reply times across the team | Wrote a PowerShell export of the team's Outlook mail, run as a scheduled task, feeding a CSV |
| Activity from people outside the team inflated the numbers | Mapped every source to the team mapping spreadsheet and showed outsiders separately |
| Users with no Power BI knowledge | One question per page, plain-word definitions, and a colour rule with words |
| Fair comparisons across months of different lengths | A working-day calendar with public holidays, and same-length period comparison |

Much of this I taught myself along the way. The project needed **cloud, programming and data skills working together**: gateway and Microsoft 365 setup, PowerShell and DAX, and data modelling. I think that mix is where the data analyst role is heading.

## About this demo

The real report can't be shared, so this repository rebuilds its layout and behaviour as a **single HTML file** for a portfolio.

- **No real data.** About 6,400 fictional students, 47 fictional team members across 8 school teams, and around 18 months of contacts, tasks, tickets, queries, calls and emails are generated in the browser from a seeded random-number generator. Press **New sample data** for a different set.
- **Fully interactive.** The School, Manager and Period filters, page-specific slicers, click-to-filter on charts and tables, period comparisons, search and the student detail panel all work.
- **No dependencies.** Plain HTML, CSS and JavaScript, with charts drawn as SVG. No frameworks, libraries or internet connection needed.
- **Names of internal systems and departments are replaced** with generic ones.

## Run it yourself

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

Or use the live version on GitHub Pages: https://shariieg.github.io/crm-dashboard-demo/

## Repository structure

```
crm-dashboard-demo/
├── index.html        The whole interactive demo (HTML, CSS, JavaScript, SVG charts)
└── README.md         This file
```

## Screenshots

| | |
|---|---|
| ![Overview](https://github.com/user-attachments/assets/5635527d-1b64-4af9-b339-e5fb0675fd9f) | ![Email tracking](https://github.com/user-attachments/assets/763a3682-ea49-478d-a7ef-dc492255ef6e) |
| ![Performance](https://github.com/user-attachments/assets/dc487f3c-58b3-499c-9c8c-9bc644d4c981) | ![Dispositions](https://github.com/user-attachments/assets/8faf7dac-8e3e-48ec-8c6b-d21a854fd64b) |
| ![By hour](https://github.com/user-attachments/assets/d477d2de-8140-4477-8d75-01f36abf1190) | ![Pending tasks](https://github.com/user-attachments/assets/c63f5ffb-bd0b-452f-8d07-dfa3e215ebd3) |
| ![Phone calls](https://github.com/user-attachments/assets/95ca5381-9443-4ba9-b6ee-98f7a752d04b) | ![Student detail](https://github.com/user-attachments/assets/a7982b55-17b4-4778-a308-040453481eee) |

## Tools and skills

**Power BI** · **DAX** · **TMDL** · **Power Query (M)** · **SQL / PostgreSQL** · **PowerShell** · **Microsoft 365 / Outlook** · **On-premises data gateway** · **SVG** · **HTML / CSS / JavaScript** · **Data modelling** · **Dashboard and information design**

## Author

**Sharon Galela**, Junior Data Analyst, Johannesburg
Power BI · SQL · Python · Power Automate · studying BSc Computer Science

If you're working on something similar or have questions about the SVG approach, feel free to open an issue or reach out on LinkedIn.
