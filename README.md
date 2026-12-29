# TechFlow Solutions

A dark, animated landing page for an imaginary IT company, made to try out animated interface components.

## Features

- Single-page layout in a dark theme
- Animated sections

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, shadcn/ui

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/darkthemeitcompanywebsite.git
cd darkthemeitcompanywebsite
npm install
npm run dev
```

Open <http://localhost:3000>.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Structure

```
app/
├── page.tsx       The landing page
└── globals.css    Theme
```
