# Behavioral Customer Segmentation

> **Status: learning project / frontend prototype.** This repository explores
> the idea of behavioral customer segmentation as a multi-page web front end.
> It is not a production analytics platform, and it does not ship a trained
> machine-learning model.

## What this is

A TanStack Start (React + TypeScript) site that presents the concept and a
proposed approach for behavioral customer segmentation. The app is organized
into pages covering topics such as the dataset, features, pipeline, plan,
prompts, stack, decision notes, interview preparation, and a checklist
(see `src/routes/`).

## What it does not do

Based on the code in this repository:

- No machine-learning model is trained or served here — there is no ML
  library, Python service, or model artifact in the repo.
- There is no customer database, data-ingestion pipeline, or connection to
  real customer data; any figures shown in the UI should be treated as
  illustrative/example content, not live metrics.
- Features such as churn prediction, customer lifetime value, predictive
  segmentation, sales forecasting, and product recommendations are **not
  implemented**; where they are mentioned, they are part of the concept /
  plan being explored, not working functionality.

## Tech stack (as in `package.json`)

- React 19 + TypeScript
- TanStack Start / TanStack Router / TanStack Query
- Vite
- Tailwind CSS 4
- Radix UI components (shadcn-style, see `components.json`), Lucide icons
- Recharts (charting library available to the UI)

## Run locally

```bash
npm install
npm run dev
```

Other scripts defined in `package.json`: `npm run build`,
`npm run build:dev`, `npm run preview`, `npm run lint`, `npm run format`.

## Limitations

- Frontend-only prototype; no backend API, authentication, or persistence.
- No real dataset or validated segmentation results, so no accuracy or
  business-impact claims can be made from this repo.
- Built as a learning/portfolio exploration of the segmentation concept and
  of the TanStack Start stack.
