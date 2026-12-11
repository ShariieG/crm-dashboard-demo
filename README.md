# CRM Dashboard demo

An interactive, 12-page CRM team dashboard. It is a public demo of a Power BI report I designed for a student-support CRM team, rebuilt as a single HTML page so anyone can click through it.

> **All data is made up.** Every school, manager, team member, student and number is generated in the browser when the page opens. No real organisation data is included.

![Email tracking page](screenshots/02-email-tracking.png)

## Try it

Open `index.html` in any browser. It needs no install, no server and no internet connection.

**Live demo:** https://shariieg.github.io/crm-dashboard-demo/

## What's inside

| Page | The question it answers |
|---|---|
| Overview | Who looks after which students, and what to fix first? |
| Enrolments | Who enrolled, when, and who are they mapped to? |
| Pending tasks | Are we following up when we said we would? |
| Dispositions | How did the team assist students, and on which channel? |
| By hour | Who is logging work, and in which hour? |
| Team report | Which school team and which person did the most? |
| Performance | Who is the best team member and best school this month? |
| Email tracking | How fast do students get a reply, and who is still waiting? |
| Tickets | Are students' problems getting solved by other departments? |
| Student queries | Are portal queries being opened and resolved? |
| Phone calls | Are we answering each school's phone line? |
| Student detail | What does one student still need? |

Every page follows the School, Manager and Period filters. Click a school or manager in a chart or table to filter by it, and press **New sample data** for a fresh data set.

## How the real report is built

- **Power BI** report with a DAX model and a TMDL-managed semantic layer
- **Custom visuals as SVG**: DAX measures return SVG code shown through the Image visual, which gives a custom look without loading many heavy custom visuals
- **Data from the source systems**: a direct database connection, the phone system, the CRM, and the team's Outlook mailboxes exported each morning with a scheduled **PowerShell** script
- **On-premises data gateway** so everything refreshes in the Power BI service
- **One colour rule on every page**: dark is just a number, green is good, yellow means watch, orange is getting late, red means act now

This demo copies the report's layout and behaviour in plain HTML, CSS and JavaScript, with charts drawn as SVG.

## Screenshots

| | |
|---|---|
| ![Overview](screenshots/01-overview.png) | ![Performance](screenshots/03-performance.png) |
| ![Dispositions](screenshots/04-dispositions.png) | ![By hour](screenshots/05-by-hour.png) |
| ![Pending tasks](screenshots/06-pending-tasks.png) | ![Phone calls](screenshots/07-phone-calls.png) |
| ![Student detail](screenshots/08-student-detail.png) | ![Email tracking](screenshots/02-email-tracking.png) |

## Tools and skills

Power BI · DAX · TMDL · Power Query · SQL · PowerShell · Microsoft 365 / Outlook · HTML · CSS · JavaScript · SVG

## Author

**Sharon Galela**, Junior Data Analyst
Power BI · SQL · Python · Power Automate
