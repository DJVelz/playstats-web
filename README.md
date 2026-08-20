# Overview
Playstats web is the natural successor to my college Playstats project. It's a web dashboard that breaks down and analyzes the trends in Steam's top 100 games.
The architecture it follows is:
Steam Web API
      │
      ▼
Python ETL Script
(schedule every hour/day)
      │
      ▼
PostgreSQL Database
      │
      ▼
FastAPI REST API
      │
      ▼
Next.js Dashboard
      │
      ▼
Vercel

## Backend

Python is the backbone of this project. It calls Steam's API, cleans the data, and takes care of calculating and detecting the trends. The planned libraries are pandas, requests, numpy, SQLAlchemy, psycopg,  and scikit-learn.

I will move from the previous csv storage system to using PostgreSQL to expand on the program's abilities.

And FastAPI to talk to the database.

## Frontend

Next.js using TypeScript and TailwindCSS will handle the frontend UI.

I will be learning about Recharts and Apache ECharts for the chart visualizations.

## Authentication

Using Supabase for authentication to allow users to save information they find useful.





This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
