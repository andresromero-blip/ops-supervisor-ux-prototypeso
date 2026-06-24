# OPS.Supervisor — UX Prototypes v2

Interactive UX prototypes for OPS.Supervisor. Built with Next.js 14 / React / Tailwind CSS.

## Deploy to Vercel

1. Push this folder to a GitHub repository
2. Import in Vercel → it will auto-detect Next.js
3. Deploy — no env vars needed

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## UX Iterations included

| Screen | Iteration |
|---|---|
| **Header** | Global period selector (D-1/WTD/MTD/QTD) with contextual date range label. No duplication inside pages. |
| **Sidebar** | Grouped navigation: Performance / Execution / Development |
| **Team Overview** | UX writing below KPI Trends and Team Status explaining interaction. Agent selection chip on chart title. Selecting an agent highlights their row. |
| **Agent View** | QTD added to KPI Evolution period toggle (Weekly / Monthly / QTD) |
| **Game Plan** | "Additional Context" textarea added to Add Event modal |
| **One to One** | Local period selector removed. Employee shown as fixed badge (not editable). +New Fact button green/primary hierarchy. Action types visible by default. Helper text below titles not to the right. |
| **DSM** | Pending Actions expanded by default. Explicit text status badges (Overdue / Due today / Due soon / Pending). Clear hierarchy: status → action → context → date → buttons. Complete/Cancel/Update color-coded. |
| **CEDP** | Now appears under Development group in sidebar |

## Project structure

```
app/
  layout.tsx                    — root layout (AppShell)
  page.tsx                      — home / prototype index
  projects/
    20260620-team-overview/     — Team Overview
    20260620-agent-view/        — Agent View
    20260620-one-to-one/        — One to One
    20260620-game-plan/         — Game Plan
    20260620-dsm/               — DSM
    20260620-cedp/              — CEDP
components/
  AppShell.tsx                  — sidebar + header + period context
  TrendChart.tsx                — reusable SVG trend chart
lib/
  data.ts                       — all mock data
app/globals.css                 — design tokens + all styles
```
