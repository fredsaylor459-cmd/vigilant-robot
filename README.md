# vigilant-robot

A Next.js application with Vercel Speed Insights enabled for monitoring Core Web Vitals and performance metrics.

## Features

- ⚡ Next.js 14 with App Router
- 📊 Vercel Speed Insights integration
- 🎨 Tailwind CSS for styling
- 🔍 TypeScript support
- ✅ ESLint configuration

## Getting Started

First, install dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Vercel Speed Insights

This project includes Vercel Speed Insights which automatically tracks Core Web Vitals:
- Largest Contentful Paint (LCP)
- First Input Delay (FID)
- Cumulative Layout Shift (CLS)
- First Contentful Paint (FCP)
- Time to First Byte (TTFB)
- Interaction to Next Paint (INP)

The SpeedInsights component is integrated in `app/layout.tsx` and will start collecting data once deployed to Vercel.

## Build

To create a production build:

```bash
npm run build
```

## Deploy on Vercel

The easiest way to deploy this Next.js app is to use the [Vercel Platform](https://vercel.com/new).

After deployment, enable Speed Insights in your Vercel dashboard to start collecting performance data.