# Lingo

A language-learning web app, built step by step. **Work in progress.**

## What's built so far

- Marketing landing page with header and footer
- Sign-in with Clerk, from the landing page header
- Learn page layout: course header, a sticky side panel with user progress (hearts, points) and a content feed
- Responsive design with a mobile header and slide-out sidebar

## Planned

Protected learning routes, courses and units, lessons with quizzes, hearts and points that change as you answer, and a progress database.

## Tech stack

Next.js 14 (App Router) · TypeScript · Clerk · Tailwind CSS · shadcn/ui

## Run it locally

```bash
git clone https://github.com/adi22042002/lingo.git
cd lingo
npm install
```

Add your Clerk keys to `.env.local` (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`), then run `npm run dev`.
