# AqarFlow

A frontend-only real estate development management demo built with React, TypeScript, Vite, Tailwind CSS, Recharts, and Lucide React. All demo records are fictional and changes are stored in browser LocalStorage.

## Requirements

- Node.js 20.19+ or 22.13+
- npm

## Install and run

```bash
npm ci
npm run dev
```

Vite prints the local development URL after startup.

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Deploy to Vercel

Import this repository into Vercel and use the default Vite settings. Vercel detects `npm run build` and `dist`. The included `vercel.json` rewrites app paths to the SPA entry point. No environment variables, API, or backend are required.

## Demo data

The app opens directly into the demo workspace. Projects, suppliers, tasks, expenses, supplier contracts/payments, and project timeline edits persist in browser LocalStorage. Use the in-app reset action to restore demo data. Reports can be exported as CSV. The globe control switches English/Arabic and LTR/RTL layouts.
