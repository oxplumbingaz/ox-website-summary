# OX Plumbing website (private repo summary)

This is a public summary of a **private** repository: the website and marketing systems for OX Plumbing, a family-owned plumbing company in Arizona's East Valley. The code itself stays private because it belongs to the business. This page shows what the work is and how it's done.

Almost all of it is built with **Claude Code**: planning, coding, reviews, pull requests and deploys.

![Merged pull requests in the private repository](docs/pull-requests.png)

## At a glance

- **171 merged pull requests** between Oct 12 and Dec 4, 2026 (about 8 weeks)
- **Stack:** React, TypeScript, Vite, Tailwind CSS, React Router, TanStack Query
- **Backend:** Supabase with 25 edge functions (Google reviews, chat assistant, prerender warm-up and more)
- **Hosting:** Netlify, with build-time prerendering so every page in the sitemap ships as finished HTML

## What the work covers

- **Local SEO:** city pages for the East Valley and Pinal County, service pages, structured data, sitemap and indexing
- **English and Spanish:** full Spanish versions of the main pages
- **Speed:** static fast pages scoring 98–100 in Lighthouse, self-hosted fonts, fixes from PageSpeed audits
- **Accessibility:** ARIA labels and other fixes from automated audits
- **Accuracy:** live Google review counts instead of hard-coded numbers, and claims checked against company records
- **Content:** service guides, blog posts and location pages for a second branch

## How it's built

Each change starts as a request in plain language, goes through Claude Code on a branch, becomes a pull request with a written summary, and is checked in a local preview before it merges and deploys.
